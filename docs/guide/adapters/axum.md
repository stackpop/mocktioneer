# Axum Adapter

The Axum adapter runs Mocktioneer as a native Rust HTTP server. It's the recommended choice for local development and integration testing.

## Overview

| Property     | Value                       |
| ------------ | --------------------------- |
| Crate        | `mocktioneer-adapter-axum`  |
| Target       | Native (no WASM)            |
| Default Port | 8787                        |
| Use Case     | Development, testing, CI/CD |

## Quick Start

```bash
# One-time: create the local config and push it (auction/APS are fail-loud)
cp mocktioneer.toml.example mocktioneer.toml
cargo run -p mocktioneer-cli -- config push --adapter axum --yes

cargo run -p mocktioneer-adapter-axum
```

The server starts at `http://127.0.0.1:8787`. Axum reads the pushed blob from
`./.edgezero/local-config-mocktioneer_config.json` **once at startup**, so
re-run `config push` and restart after changing `bid_cpm`. (Static/pixel/sizes
endpoints work without a pushed config.)

## Using the CLI

```bash
edgezero serve --adapter axum
# or, in-repo (no external install):
cargo run -p mocktioneer-cli -- serve --adapter axum
```

This executes the command defined in `edgezero.toml`:

```toml
[adapters.axum.commands]
serve = "cargo run -p mocktioneer-adapter-axum"
```

## Configuration

### Build Settings

```toml
[adapters.axum.build]
target = "native"
profile = "dev"
```

The Axum adapter uses:

- Native compilation (not WASM)
- Dev profile for faster builds during development

### Logging

The manifest table records logging metadata:

```toml
[adapters.axum.logging]
level = "info"
echo_stdout = true
```

Logs are written to stdout. The runtime filter comes from the process variable
`EDGEZERO__LOGGING__LEVEL`; the manifest table does not set it:

```bash
EDGEZERO__LOGGING__LEVEL=warn cargo run -p mocktioneer-adapter-axum
```

Choose a runtime level for more or less verbosity:

- `trace` - Most verbose
- `debug` - Debug information
- `info` - Normal operation (default)
- `warn` - Warnings only
- `error` - Errors only

## HTTP Transport

Axum serves **HTTP/1 only**, admits at most 256 connections, and closes a
connection without a response after a 10-second head-read or idle timeout.
Hyper applies raw head limits before dispatch. EdgeZero then checks the visible
request target (8192 bytes), normalized header count (100), and normalized header
size (64 KiB); failures return 414 or 431 without CORS headers.

These normalized checks do not guarantee rejection of every ambiguous raw head.
Hyper can merge identical duplicate `Content-Length` fields and remove
`Content-Length` when `Transfer-Encoding` is present. Raw ingress framing
validation is Unsupported. JSON is accepted without `Content-Type` and with
`text/plain`; `application/json` remains recommended.

Body-read deadlines are Native on Axum: 10 seconds for the three POST bid routes,
30 seconds by default. Observed expiry returns 408. Config extraction has a
BestEffort two-second deadline; observed expiry returns 503 `service_unavailable`
without `Retry-After`. See [API limits and config errors](/api/#request-limits-and-deadlines).

## Docker Deployment

The repository ships a multi-stage `Dockerfile` (also built and pushed to
`ghcr.io/stackpop/mocktioneer` by CI). The build **seeds the default typed-config
blob** into `/app/.edgezero/`, so the OpenRTB/APS endpoints work out of the box
(they read `bid_cpm` via the fail-loud `AppConfig` extractor and would otherwise
503 until a blob is pushed):

```bash
# Build the image
docker build -t mocktioneer:latest .

# Run on default port
docker run -p 8787:8787 mocktioneer:latest

# Run on custom port
docker run -p 3000:8787 mocktioneer:latest
```

To override the baked-in config, mount your own blob over the seeded file:

```bash
docker run -p 8787:8787 \
  -v "$PWD/.edgezero/local-config-mocktioneer_config.json:/app/.edgezero/local-config-mocktioneer_config.json:ro" \
  mocktioneer:latest
```

After updating that mounted blob with `config push`, restart the container to
load the new snapshot. This startup-snapshot behavior is unchanged.

## Runtime Defaults

These defaults apply to `cargo run` and to the Docker image. The server reads
each `EDGEZERO__*` variable from its environment at startup.

### Behind a Proxy

Axum ignores `X-Forwarded-Host` and `Forwarded` unless trusted proxies are
configured. The root page, the OpenRTB, APS and mediation creative URLs, the
`/sync/start` return URL and the host-derived `mtkid` then use the `Host` header.
Behind a proxy that rewrites `Host`, those values carry the host the proxy sends,
not the public one.

Set both variables to honor forwarded headers:

- `EDGEZERO__ADAPTER__TRUSTED_PROXY_CIDRS` takes a comma-separated list of
  literal IPs or CIDRs. Use the proxy's address as the server sees it.
- `EDGEZERO__ADAPTER__FORWARDING_HEADER_FAMILY` is `forwarded` or `x-forwarded`.

With a proxy on the same machine, this restores `X-Forwarded-Host` handling:

```bash
EDGEZERO__ADAPTER__TRUSTED_PROXY_CIDRS=127.0.0.1/32 \
EDGEZERO__ADAPTER__FORWARDING_HEADER_FAMILY=x-forwarded \
  cargo run -p mocktioneer-adapter-axum
```

In Docker, trust the proxy's address as the container sees it. Replace
`192.0.2.10` with that address:

```bash
docker run -p 8787:8787 \
  -e EDGEZERO__ADAPTER__TRUSTED_PROXY_CIDRS=192.0.2.10/32 \
  -e EDGEZERO__ADAPTER__FORWARDING_HEADER_FAMILY=x-forwarded \
  mocktioneer:latest
```

::: warning Trust only your proxy
Any client inside a trusted range can set the host that Mocktioneer writes into
creative URLs, sync redirects and `mtkid`. List only your proxy's addresses, not
a broad range. The Docker image sets no trusted range.
:::

### Mediation Body Limit

`POST /adserver/mediate` uses Axum's default JSON limit of 2 MiB. A body of
exactly 2 MiB is accepted; a larger one returns 413 `payload_too_large`. The edge
adapters allow 8 MiB. To match them, set the limit in decimal bytes:

```bash
EDGEZERO__ADAPTER__JSON_BODY_LIMIT_BYTES=8388608 cargo run -p mocktioneer-adapter-axum
```

### Framework Error Text

Axum returns fixed text for framework errors. The `status`, the `kind` and the
405 `Allow` header match the edge adapters:

| Failure                       | Status | `kind`               | `message`              |
| ----------------------------- | ------ | -------------------- | ---------------------- |
| Malformed JSON body           | 400    | `bad_request`        | `invalid JSON payload` |
| Query deserialization failure | 400    | `bad_request`        | `invalid query string` |
| Validator failure             | 422    | `validation`         | `validation failed`    |
| Unknown path                  | 404    | `not_found`          | `route not found`      |
| Wrong method                  | 405    | `method_not_allowed` | `method not allowed`   |

The request log shows only the category, such as `error=validation failed`, so
it does not name the failing field. Fastly, Cloudflare and Spin return the field
and rule, such as ``price: failed `range` validation``. Errors that
Mocktioneer's handlers raise keep their text on every adapter, such as
`non-standard image size 301x251`.

### Request Records

Set `EDGEZERO__LOGGING__REQUEST_RECORDS=false` to disable Axum's native
`request_terminal` records. The variable accepts only `true` or `false`.
The separate `RequestLogger` middleware that `edgezero.toml` enables still logs
matched requests.

## Development Workflow

### Hot Reloading

For automatic rebuilds during development, use `cargo-watch`:

```bash
cargo install cargo-watch
cargo watch -x 'run -p mocktioneer-adapter-axum'
```

### Running Tests

```bash
# All tests
cargo test

# Core tests only
cargo test -p mocktioneer-core

# Specific test
cargo test handle_openrtb_auction
```

### Debugging

Standard Rust debugging works with the Axum adapter:

```bash
# With RUST_BACKTRACE
RUST_BACKTRACE=1 cargo run -p mocktioneer-adapter-axum

# With debug logging
EDGEZERO__LOGGING__LEVEL=debug cargo run -p mocktioneer-adapter-axum
```

## Performance Testing

The Axum adapter is suitable for local performance testing:

```bash
# Using wrk
wrk -t4 -c100 -d30s http://127.0.0.1:8787/

# Using hey
hey -n 10000 -c 100 http://127.0.0.1:8787/openrtb2/auction \
  -m POST \
  -H "Content-Type: application/json" \
  -d '{"id":"test","imp":[{"id":"1","banner":{"w":300,"h":250}}]}'
```

## Differences from Edge Adapters

The adapters share handlers, with different transport and deadline capabilities
listed in the [capability table](./#capability-support):

| Feature      | Axum          | Edge (Fastly/Cloudflare) |
| ------------ | ------------- | ------------------------ |
| Startup time | Instant       | Cold start possible      |
| Debugging    | Full access   | Limited                  |
| KV stores    | Not available | Platform-specific        |
| Logging      | stdout        | Platform logging         |

## Customization

To customize the Axum adapter behavior, edit:

- `crates/mocktioneer-adapter-axum/src/main.rs` - Entrypoint
- `crates/mocktioneer-adapter-axum/axum.toml` - Adapter-specific config

Example: changing the listen address would require modifying the adapter code.

## Next Steps

- Try the [Fastly adapter](./fastly) for edge deployment
- Try the [Cloudflare adapter](./cloudflare) for Workers deployment
- Check the [API reference](/api/) for testing endpoints
