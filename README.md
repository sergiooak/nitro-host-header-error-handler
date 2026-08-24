# Nitro default error handler throws on an unparsable Host header

The default Nitro error handler builds the request URL from the raw `Host` header. When the header value is not a valid URL authority, `new URL()` throws inside the error handler. The throw is not caught there. Nitro's global unhandled-rejection trap catches it and logs a full stack trace, and the client receives a degraded error response.

## Affected versions

- `nitropack` 2.13.4 (current `latest`)
- `h3` 1.15.11
- Node.js 22.17.0, preset `node-server`

## What happens

1. A request arrives with a `Host` header that `new URL()` cannot parse, for example a value containing a space.
2. The route does not match, so Nitro runs the default error handler to render the 404.
3. The handler calls `getRequestURL(event)`, which runs `new URL(path, \`${protocol}://${host}\`)` with the raw `Host` header.
4. `new URL()` throws `TypeError [ERR_INVALID_URL]`. The throw happens inside the error handler, so it escapes as a rejected promise.
5. Nitro's `trapUnhandledNodeErrors` catches the rejection and logs the full stack trace. The client gets a 404 with a reduced body. The process keeps running.

Every request with such a `Host` logs one full stack trace.

## Reproduce

```sh
npm install
npm run build
node .output/server/index.mjs
```

In another shell (default port 3000):

```sh
# valid request, works
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3000/

# malformed Host header, triggers the throw
curl -s -H 'Host: a b' http://127.0.0.1:3000/x
```

## Observed result

Server log for the malformed request:

```
TypeError: Invalid URL
    at new URL (node:internal/url:...)
    at getRequestURL (.../nitro.mjs)
    at defaultHandler (.../nitro.mjs)
    at defaultNitroErrorHandler (.../nitro.mjs)
    at errorHandler (.../nitro.mjs)
    at Object.onError (.../nitro.mjs)
    at Server.toNodeHandle (.../nitro.mjs)
  code: 'ERR_INVALID_URL',
  input: '/x',
  base: 'http://a b'
```

The client receives a 404 with a reduced body instead of the normal error JSON. The process stays up.

## Which Host values trigger it

`new URL('http://' + host)` throws for authority values that contain characters such as a space, `[`, `]`, `<`, `%`, or `::`. It does not throw for `"` or `/`. A real scanner payload such as `"></A></ADDRESS>"><script>alert(document.domain)</script><ADDRESS><A "/xss"'` throws because of the space in it.

## Root cause

- h3 `getRequestURL` builds the URL from the raw `Host` header: `new URL(path, \`${protocol}://${host}\`)`. `getRequestHost` returns `event.node.req.headers.host` without validation.
- Nitro `defaultHandler` (`src/runtime/internal/error/prod.ts`) calls `getRequestURL(event, { xForwardedHost: true, xForwardedProto: true })` with no `try/catch`, so a throw escapes the error handler.

## Suggested fix

Wrap the `getRequestURL` call in `defaultHandler` in `try/catch` and fall back to `event.path`, or validate the host in `getRequestURL`. The same class of bug was fixed in `@hono/node-server` (CVE-2024-32652) by handling the unparsable `Host` value.

## Note on production impact

On a `node-server` deployment behind PM2, under sustained scanning, we saw the service degrade until it stopped responding. A plain `pm2 restart` did not recover it; only `pm2 delete` plus a fresh start did. We have not isolated that exact mechanism in this minimal reproduction. The minimal case shows the throw, the logged unhandled rejection, and the degraded response, and the process staying up. At scanner volume, with error logging enabled, each malformed request adds a full stack trace, which can compound.
