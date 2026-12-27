# Configuration

Mocktioneer is configured through `edgezero.toml`, which is compiled into every adapter binary. This manifest-driven approach ensures consistent behavior across all platforms.

## Configuration File

The `edgezero.toml` file lives at the root of the mocktioneer workspace:

```toml
[app]
name = "mocktioneer"
entry = "crates/mocktioneer-core"
middleware = [
  "mocktioneer_core::routes::Cors",
  "edgezero_core::middleware::RequestLogger"
]

[stores.config]
ids = ["mocktioneer_config"]
```

## App Section

The `[app]` section defines the core application:

| Field        | Description                               |
| ------------ | ----------------------------------------- |
| `name`       | Application identifier                    |
| `entry`      | Path to the core crate                    |
| `middleware` | List of middleware to apply to all routes |

## Config Store

The `[stores.config]` section declares the logical config store(s) backing the
typed app config (`mocktioneer.toml`):

```toml
[stores.config]
ids = ["mocktioneer_config"]
```

The `mocktioneer_config` store holds the typed config blob (see the
`MocktioneerConfig` struct). Seed it per adapter with
`mocktioneer-cli config push --adapter <name>`; the OpenRTB/APS handlers read it
at runtime via the **fail-loud `AppConfig` extractor** — a `config push` is
required before those endpoints serve (see [Typed App Config](#typed-app-config)
below).

## HTTP Triggers

Routes are defined as `[[triggers.http]]` blocks:

```toml
[[triggers.http]]
id = "openrtb_auction"
path = "/openrtb2/auction"
methods = ["POST"]
handler = "mocktioneer_core::routes::handle_openrtb_auction"
class = "bid"
adapters = ["axum", "cloudflare", "fastly", "spin"]
```

| Field      | Description                                              |
| ---------- | -------------------------------------------------------- |
| `id`       | Unique route identifier                                  |
| `path`     | URL path (supports `{param}` placeholders)               |
| `methods`  | HTTP methods to accept                                   |
| `handler`  | Rust function path                                       |
| `class`    | Optional non-empty route class used by ingress admission |
| `adapters` | Which adapters support this route                        |

### Available Routes

| Path                       | Methods | Handler                   | Description              |
| -------------------------- | ------- | ------------------------- | ------------------------ |
| `/`                        | GET     | `handle_root`             | Service info page        |
| `/openrtb2/auction`        | POST    | `handle_openrtb_auction`  | OpenRTB 2.x bid request  |
| `/e/dtb/bid`               | POST    | `handle_aps_bid`          | APS TAM bid request      |
| `/static/img/{size}`       | GET     | `handle_static_img`       | SVG creative image       |
| `/static/creatives/{size}` | GET     | `handle_static_creatives` | HTML creative wrapper    |
| `/click`                   | GET     | `handle_click`            | Click landing page       |
| `/pixel`                   | GET     | `handle_pixel`            | Tracking pixel           |
| `/aps/win`                 | GET     | `handle_aps_win`          | APS win notification     |
| `/adserver/mediate`        | POST    | `handle_adserver_mediate` | Auction mediation        |
| `/_/sizes`                 | GET     | `handle_sizes`            | Supported sizes as JSON  |
| `/sync/start`              | GET     | `handle_sync_start`       | EC pixel sync initiation |
| `/sync/done`               | GET     | `handle_sync_done`        | EC pixel sync callback   |
| `/resolve`                 | GET     | `handle_resolve`          | EC pull sync resolution  |
| `/_mocktioneer/manifest`   | GET     | `introspection::manifest` | Full manifest as JSON    |
| `/_mocktioneer/config`     | GET     | `introspection::config`   | Effective app config     |
| `/_mocktioneer/routes`     | GET     | `introspection::routes`   | Route table as JSON      |

All routes also have OPTIONS handlers for CORS preflight. Only the three POST
routes carry `class = "bid"`; their body-read budget is 10 seconds from ingress
start. Other routes keep the 30-second default. Auction and APS use a 1 MiB
body cap. Mediation keeps the adapter default of 8 MiB on Fastly, Cloudflare and
Spin and 2 MiB on Axum and Docker; `EDGEZERO__ADAPTER__JSON_BODY_LIMIT_BYTES`
raises the Axum cap. See the
[API limits and error rules](/api/#request-limits-and-deadlines).

### Introspection Routes

The `/_mocktioneer/{manifest,config,routes}` endpoints are **framework-supplied**
handlers from `edgezero_core::introspection`, bound like any other route in
`edgezero.toml`:

- **`manifest`** — the full `edgezero.toml` manifest as JSON (baked at compile
  time; `[environment.secrets]` values are redacted).
- **`config`** — the effective app config from the default config store (the
  pushed `bid_cpm` blob's `.data`), with any `#[secret]` fields left as
  unresolved key-name references (secret-safe).
- **`routes`** — the live route table as `[{ "method", "path" }]`.

The config diagnostic is a pre-existing framework exception: it reads with an
unbounded store `get`, without the `AppConfig` extraction timeout or size/structure
limits. On Cloudflare it materializes the whole value. The limits below apply
to the two bid handlers, not this diagnostic.

::: warning Unauthenticated
These endpoints are unauthenticated wherever bound — restrict access at the
network/middleware layer before exposing them publicly. `manifest` emits
`[environment.variables]` values verbatim (only `[environment.secrets]` are
redacted), so keep secrets out of `[environment.variables]`. Mocktioneer
declares no `[environment]` section, so nothing sensitive is exposed today.
:::

## Outbound HTTP Capability

The optional outbound HTTP capability supports trusted-server JWKS fetching:

```toml
[capabilities]
optional = ["outbound-http"]

[capabilities.outbound]
hosts = ["https://*:*"]
```

The CLI warns on Fastly because outbound HTTP support is BestEffort there;
it is Native on the other adapters. The host list must match
`allowed_outbound_hosts` in `crates/mocktioneer-adapter-spin/spin.toml`.
`mocktioneer-cli build`, `serve`, and `deploy` check for drift; `spin build`
and `spin up` alone do not. See [capability support](./adapters/#capability-support).

JWKS requests use `PlatformDefault` outbound caching and a five-second timeout.
Cloudflare's `2023-05-01` compatibility date prevents using `Bypass` without a
later date or `cache_option_enabled`. See the
[JWKS policy](/integrations/trusted-server#signature-verification-and-jwks),
including the distinction between local cache TTL and provider freshness.

## Adapter Configuration

Each adapter has its own configuration section:

### Axum Adapter

```toml
[adapters.axum.adapter]
crate = "crates/mocktioneer-adapter-axum"
manifest = "crates/mocktioneer-adapter-axum/axum.toml"

[adapters.axum.build]
target = "native"
profile = "dev"

[adapters.axum.commands]
build = "cargo build -p mocktioneer-adapter-axum"
serve = "cargo run -p mocktioneer-adapter-axum"
deploy = "# configure deployment for Axum"

[adapters.axum.logging]
level = "info"
echo_stdout = true
```

### Fastly Adapter

```toml
[adapters.fastly.adapter]
crate = "crates/mocktioneer-adapter-fastly"
manifest = "crates/mocktioneer-adapter-fastly/fastly.toml"

[adapters.fastly.build]
target = "wasm32-wasip1"
profile = "release"
features = ["fastly"]

[adapters.fastly.commands]
build = "fastly compute build -C crates/mocktioneer-adapter-fastly"
serve = "fastly compute serve -C crates/mocktioneer-adapter-fastly"
deploy = "fastly compute deploy -C crates/mocktioneer-adapter-fastly"

[adapters.fastly.logging]
endpoint = "mocktioneerlog"
level = "info"
echo_stdout = false
```

For this manifest, Fastly deployment uses EdgeZero's managed lifecycle and
requires `--application-release`; the CLI does not execute the `commands.deploy`
entry. See the [Fastly deployment prerequisites](./adapters/fastly#deployment).

### Cloudflare Adapter

```toml
[adapters.cloudflare.adapter]
crate = "crates/mocktioneer-adapter-cloudflare"
manifest = "crates/mocktioneer-adapter-cloudflare/wrangler.toml"

[adapters.cloudflare.build]
target = "wasm32-unknown-unknown"
profile = "release"
features = ["cloudflare"]

[adapters.cloudflare.commands]
build = "wrangler build --cwd crates/mocktioneer-adapter-cloudflare"
serve = "wrangler dev --cwd crates/mocktioneer-adapter-cloudflare"
deploy = "wrangler deploy --cwd crates/mocktioneer-adapter-cloudflare"

[adapters.cloudflare.logging]
level = "info"
echo_stdout = true
```

Cloudflare also requires these settings in `wrangler.toml`:

```toml
compatibility_date = "2023-05-01"
compatibility_flags = ["enable_request_signal", "enable_weak_ref", "internal_stream_byob_return_view"]
```

An actual `[[kv_namespaces]]` binding named `mocktioneer_config` is required:
run `mocktioneer-cli provision --adapter cloudflare`, then
`mocktioneer-cli config push --adapter cloudflare`. Store-name Worker variables
only rename the binding lookup; they do not create a namespace or binding.
Without the binding, `enable_weak_ref` or `internal_stream_byob_return_view`, auction and APS routes return 503
`service_unavailable` without `Retry-After`. Keep production namespace IDs out
of the repository. See [Cloudflare setup](./adapters/cloudflare).

### Spin Adapter

Spin targets `wasm32-wasip2` (exact spin-sdk 8.0.0). Its config store is KV-backed, so the
`serve` command passes a `--runtime-config-file` declaring the KV label
(`spin deploy` is plugin-mediated and provisions KV itself, so it takes no
runtime-config flag).

The checked-in runtime config explicitly selects persistent local SQLite:

```toml
[key_value_store.mocktioneer_config]
type = "spin"
path = ".spin/sqlite_key_value.db"
```

Spin resolves this path relative to `runtime-config.toml`, so both local config
push and serve use `crates/mocktioneer-adapter-spin/.spin/sqlite_key_value.db`.
Seed it before serving:

```bash
cargo run -p mocktioneer-cli -- config push --adapter spin --local --yes
cargo run -p mocktioneer-cli -- serve --adapter spin
```

Keep `--local` for local seeding. A push reaches Fermyon Cloud only when
`[adapters.spin.adapter]` sets `cloud = true`; Mocktioneer's `edgezero.toml`
doesn't, so every Spin `config push` writes the local SQLite store. Add
`cloud = true` to push to Fermyon Cloud.

::: tip Requires Spin 4.1 or newer
`spin-sdk 8` uses WASIp3 interfaces (the lock resolves `wasip3` 0.10.0 with
WASI 0.3.2 bindings). Spin 4.0.x and earlier lack the required interfaces;
the adapter is locally checked with Spin 4.1.0. A build alone does not establish
runtime compatibility.

Spin is not pinned in `.tool-versions` (no widely used asdf plugin), so install
it separately from [spinframework.dev/install](https://spinframework.dev/install).
Note that `cargo build` and the wasmtime-hosted contract tests both pass against
a component that cannot boot, so only a real `spin up` catches a runtime skew.
:::

```toml
[adapters.spin.adapter]
crate = "crates/mocktioneer-adapter-spin"
manifest = "crates/mocktioneer-adapter-spin/spin.toml"

[adapters.spin.build]
target = "wasm32-wasip2"
profile = "release"
features = ["spin"]

[adapters.spin.commands]
build = "spin build --from crates/mocktioneer-adapter-spin/spin.toml"
serve = "spin up --from crates/mocktioneer-adapter-spin/spin.toml --runtime-config-file crates/mocktioneer-adapter-spin/runtime-config.toml"
deploy = "spin deploy --from crates/mocktioneer-adapter-spin/spin.toml"

[adapters.spin.logging]
level = "info"
echo_stdout = true
```

## Typed App Config

`mocktioneer.toml` (repo root) maps 1:1 onto the `MocktioneerConfig` struct —
there is no `[config]` wrapper:

```toml
bid_cpm = 0.20
```

`mocktioneer.toml` is **gitignored** (per-environment); the repo commits
`mocktioneer.toml.example` as the template. Create your local copy first:

```bash
cp mocktioneer.toml.example mocktioneer.toml   # then edit bid_cpm as needed
```

Validate it, preview the diff against the live store, then push it:

```bash
cargo run -p mocktioneer-cli -- config validate --strict
cargo run -p mocktioneer-cli -- config diff --adapter axum
cargo run -p mocktioneer-cli -- config push --adapter axum --yes
```

`config push` writes the whole struct as a single **blob envelope** (canonical
JSON + a SHA for drift detection) under the store's key — for axum that's
`.edgezero/local-config-mocktioneer_config.json` as
`{ "mocktioneer_config": "<envelope>" }`. The auction and APS handlers read it back through the
typed `AppConfig` extractor, before reading the auction or APS request body.
Its two-second config-read deadline is BestEffort on every adapter: synchronous
provider calls can exceed it before expiry is observed. Observed expiry returns
503 `service_unavailable` without `Retry-After`; missing, wrong-type, or
validator-invalid config returns 503 `config_out_of_date` with `Retry-After: 60`.
Other config failures are listed in the [API error matrix](/api/#bid-route-config-errors).

Axum snapshots this file at startup, so restart Axum or its Docker container
after `config push`, as before. The blob envelope format is unchanged; an older
build can still read blobs pushed by this version when rolling back.

### Reclaiming leaked chunks (`config gc`)

A large config is split into chunk entries in the store; superseding it can leave
orphaned chunks behind. `config gc` reclaims them. Unlike `validate`/`diff`/`push`
it is **untyped** (it inspects the store, not `MocktioneerConfig`) and is a
**dry-run by default** — it only deletes with `--yes` **and** an explicit
`--older-than` safety window:

```bash
# Preview what would be reclaimed (deletes nothing)
cargo run -p mocktioneer-cli -- config gc --adapter fastly
# Actually reclaim chunks older than 7 days
cargo run -p mocktioneer-cli -- config gc --adapter fastly --older-than 7d --yes
```

`--older-than` is your assertion that no root in the physical store changed within
that window, so nothing a PoP may still be serving is deleted. Check the store id
`gc` reports before passing `--yes`.

::: warning Config is required at runtime
The OpenRTB (`/openrtb2/auction`) and APS (`/e/dtb/bid`) endpoints read
`bid_cpm` via the fail-loud `AppConfig` extractor. **A fresh deploy must run
`config push` once** before those endpoints serve bids — until then they return
an error (the static/creative/pixel endpoints are unaffected). `bid_cpm = 0.20`
is the shipped default value, not a runtime fallback.
:::

Any key can be overridden via the `MOCKTIONEER__<KEY>` env overlay
(e.g. `MOCKTIONEER__BID_CPM=0.35`). The overlay is applied **when the CLI loads
`mocktioneer.toml`** (during `config validate` / `diff` / `push`), so it changes
the value pushed into the config-store blob — set it before `config push`. It
does **not** mutate config the running server has already loaded; re-push to
roll out a change.

## Logging Configuration

The adapter tables above record logging metadata. Axum, Cloudflare and Spin
select their runtime filter from `EDGEZERO__LOGGING__LEVEL` rather than those
tables. Axum reads the process environment; Cloudflare reads a Worker binding;
Spin reads its component environment. Valid values are case-insensitive `off`,
`error`, `warn`, `info`, `debug` and `trace`; absent or invalid values resolve to
Info.

Cloudflare installs a Workers console backend and Spin installs a stderr
backend before application assembly. Both preserve Error/Warn boot diagnostics
on `edgezero::boot` independently of ordinary Off/Error filtering. Repeated
initialization at the same level succeeds; a changed level or foreign installed
logger returns an error instead of reconfiguring a live instance.

For example, configure Cloudflare in `wrangler.toml`:

```toml
[vars]
EDGEZERO__LOGGING__LEVEL = "warn"
```

For Spin, set the guest environment in `spin.toml`:

```toml
[component.mocktioneer.environment]
EDGEZERO__LOGGING__LEVEL = "warn"
```

When invoking `spin up` directly, `--env EDGEZERO__LOGGING__LEVEL=warn` also
passes the value to the component. A host shell variable alone does not declare
the guest environment.

Fastly starts from its manifest logging configuration. An optional ConfigStore
named `edgezero_logging` can override the level with key
`EDGEZERO__LOGGING__LEVEL`. The adapter reads at most 16 bytes once during logger
setup. An absent store or key keeps the manifest level; invalid or oversized
values select Info. Other provider failures remain configuration errors.
The logging store is separate from the required typed auction/APS config store.

Fastly, Cloudflare and Spin use managed logger installation before assembly.
Identical setup is idempotent; Fastly compares endpoint, level and stdout,
while Cloudflare/Spin compare the level. Changed or foreign installation fails.
Fastly custom lifecycle owners must propagate `ManagedLoggerError`;
Cloudflare/Spin custom owners call `init_logger(level)` and propagate its error.
`dispatch_app` does not install a logger. Application-owned logging
requires `Hooks::owns_logging()` to return true and a backend installed before
the runner, with backend and facade filters configured by the application.

| Field         | Description                                                 |
| ------------- | ----------------------------------------------------------- |
| `endpoint`    | Log endpoint name (Fastly-specific)                         |
| `level`       | Log level: `trace`, `debug`, `info`, `warn`, `error`, `off` |
| `echo_stdout` | Whether to print logs to stdout                             |

## Environment Variables

Mocktioneer reads these optional environment variables at runtime for Edge Cookie sync configuration:

| Variable                 | Description                                                             | Default                                                        |
| ------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| `MOCKTIONEER_TS_DOMAINS` | Comma-separated allowlist of trusted-server hostnames for `/sync/start` | Unset (all syntactically valid domains allowed; demo/dev mode) |
| `MOCKTIONEER_PULL_TOKEN` | Bearer token required for `/resolve` authentication                     | Unset (auth disabled); empty values fail closed                |

```bash
# Example: restrict sync to specific trusted-server instances
export MOCKTIONEER_TS_DOMAINS="ts.publisher.com,ts.staging.publisher.com"
export MOCKTIONEER_PULL_TOKEN="<YOUR_PULL_TOKEN>"
```

::: warning Production Security
Set both `MOCKTIONEER_TS_DOMAINS` and a non-empty `MOCKTIONEER_PULL_TOKEN` for production-style deployments. On Cloudflare Workers, these values are currently read with `std::env::var`, so `wrangler.toml` bindings are not enforced by this core code path.
:::

See the [Trusted Server integration guide](/integrations/trusted-server) for full setup details.

## Rebuilding After Changes

Since `edgezero.toml` is embedded at compile time via `include_str!`, you must rebuild the adapter after making changes:

```bash
cargo build -p mocktioneer-adapter-axum
```

## Environment-Specific Configuration

For adapter-specific settings not covered by `edgezero.toml`:

- **Axum**: Edit `crates/mocktioneer-adapter-axum/axum.toml`
- **Fastly**: Edit `crates/mocktioneer-adapter-fastly/fastly.toml`
- **Cloudflare**: Edit `crates/mocktioneer-adapter-cloudflare/wrangler.toml`
