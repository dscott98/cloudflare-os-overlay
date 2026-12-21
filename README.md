# Cloudflare OS Overlay

[![CI](https://github.com/dscott98/cloudflare-os-overlay/actions/workflows/ci.yml/badge.svg)](https://github.com/dscott98/cloudflare-os-overlay/actions)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Upstream Pin](https://img.shields.io/badge/upstream-f224c8c-orange)](https://github.com/cloudflare/cloudflare-os/tree/f224c8cbc1f9f45c9d3e4b6d7b46c99bf144b6d4)

A verifiable, reproducible overlay for [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) that lets a deployment offer models from **any number of AI Gateway custom providers** without maintaining a long-lived fork or handing credentials to users.

---

## Why this exists

1. **Clean Overlay Pattern**: Instead of maintaining a diverging git fork with merge conflicts and untracked changes, this repo provides an immutable upstream commit pin and an ordered, checksum-verified patch series (`patches/`).
2. **AI Gateway custom providers**: Upstream's admin **Models** tab only adds models under its built-in providers (Anthropic, OpenAI, Google, Workers AI). This overlay adds an **AI Gateway custom routes** provider there, so an administrator can publish models served by the gateway's custom providers (`custom-{slug}`, e.g. OpenRouter or a private endpoint) and native gateway routes the Workshop has no adapter for. Provider keys stay in AI Gateway; users never see or need them.

---

## Current release candidate

- **Upstream commit**: [`f224c8cbc1f9f45c9d3e4b6d7b46c99bf144b6d4`](UPSTREAM.json)
- **Local delta**: Consolidated patch in [`patches/`](patches/)
- **Integrity manifest**: [`PATCHES.sha256`](PATCHES.sha256)
- **Status**: Candidate (`0.1.0-candidate.10` in [RELEASES.md](RELEASES.md))

---

## AI Gateway custom route setup

Custom routes extend upstream's admin **Models** tab (`/admin`, AI Gateway mode only).

1. Configure each custom provider and its credentials in Cloudflare AI Gateway, outside the Workshop.
2. Turn on the **AI Gateway custom routes** provider on the Models tab, or list `ai-gateway-custom` in `CF_AI_GATEWAY_PROVIDERS`.
3. Add each model with:
   - **Model ID**: the model name sent upstream (e.g. `openai/gpt-5.6-sol`). It must be unique among the deployment's gateway models.
   - **Display name** and **Context window** (required), **Output limit** (optional).
   - **Gateway route**: the gateway's provider path segment, e.g. `custom-openrouter` for slug `openrouter`, or a native route such as `groq`.
   - **Endpoint path**: its ending picks the API.
     - `v1/chat/completions`: OpenAI Chat Completions.
     - `v1/responses`: OpenAI Responses API (reasoning models such as `gpt-5.6-sol`; reasoning effort `medium` by default, PDF attachments as `input_file`).
     - `v1/messages`: Anthropic Messages (extended thinking, document blocks).
   - Optionally, **Image input** and **Reasoning levels**. Without stated levels, Responses and Messages models reason and Chat Completions models do not.
4. Use **Test** to send one real request before adding.

Every model carries its own route, so any number of custom providers can be served at once, and adding a provider means adding a model that names its route. Upstream's model modes (Enabled, Hidden, Disabled), ordering, reasoning settings, compaction budgets and tests all apply unchanged.

- **Admin-only**: only an administrator can add these models; users cannot add them under their own models.
- **Deployment gateway only**: these models always run through the deployment's gateway, even for a user who connected a personal Cloudflare account, because the custom provider exists only there.
- **Credentials**: the Workshop sends only its gateway authorization (`cf-aig-authorization`, or the Workers AI binding). Provider SDK auth headers are suppressed so the gateway's stored provider key applies.
- **Transport**: the Workers AI binding is used when it is the gateway transport. If a custom route does not work over the binding, set `CF_AI_GATEWAY_USE_BINDING=false` to route over HTTPS with `CF_AI_GATEWAY_API_TOKEN`.

The design note is `plans/ai-gateway-custom-routes.md` in the patched tree.

For the Nymbus deployment, prefer upstream's native providers for catalog models and use a custom route such as OpenRouter only when necessary, including Gemini if genuinely needed; do not assume a Gemini CLI or a native Google account is available.

---

## Quickstart: Independently reproduce & run

No trust in this repository's Git history is required. You can clone the pinned upstream source separately, verify the published patch checksums, and apply them:

```sh
# 1. Clone this overlay repository
git clone https://github.com/dscott98/cloudflare-os-overlay.git
cd cloudflare-os-overlay
overlay_dir=$(pwd)

# 2. Clone the pinned upstream source into a candidate directory
git clone https://github.com/cloudflare/cloudflare-os.git ../cloudflare-os-candidate
cd ../cloudflare-os-candidate
git checkout f224c8cbc1f9f45c9d3e4b6d7b46c99bf144b6d4

# 3. Verify patch checksums and apply the patch series
( cd "$overlay_dir" && ( command -v sha256sum >/dev/null && sha256sum -c PATCHES.sha256 || shasum -a 256 -c PATCHES.sha256 ) )
git am --3way "$overlay_dir"/patches/*.patch
```

### Run locally with Wrangler & workerd

From your reconstructed `cloudflare-os-candidate` directory:

Prerequisites:
- Node.js 24+ (upstream tests use `URLPattern`, which Node 22 lacks)
- [pnpm](https://pnpm.io/) 11.17.0 (pinned by upstream workspace)

```sh
pnpm install --frozen-lockfile
pnpm run-local
```

Open [http://localhost:8787](http://localhost:8787). Register with username `admin` to access administrator features.

For active frontend development with Vite HMR:
```sh
# Terminal 1: Backend
pnpm dev-server

# Terminal 2: Frontend
pnpm dev-client
```
Open [http://localhost:3000](http://localhost:3000).

To run the full test suite:
```sh
pnpm test
```

---

## Maintainer Verification Workflow

Maintainers can verify the pinned submodule, patch application, linting, and complete test suite in an isolated worktree with a single command:

```sh
git submodule update --init --recursive
./scripts/verify-release.sh
```

To apply the overlay patches to a target clean worktree:
```sh
./scripts/apply-patches.sh /path/to/clean/cloudflare-os
```

---

## License

This project is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
