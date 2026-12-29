# The part of the 1978 paper nobody quotes

Somebody in a code review told me that the original paper is shorter than the posts about it. That is the sort of line you repeat without checking, so I checked.

Lamport's "Time, Clocks, and the Ordering of Events in a Distributed System" is 8 pages of Communications of the ACM, volume 21, number 7, July 1978, pages 558 to 565. Strip the repeated page footers and the text is 7,440 words. Then I counted five posts explaining it from the first page of search results: 776 words, 1,272, 1,968, 3,793, and one at 8,519. Four of the five are shorter than the paper.

So the line is wrong. The paper is not short, and brevity is not the reason to read it.

## Where the useful part actually is

The two rules everyone implements, IR1 and IR2, are both in place by word 2,496, a third of the way in. IR1 says increment your clock between events. IR2 says put the clock value in the message, and on receipt set your clock above it. That is the whole of Lamport timestamps. It fits in a paragraph and it fits on a slide.

What is left is 4,944 words of a mutual exclusion algorithm that no microservice I have worked on has ever used, a section on physical clock drift with a constant for crystal oscillators, and a theorem about how far two clocks can wander apart. If you came for the timestamp, you can stop at the bottom of page 560 and lose nothing.

Except you would lose something, and it is 422 words long.

## Anomalous Behavior

Four pages in there is a section called Anomalous Behavior. It is the shortest section in the paper and the only one that describes a bug you will actually have. The example is a person issuing a request on one computer and then telephoning a friend in another city to issue a second request on a different computer. The paper's own sentence: "It is quite possible for request B to receive a lower timestamp and be ordered before request A."

The reason is that the system never saw the phone call. The precedence information was real and it was external, so the clocks stayed perfectly consistent while the order went wrong. This is not a clock bug. The clocks did their job.

Now delete the word telephone. The link between the two events is the user tapping twice, or a webhook that lands outside your system, or a support agent reading a ticket and then doing something by hand, or a cron job that fires and a user who happens to be faster. Any causal link that leaves your system and comes back in through a person is a phone call.

Here is the smallest version I could build. Two services, each with a Lamport clock, and the total ordering from the paper, which sorts by timestamp and breaks ties by process id.

```js
function makeService (id) {
  return {
    id,
    clock: 0,
    tick () { this.clock += 1; return this.clock }
  }
}

// the paper's total ordering: by timestamp, ties broken by process id
const order = (a, b) =>
  a.ts !== b.ts ? (a.ts < b.ts ? [a, b] : [b, a])
                : (a.id < b.id ? [a, b] : [b, a])

function run (firstName, secondName, runs = 1000) {
  let wrong = 0
  for (let i = 0; i < runs; i++) {
    const a = makeService(firstName)
    const b = makeService(secondName)
    const first = { id: firstName, ts: a.tick() }    // really happened first
    const second = { id: secondName, ts: b.tick() }  // really happened second
    const [before] = order(first, second)
    if (before.id !== firstName) wrong++
  }
  return wrong
}

console.log('a then b :', run('svc-a', 'svc-b'), 'of 1000 wrong')
console.log('b then a :', run('svc-b', 'svc-a'), 'of 1000 wrong')
```

The output, on this machine:

```
a then b : 0 of 1000 wrong
b then a : 1000 of 1000 wrong
```

Both events carry timestamp 1, because no message passed between the services and neither clock had any reason to advance. The tie-break decided it, and the tie-break is a string comparison. Rename the services and the order of two events a user watched happen in sequence flips, perfectly consistently, a thousand times out of a thousand.

That is the whole of the section. Two events with the same timestamp, an arbitrary tie-break, and a total order that is confident and wrong.

## What the paper says to do, which is what you already do

The section does not leave you there. It gives two ways out. Either you push the ordering information into the system yourself, which means the user hands you a timestamp and takes on the responsibility, or you build clocks that satisfy the Strong Clock Condition, which is a stronger requirement than the ordinary one and is not met by logical clocks.

The second option is a physical clock that is actually synchronised. Which is a `created_at` column written by a database whose host runs NTP. That is what almost everyone does, and the paper recommended it in 1978 for the reason I keep rediscovering: the causality you care about most is the causality a person carried in their hands.

## What I think

An opinion I could be argued out of: Lamport timestamps are the wrong tool for anything a user can see, and the right tool for almost nothing else, because the moment you need a total order over user-visible events you have already lost the causal information that would have made the order correct. What you have left is a tie-break you chose for convenience.

The other thing I think, and this one I am more confident about: the reason the posts drop section four is that it is the only part of the paper that does not make the technique sound better. Everything before it is a definition and two rules. Everything after it is machinery. Section four is where the author tells you what his idea cannot do, in 422 words, and that is the part that gets sanded off in the retelling.

The paper cost 75 cents on the cover. It is worth the eight pages, but if you only read one section, read the one with the phone call in it, because it is shorter than this post and it has a better ending.
