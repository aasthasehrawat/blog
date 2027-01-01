# Two buyers, one ticket, one UPDATE

Two requests land in the same millisecond for the last ticket. Both read `available = 1`. Both decide there is enough. Both write. The counter ends at -1 and two people are holding the same seat. Nothing throws, nothing logs, and the database did exactly what it was told. The sale happened twice in the gap between the read and the write.

That gap comes from this shape, which is the obvious way to write it:

```js
const { rows } = await db.query('SELECT available FROM events WHERE id = $1', [eventId])
if (rows[0].available < quantity) throw new SoldOutError()
await db.query('UPDATE events SET available = available - $2 WHERE id = $1', [eventId, quantity])
```

SeatLock sells tickets through a hold: a reservation takes the stock for five minutes and gives it back if nobody pays. The stock lives in one column, `events.available`, and there is exactly one statement on the reservation path that decrements it:

```sql
UPDATE events
   SET available = available - $2
 WHERE id = $1 AND available >= $2
RETURNING unit_price_cents;
```

The check that used to be an `if` in application code is part of the write. "Is there enough" and "take it" are the same statement, so there is no gap left to lose a race in.

## Why that is enough

Four things hold it up.

**One statement.** PostgreSQL evaluates the `WHERE` against the row it is locking, in one operation. There is no window between the comparison and the subtraction.

**The row lock, and the recheck after it.** The `UPDATE` takes an exclusive lock on the event row. Concurrent reservations for the same concert queue behind it. Under `READ COMMITTED`, when the lock is released, the waiting statement re-evaluates its `WHERE` clause against the newly committed row version, which is PostgreSQL's `EvalPlanQual` recheck. So the 101st request for a 100-ticket event re-reads `available` as 0, matches no rows, and gets a sold-out response. If it kept its original snapshot, it would happily decrement from the stale 1 it saw on arrival.

**The lock is held until commit.** The decrement, the hold insert and the outbox insert commit together or not at all. If the hold insert fails, if the outbox insert fails, if the process is killed between them, the transaction rolls back and the stock comes back with it. There are no tickets sitting in a hole.

**A constraint as the last line.** `events.available` is declared `CHECK (available >= 0)`. If someone later deletes the `WHERE` guard in a refactor, the transaction aborts on the constraint instead of quietly overselling.

`rowCount === 0` is ambiguous on its own, since it can mean "no such event" or "not enough stock". Rather than pay for a second query on every request, the service only runs the disambiguating `SELECT 1 FROM events WHERE id = $1` on the failure path, and returns 404 or 409 from there.

## The test that proves it

A unit test with a mocked database proves nothing here, because the property under test is the database's locking. The integration suite starts a real PostgreSQL (Testcontainers, `postgres:16-alpine`) and points 300 concurrent single-ticket reservations at one event with 100 tickets:

```ts
const results = await Promise.allSettled(
  Array.from({ length: 300 }, () => reserve(deps, eventId, 1)),
)
```

What it asserts:

- exactly 100 requests fulfilled
- exactly 200 rejected, and every rejection is a `SoldOutError`, never a deadlock, a serialization failure or a constraint violation
- `available` ends at 0
- exactly 100 `ACTIVE` holds exist for the event
- exactly 100 unpublished `InventoryReserved` rows are in the outbox, one per successful reservation and none for the failures

The 200 rejections are the part that matters. A design that oversells by throwing serialization errors is still broken, just differently: it fails requests that should have succeeded and pushes retry logic into every caller. The assertion that each rejection is a clean sold-out is the one I would keep if I could keep only one.

There is a second test with mixed quantities, because real buyers do not all take one ticket. 80 requests, quantities cycling 1 to 4, against 50 tickets. It asserts that the total granted never exceeds 50, that `available` equals the total minus what was granted, and that every rejection is still a clean sold-out.

## The other half: giving stock back

Holding stock forever would be worse than overselling, so a hold that is never paid has to return it. Releases arrive from several directions at once: the expiry sweeper, a payment failure, an order failure, and in practice two of those for the same hold. The restore is guarded the same way, one layer up:

```sql
UPDATE holds
   SET status = $2, updated_at = NOW()
 WHERE id = $1 AND status = 'ACTIVE'
RETURNING event_id, quantity
```

Only the caller that gets a row back adds the quantity to `available`. Everyone else gets `rowCount = 0`, reads the current status, and returns "already released" instead of restoring a second time. There are two guards, not one: the hold state machine allows only `ACTIVE` to move, and the row guard makes exactly one caller the winner.

After the restore there is a check that `available` has not gone above `total_tickets`. If it has, something double-restored, and the transaction rolls back rather than commit a stock count that is now a lie. The invariant all of this is protecting, per event:

```text
available + SUM(quantity of ACTIVE holds) + SUM(quantity of CONFIRMED holds) = total_tickets
```

The integration suite runs that query after every concurrency test, so a design that passes the count check but leaks stock in some other corner still fails.

The release race gets its own test: 10 concurrent releases of one hold, alternating between expiry and payment failure. Exactly one reports that it released, and `available` goes back to 10, not to 10 plus nine more copies of the four tickets the hold had.

## What this costs

Concurrent buyers of one event serialise on one row. That is the trade, and it is a real one: a thousand people hammering the same concert queue behind a single lock, and the throughput of that concert is the throughput of one critical section.

I took it because the critical section is a handful of indexed statements, and because the failure on the other side is worse. Selling one ticket fewer than possible is a missed sale. Selling the same seat twice is a refund, an apology and a person who now does not trust the site.

The alternatives are worse for the same reason. `SERIALIZABLE` is correct and costs serialization failures that the application then has to retry. `SELECT ... FOR UPDATE` is correct and costs an extra round trip plus a lock you have to be careful to hold for exactly the right span. A guarded `UPDATE` is the cheapest correct primitive for a counter, and the guard is visible in the statement itself, where the next person to read it will see it.

If one event ever needs more than one row's worth of throughput, the counter gets sharded: N rows each holding part of the stock, the same guarded `UPDATE` per shard, and a fallback to the next shard when one runs dry. That changes the shape of the table, not the argument.

## What is not measured

The load test in this repository has not been run. `docs/load-test.md` says so at the top and every results cell still reads `TBD`, next to an instruction not to invent numbers. So there are no throughput figures here.

The evidence is correctness: 300 concurrent requests, 100 tickets, 100 holds, and a counter that cannot go below zero. How fast one concert sells out is a separate question, and it needs numbers rather than an estimate.
