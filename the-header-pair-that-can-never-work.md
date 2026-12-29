# The header pair that can never work

I wrote the smallest script I could to prove it to myself. The bug was two lines of headers and I did not believe a library this widely used would send them.

A Fastify server, the cors plugin registered with one option, a request with an `Origin` header:

```js
const Fastify = require('fastify')
const cors = require('@fastify/cors')

async function main () {
  const app = Fastify({ logger: false })
  await app.register(cors, { credentials: true })   // origin defaults to '*'
  app.get('/', async () => 'ok')
  await app.listen({ port: 0, host: '127.0.0.1' })

  const res = await fetch(`http://127.0.0.1:${app.server.address().port}/`, {
    headers: { origin: 'https://app.example' }
  })
  console.log(res.headers.get('access-control-allow-origin'))       // *
  console.log(res.headers.get('access-control-allow-credentials'))  // true
  await app.close()
}

main()
```

Both lines printed. Status 200, nothing in the log, and the same pair came back on the preflight. Then I ran the same request from a page in a browser and it failed, with the console explaining that the allow-origin value must not be the wildcard when the request's credentials mode is `include`.

That sentence is the whole bug, and the browser wrote it, because the server had no opinion.

## What the pair actually means

CORS has one check that matters here. The browser compares the response's `Access-Control-Allow-Origin` against the origin of the page that made the request. A `*` passes that check only for requests that carry no credentials. Once the request goes out with credentials mode `include`, `*` stops meaning "any origin" and becomes a string that does not equal your origin, so the check fails and the response body never reaches the page.

`Access-Control-Allow-Credentials: true` is not permission to send cookies. It is the server's half of an agreement the browser only honours when the allow-origin header names one specific origin. Sending both headers is a server saying "yes, anyone" and "yes, with your cookies" in the same breath, and the browser picks the safe reading.

The ugly part is where it lands: in a browser, on a request already sent and answered. `curl` does not implement the check. Node's `fetch` does not implement it either, so my reproduction was a report of headers rather than a failing test. `fastify.inject` returns both headers and calls it a day. I had a green suite and a broken app for as long as I did not open the network tab.

## Where the `*` comes from

`@fastify/cors` defaults `origin` to `'*'` and `credentials` to `false`, so `{ credentials: true }` on its own is enough to build the broken pair. The README documents `credentials` as a flag that sets a header and never mentions that the default for `origin` makes that header useless.

The origin is resolved in one small function:

```js
function getAccessControlAllowOriginHeader (reqOrigin, originOption) {
  if (Array.isArray(originOption) && originOption.indexOf('*') !== -1) {
    return '*'
  }
  if (typeof originOption === 'string') {
    return originOption
  }
  return isRequestOriginAllowed(reqOrigin, originOption) ? reqOrigin : false
}
```

Read the first branch twice. A `*` anywhere in the allowlist wins the whole list, so `origin: ['https://other.example', '*']` is not a list that happens to contain a wildcard, it is a wildcard with decoration. That is the shape I would bet most broken configs have: an allowlist that grew a `*` for local development and never lost it.

Then the caching trap, which is the part I nearly shipped without. The plugin only sets `Vary: Origin` when the origin option is not a fixed string, because a fixed `*` gives every caller the same answer and there is nothing to vary. The moment you reflect the request origin, that stops being true: the same URL answers differently per caller, and a shared cache that does not know it will hand one origin's reflected header to a different origin. A fix that reflects without varying is a new bug wearing the old one's clothes.

## The patch

Nine lines in `index.js`:

```js
function addCorsHeaders (req, reply, originOption, corsOptions) {
  let origin = getAccessControlAllowOriginHeader(req.headers.origin, originOption)

  // A wildcard cannot be paired with credentials: the browser's CORS check fails every
  // credentialed response that carries `*`, so reflect the request origin instead.
  // https://fetch.spec.whatwg.org/#cors-check
  if (origin === '*' && corsOptions.credentials && req.headers.origin) {
    origin = req.headers.origin
    addOriginToVaryHeader(reply)
  }
```

Three conditions, and each one is a way to be wrong if you drop it. Without `origin === '*'` you rewrite every response, including the ones where the header is `false` and deliberately absent. Without `credentials` you start varying a header for people who never asked for it and change a decade of their caching behaviour. Without `req.headers.origin` a request with no `Origin` header loses the allow-origin header entirely instead of getting `*`, which is how a same-origin request and a broken one start looking alike.

I chose to reflect rather than throw. Throwing was the option I wanted. `credentials: true` with a wildcard origin is a configuration that cannot work, so registration could refuse it and save everyone the browser tab. I did not write that patch because it would break every app that is misconfigured and currently fine for the cases its owner has tested, and a library that stops booting on an upgrade gets pinned and never moved again. If a maintainer would rather have the throw, this patch is the wrong one and should be closed.

Two tests. The interesting one asserts the boring case as well as the new one:

```js
test('Should reflect the request origin when credentials are enabled with a wildcard origin', async t => {
  t.plan(8)

  let res = await fastify.inject({
    method: 'GET',
    url: '/',
    headers: { origin: 'https://app.example' }
  })
  t.assert.strictEqual(res.headers['access-control-allow-origin'], 'https://app.example')
  t.assert.strictEqual(res.headers.vary, 'Origin')
  // ...preflight, then a request with no Origin header:
  res = await fastify.inject({ method: 'GET', url: '/' })
  t.assert.strictEqual(res.headers['access-control-allow-origin'], '*')
})
```

That last assertion is the regression I care about: a request without an `Origin` header still gets `*`, because nothing about that request changed. The other test covers a `*` inside a list. `node --test` runs 81 tests, `c8 --100` reports 100% of statements, branches, functions and lines, and eslint is clean. The diff is +65 and -1 across two files, and 56 of them are tests, which is the right ratio for a fix this small.

## What I think

An opinion I could be argued out of: the wildcard default is the bug and the reflection is the bandage. Defaulting to `*` picks the demo case over the real one, then leaves the credentials case to fail in the one place nobody looks. I would rather the default be `false` and every new app name its origin on line one, even though that turns a one-line setup into a two-line one and probably costs the plugin some adoption.

I also think it should warn at boot either way: at registration the plugin knows `credentials` is on and `origin` resolves to `*`, worth one line in a log someone is already reading.

The issue is [#440](https://github.com/fastify/fastify-cors/issues/440) and the pull request is [#441](https://github.com/fastify/fastify-cors/pull/441). It is open. Everything the server did was correct and the browser still said no, which is the shape of most CORS bugs and the reason they cost an afternoon instead of a minute.
