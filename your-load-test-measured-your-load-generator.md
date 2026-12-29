# Your load test measured your load generator

I ran a load test on a box with one vCPU and got 1,186 requests per second. I raised the concurrency to 64 and got 1,294. I changed one thing inside the handler and got 18,693.

The first two numbers are the same number.

Setup, because absolute numbers from a box this small mean nothing: one vCPU on an AMD EPYC 9655, 2 GB of RAM, Node 22.24.0, client and server on the same core over loopback. That last part matters and I will come back to it.

## Two handlers that look identical

The first one does about 1.5ms of real CPU work per request. In my case a loop of SHA-256 over a 4 KB buffer, which is the shape of every token check and signature verification that nobody counted when they sized the box.

```js
const http = require('http')
const crypto = require('crypto')

const buf = Buffer.alloc(4096, 7)
const ITERS = 260   // calibrated to about 1.5ms per request on this box

http.createServer((req, res) => {
  let digest = ''
  for (let i = 0; i < ITERS; i++) {
    digest = crypto.createHash('sha256').update(buf).digest('hex')
  }
  res.writeHead(200, { 'content-type': 'application/json' })
  res.end(JSON.stringify({ digest: digest.slice(0, 8) }))
}).listen(3000, '127.0.0.1')
```

The second one waits 2ms on a timer and then answers. Same response shape, same socket handling. One burns the CPU, one does not.

The generator keeps N requests in flight against one keep-alive agent for 4 seconds and records each request's latency:

```js
const http = require('http')

const [, , port, conc, dur] = process.argv
const N = Number(conc)
const agent = new http.Agent({ keepAlive: true, maxSockets: N })
const lat = []

const t0 = process.hrtime.bigint()
const deadline = Date.now() + Number(dur)

function once () {
  return new Promise((resolve) => {
    const s = process.hrtime.bigint()
    const req = http.get({ host: '127.0.0.1', port: Number(port), path: '/', agent }, (res) => {
      res.resume()
      res.on('end', () => { lat.push(Number(process.hrtime.bigint() - s) / 1e6); resolve() })
    })
    req.on('error', resolve)
  })
}

async function worker () { while (Date.now() < deadline) await once() }

;(async () => {
  await Promise.all(Array.from({ length: N }, worker))
  const secs = Number(process.hrtime.bigint() - t0) / 1e9
  lat.sort((a, b) => a - b)
  const p = (q) => lat[Math.min(lat.length - 1, Math.floor(q / 100 * lat.length))]
  console.log(JSON.stringify({
    conc: N, rps: +(lat.length / secs).toFixed(0),
    p50: +p(50).toFixed(1), p99: +p(99).toFixed(1)
  }))
})()
```

## The numbers

The handler that burns CPU:

| concurrency | req/s | p50 | p99 |
| --- | --- | --- | --- |
| 1 | 1,186 | 0.7 ms | 2.3 ms |
| 4 | 1,261 | 2.8 ms | 9.1 ms |
| 16 | 1,269 | 11.9 ms | 29.4 ms |
| 64 | 1,294 | 48.1 ms | 74.5 ms |

The handler that waits on a timer:

| concurrency | req/s | p50 | p99 |
| --- | --- | --- | --- |
| 1 | 416 | 2.3 ms | 3.4 ms |
| 4 | 1,606 | 2.4 ms | 5.2 ms |
| 16 | 6,031 | 2.5 ms | 5.0 ms |
| 64 | 18,693 | 3.1 ms | 8.8 ms |

Concurrency went up 64 times. In the first table throughput moved 9% and p50 moved 69 times. In the second table throughput moved 45 times and p50 moved 1.35 times.

The code did not get faster between the two tables. The bottleneck moved from the CPU to the timer, and a timer does not care how many things are waiting on it.

## The p50 is arithmetic, not measurement

Little's law says the number of things in a system equals the arrival rate times the time each one spends there. Rearranged, latency equals concurrency divided by throughput.

Take the last row of the first table. 1,294 requests per second, p50 of 48.1 ms. 1,294 times 0.0481 is 62.2, and I had 64 requests in flight. The 1-concurrency row: 1,186 times 0.0007 is 0.8. The 16-concurrency row: 1,269 times 0.0119 is 15.1. Every row in both tables lands within a few percent of the concurrency I set.

I did not measure the server's latency. I measured how many requests I allowed to queue, and then read the queue length back as a percentile. Hand me any throughput number and any p50 and I can tell you your concurrency setting, to within rounding.

## What it did not tell me

Where the cliff is. I stopped at 64 because that is where I got bored. The throughput curve was flat enough that it might have stayed flat to 200, and it might have fallen off a shelf at 70. I do not know, and this test does not know either.

Anything about data. My handler hashes a fixed buffer. There is no database, no cache miss, no document large enough to matter, no lock. Real services get slower as tables grow, and a load test against a fresh database with a thousand rows measures the fresh database.

What happens when something downstream slows down. My endpoint had no downstream. The failure I actually care about is the one where a dependency goes from 2ms to 200ms and the service that was fine at 1,294 requests per second becomes a queue of open connections with nothing to serve them.

Whether the generator was the bottleneck. This is the one that should bother me most. On one vCPU the client and the server are competing for the same core. At 18,693 requests per second I am fairly confident I was mostly measuring my own event loop's ability to open and close sockets, and the server was the passenger.

## What I think

An opinion I could be argued out of: a load test that does not name its bottleneck produces a number about a machine, not about a service. The useful output is not the requests per second figure. It is the discovery of which resource saturates first, and you can usually find that with `top` and ten seconds of steady traffic, without a test harness at all.

The corollary, which is the part people dislike: if you cannot say what you expect to saturate and roughly at what value, you are not running a load test, you are running a load. The number you get back will be defensible in a meeting and useless in an incident, because the incident will happen at a different concurrency, against a different data set, with one dependency misbehaving.

I keep the 18,693 figure because it looks good. It says my event loop can wait on a timer very quickly. I knew that before I ran anything.
