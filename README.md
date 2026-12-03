<div align="center">

# Any2Api Bridge

**CLIProxyAPI plugin for signed identity propagation, direct provider account management, and executor bridging to `agy2api` / `gpt2api`.**

[![Go](https://img.shields.io/badge/Go-1.26%20CGO%20Plugin-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Release](https://img.shields.io/github/v/release/ngojclee/any2api-bridge?style=flat-square&color=2563eb)](https://github.com/ngojclee/any2api-bridge/releases)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

</div>

---

**Any2Api Bridge** (`any2api-bridge`, formerly `agy-identity-bridge`) is a CLIProxyAPI (CPA) plugin that injects verified identity headers (`X-AGY-Principal`, `X-AGY-Client-App`, and optional HMAC `X-AGY-Signature`) into requests routed to Antigravity, `agy2api`, or `gpt2api` providers, while providing a Provider View & usage diagnostics dashboard inside CPA Manager.

## What It Does

1. Reads the authenticated request context after CPA auth.
2. Derives an opaque SHA-256 principal from the client Bearer token.
3. Identifies the client application from `X-AGY-Client-App` (or a conservative User-Agent classifier).
4. Signs and injects identity headers—and in **Executor Mode**, acts as the upstream caller so headers reach `agy2api` reliably with full streaming and reasoning-effort preservation.

Unrelated CPA providers are never modified.

---

## Quick Start

### 1. Add to CPA Plugin Store

Add the registry URL to your CPA `config.yaml`, refresh the Plugin Store, install `any2api-bridge`, and restart CPA:

```yaml
plugins:
  store-sources:
    - https://raw.githubusercontent.com/ngojclee/any2api-bridge/main/registry.json
```

### 2. Minimal CPA Configuration

```yaml
plugins:
  enabled: true
  configs:
    any2api-bridge:
      enabled: true
      priority: 100
      auto_discover: true
      include_native_antigravity: true
      match_mode: any
      match_model: "agy/*"
      hmac_secret_source: env
```

> [!TIP]
> **Migrating from `agy-identity-bridge`**: Keep the old `plugins.configs.agy-identity-bridge` block until `v0.3.0` merges it (or rename the key to `any2api-bridge`), then remove the old plugin file and restart CPA.

---

<details>
<summary><strong>Direct Provider Accounts, Executor Mode, HMAC Secret & Rollback</strong></summary>

### Direct Provider Accounts (`/direct`)

Enable `direct_mode_enabled: true` to edit the original CPA `openai-compatibility` provider row directly instead of maintaining a mirror:

```yaml
      direct_mode_enabled: true
      direct_accounts:
        - account_id: agy-prod          # required, unique, [A-Za-z0-9._-]
          provider_kind: agy2api        # agy2api or gpt2api
          channel_name: Antigravity
          prefix: agy
          base_url: http://198.51.100.101:8123/v1
          label: Antigravity production
          enabled: true
          priority: 0
          weight: 1
          identity_signing_enabled: true
          models:
            - upstream_id: gemini-pro
              alias: agy-pro
              enabled: true
              image: true
              input_modalities: [text, image]
```

Console routes (`POST /direct/accounts/add`, `/remove`, `/upsert`, `/mode`) never wipe existing `api_key`, static `headers`, or `auth_id` values and preserve all unrelated config keys.

### Executor Mode & Collision Guard

CPA's built-in OpenAI-compatible executor drops interceptor-added headers. Enabling Executor Mode makes this plugin the upstream caller:

```yaml
plugins:
  configs:
    any2api-bridge:
      executor_enabled: true
      executor_provider: my-antigravity
      model_namespace: "spike."   # empty "" after disabling original provider
```

- **Replacement modes** reported by diagnostics:
  - `withheld` — Executor is on, original provider is still enabled, `model_namespace` is empty (prevents duplicate-model load balancing).
  - `namespace` — Parallel test mode under `model_namespace`.
  - `active` — Original provider is disabled; plugin serves all mirrored models exclusively.
- Preserves `supported_reasoning_efforts` (including `none`), dynamic `(high)` suffixes, image-lane models (`gemini-image`), progressive SSE streaming via `host.stream.emit`, and concrete upstream HTTP error statuses.

### HMAC Signing Secret Priority

1. `agy2api_identity_secret` (write-only plugin config field — recommended)
2. `hmac_secret` (legacy plugin config field)
3. `AGY_PLUGIN_SECRET` (CPA container environment variable)
4. `provider_api_key` (only if `hmac_secret_source: provider_api_key`)

Secrets and provider API keys are never returned in diagnostics.

### Safe Rollback

1. **First**, re-enable the original provider in CPA (`openai-compatibility`). CPA reloads via `plugin.reconfigure` and the collision guard withholds plugin models automatically.
2. **Then**, optionally set `executor_enabled: false` or disable the plugin.

</details>

<details>
<summary><strong>Diagnostics API, Building from Source & Testing</strong></summary>

### Management & Resource Routes

- Authenticated Management API: `/v0/management/plugins/any2api-bridge/{status,provider,provider/config,provider/save,provider/test,provider/fetch-models,settings,rescan}`
- Redacted Browser Resource: `/v0/resource/plugins/any2api-bridge/{status,provider,usage}`

### Build & Test (Linux amd64 CGO Shared Library)

Requires Go 1.26 and GCC:

```sh
go vet ./...
go test ./...
make test
make build VERSION=0.3.0
# Output: dist/any2api-bridge-v0.3.0.so
```

Canonical contract and operations notes live in [`.docs/README.md`](.docs/README.md).

</details>

---

## License

MIT
