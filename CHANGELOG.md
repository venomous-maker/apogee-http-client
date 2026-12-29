# Changelog

Every release of apogee-http-client, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.4.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.4.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

### Changed

- JSON bodies are written straight to text: about 40% less work for a list of 50 objects.
  The text is the same.

### Added

- `bench/http_client.grav`.

## 0.3.1 (2026-12-15)

### Fixed

- A POST or PATCH that timed out could be sent a second time when an earlier request had
  left a connection open: the server then did it twice (two payments). Such requests now
  have a connection of their own and are sent once.
- A POST's timeout was that of the request which had opened its connection.

## 0.3.0 (2026-12-11)

### Requirements

- Needs grav 1.17.0 or later.

### Requests

- `withContext(ctx)` (also on `Fetch` and pool requests): a `Context` bounds the
  request. Each try waits no longer than the deadline allows, retries and the
  waits between them stop once it ends, and the request throws the context's
  `CancelledError` or `TimeoutError`. Pass `req.context()` in a handler.
- With grav 1.17, a request sent inside a traced request is a client span with a
  `traceparent` header, and `zstd` and `br` responses are decoded.

## 0.2.0 (2026-11-25)

Needs grav 1.13.0 or newer.

- Retries honour a 429's or 503's `Retry-After` (seconds or an HTTP date), and
  exponential waits are random up to the doubled delay (std's `Retry`), so
  clients failing together do not come back together. `maxSleepMs` (30 s) caps
  every wait.

## 0.1.1 (2026-11-21)

- Laid out by `grav fmt` and tidied as grav 1.11's lints suggest (`isEmpty()`
  over `size() == 0`, compound assignments); no change in behaviour.

## 0.1.0 (2026-11-21)

The first release. Needs grav 1.10.1 or newer.

- `Fetch` and `PendingRequest`: JSON, form, multipart and raw bodies, query
  strings, headers, tokens, base URLs, timeouts, redirects, retries with
  backoff.
- `ClientResponse` with status helpers, JSON paths and `throwIfFailed()`.
- `Fetch.pool`: requests sent at the same time.
- Fakes: URL patterns, sequences, handlers, stray-request prevention, and
  assertions on what was sent.
