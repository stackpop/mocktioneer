# Getting Started

Get up and running with Mocktioneer quickly.

## Prerequisites

Before you begin, ensure you have:

- **Rust 1.100.1** (see `.tool-versions`)
- **Node.js 24.20.0** (for docs and browser tests)
- **Fastly CLI 16.0.0 / Viceroy 0.22.0** (optional, for Fastly adapter): `brew install fastly/tap/fastly`
- **Wrangler 4.159+ and worker-build 0.9** (optional, for Cloudflare adapter): `npm install -g wrangler`, `cargo install worker-build --version 0.9.0 --locked`
- **WASM targets** (for edge adapters):
  - Fastly: `rustup target add wasm32-wasip1`
  - Cloudflare: `rustup target add wasm32-unknown-unknown`
  - Spin: `rustup target add wasm32-wasip2`
- **Spin CLI 4.1+** (optional): install separately; no asdf Spin plugin is configured
- **Wasmtime 48.0.2** (for Spin contract tests)

## Installation

### Clone the Repository

```bash
git clone https://github.com/stackpop/mocktioneer.git
cd mocktioneer
```

### EdgeZero CLI (Optional)

The EdgeZero CLI provides a unified interface for all adapters, but it is maintained in the EdgeZero repository and isn't vendored here. If you already have it installed, you can use it; otherwise, skip this and use the direct adapter commands below.

If you have access to the EdgeZero repo:

```bash
cargo install --git https://github.com/IABTechLab/edgezero.git --tag v1.1.0 edgezero-cli --features cli
```

Or run it from a local EdgeZero checkout:

```bash
cargo run --manifest-path /path/to/edgezero/Cargo.toml -p edgezero-cli --features cli -- --help
```

Alternatively, this repo vendors `mocktioneer-cli` (built on the EdgeZero CLI
library) — no external install needed, and it adds the typed config commands:

```bash
cargo run -p mocktioneer-cli -- --help
# `mocktioneer.toml` is gitignored (created in Running Locally below); validate
# the committed template so this works on a fresh checkout.
cargo run -p mocktioneer-cli -- config validate --strict --app-config mocktioneer.toml.example
```

## Running Locally

> **Seed the app config first.** The OpenRTB (`/openrtb2/auction`) and APS
> (`/e/dtb/bid`) endpoints read `bid_cpm` from the typed config via the
> fail-loud `AppConfig` extractor, so they error until you push the config once
> per adapter. `mocktioneer.toml` is gitignored (per-env); create it from the
> committed template, then push:
>
> ```bash
> cp mocktioneer.toml.example mocktioneer.toml   # then edit bid_cpm if desired
> cargo run -p mocktioneer-cli -- config push --adapter axum --yes
> ```
>
> The root, `/static/*`, `/pixel`, and `/_/sizes` endpoints work without it.

### Option 1: Native Axum Server (Recommended for Development)

The fastest way to get started:

```bash
cargo run -p mocktioneer-adapter-axum
```

The server starts at `http://127.0.0.1:8787`. Restart it after each later config
push; Axum snapshots the config at startup.

### Option 2: Using the CLI

```bash
edgezero serve --adapter axum
# or, in-repo (no external install):
cargo run -p mocktioneer-cli -- serve --adapter axum
```

### Option 3: Fastly Local Development

```bash
edgezero serve --adapter fastly
# Or directly:
fastly compute serve -C crates/mocktioneer-adapter-fastly
```

### Option 4: Cloudflare Local Development

First follow the [Cloudflare KV setup](./adapters/cloudflare#local-development).
The committed compatibility flags `enable_request_signal`, `enable_weak_ref`
and `internal_stream_byob_return_view` are required; a store-name variable alone does not create the KV binding.

```bash
edgezero serve --adapter cloudflare
# Or directly:
wrangler dev --cwd crates/mocktioneer-adapter-cloudflare
```

### Option 5: Spin Local Development

Use Spin CLI 4.1 or newer:

```bash
cargo run -p mocktioneer-cli -- config push --adapter spin --local --yes
cargo run -p mocktioneer-cli -- serve --adapter spin
```

The CLI checks that the outbound hosts in `edgezero.toml` and `spin.toml` match.
Direct `spin build`/`spin up` commands skip that drift check. See
[Spin configuration](./configuration#spin-adapter) for config-store setup.

## Verify Installation

### Test the Root Endpoint

```bash
curl http://127.0.0.1:8787/
```

You should see an HTML info page.

### Test an OpenRTB Auction

```bash
curl -X POST http://127.0.0.1:8787/openrtb2/auction \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "test-request",
    "imp": [{
      "id": "imp-1",
      "banner": {"w": 300, "h": 250}
    }]
  }' | jq .
```

You should receive an OpenRTB bid response with a creative URL.

### Test APS TAM Endpoint

```bash
curl -X POST http://127.0.0.1:8787/e/dtb/bid \
  -H 'Content-Type: application/json' \
  -d '{
    "pubId": "1234",
    "slots": [{
      "slotID": "header",
      "slotName": "header",
      "sizes": [[728, 90]]
    }]
  }' | jq .
```

## Using Example Scripts

The `examples/` directory contains helper scripts:

```bash
# OpenRTB auction
./examples/openrtb_request.sh

# APS TAM bid
./examples/aps_request.sh

# Fetch creative iframe
./examples/iframe_request.sh 300x250

# Test pixel endpoint
./examples/pixel_request.sh
```

Override the host with `MOCKTIONEER_BASE_URL`:

```bash
MOCKTIONEER_BASE_URL=https://mocktioneer.edgecompute.app ./examples/openrtb_request.sh
```

## Run Tests

```bash
cargo test
```

## Next Steps

- Learn about [configuration](./configuration) options
- Understand the [architecture](./architecture)
- Explore [adapter-specific deployment](./adapters/)
- Check the [API reference](/api/) for all endpoints
