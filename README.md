# Merlin

<!-- product-intro-video -->
<a href="https://github.com/awdemos/merlin/releases/download/intro-video/awdemos-merlin-intro.mp4?v=3"><img src="https://github.com/awdemos/merlin/releases/download/intro-video/awdemos-merlin-preview.gif?v=3" alt="Merlin intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/merlin/releases/download/intro-video/awdemos-merlin-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/merlin/releases/download/intro-video/awdemos-merlin-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Merlin is a Rust service that sits in front of several large language model (LLM) providers and picks which one should answer each request. Provider choice is made in-process by a routing policy, so there is no extra network hop, and the policy learns from request outcomes and user feedback over time.

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0)
[![Tokio](https://img.shields.io/badge/Tokio-000000?style=for-the-badge&logo=rust&logoColor=white)](https://tokio.rs/)

## What it does

Instead of hard-coding a model in your application, you send the request to Merlin and Merlin selects a provider. The selection is driven by a multi-armed bandit policy: each provider is an "arm", and Merlin balances exploring arms it has learned little about against exploiting the arm that has produced the best reward so far.

Reward comes from two places:

- Request outcomes. A successful provider response counts as a positive reward; a failure counts as zero and Merlin fails over to the next candidate provider.
- User feedback. Star ratings (1 to 5) are scaled to 0 to 1, weighted by feedback type (quality and overall count at full weight, speed and cost less), and adjusted by a keyword scan of the comment, so "excellent" pushes the reward up and "terrible" pulls it down. Feedback submitted to `/feedback` is applied to the arms with per-model watermarks, so a reward is never counted twice.

Request translation between provider request and response shapes lives in `src/translation/` (OpenAI and Anthropic), and `src/clients/translating.rs` wires translation into the provider clients.

## Prerequisites

- A Rust toolchain that supports the 2021 edition (see `Cargo.toml`).
- API keys for whichever providers you configure. Merlin calls provider APIs, so the host needs outbound network access.
- Optional: a Redis server, if you enable governance (quotas and per-application policy state).
- Optional: Python 3, if you want the prompt-classification sidecar described below.

## Quick start

```bash
git clone https://github.com/awdemos/merlin.git
cd merlin
cargo build --release
```

A minimal `merlin.toml`:

```toml
[providers]
openai = { api_key = "sk-...", model = "gpt-4-turbo" }
anthropic = { api_key = "sk-ant-...", model = "claude-3-opus" }

[routing]
policy = "thompson_sampling"
exploration_rate = 0.15

[telemetry]
prometheus_port = 9090
```

Then start the server:

```bash
./target/release/merlin serve --port 7777 --config ./merlin.toml
```

A working configuration is checked in at `merlin.toml`, with two more complete examples in `examples/governance.toml` and `examples/laya-sidecar.toml`. The command line interface is defined in `src/main.rs`; run `./target/release/merlin --help` to see the subcommands and flags your build accepts.

## HTTP API

Chat:

```bash
curl -X POST http://localhost:7777/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What is the capital of France?", "max_tokens": 100}'
```

```json
{
  "response": "The capital of France is Paris.",
  "provider": "openai",
  "model": "gpt-4-turbo",
  "session_id": "9f2c..."
}
```

The model is chosen per prompt by the routing policy, and if the selected provider fails Merlin fails over to the next candidate. Pass the returned `session_id` to `/feedback` to rate the response and teach the router.

Health and metrics:

```bash
curl http://localhost:7777/health
curl http://localhost:7777/metrics
```

With governance enabled, the OpenAI-compatible endpoint is also available:

```bash
curl -X POST http://localhost:7777/v1/chat/completions \
  -H "Authorization: Bearer mrl_live_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "default", "messages": [{"role": "user", "content": "hello"}]}'
```

## Routing policies

The policies implemented in `src/routing/` are:

| Policy | Source | What it does |
|--------|--------|--------------|
| Random | `random.rs` | Picks a provider at random. Useful as a baseline and for cold start. |
| Passthrough | `passthrough.rs` | Ignores the bandit and always uses the configured provider. |
| Epsilon-greedy | `epsilon_greedy.rs` | With probability epsilon picks a random provider, otherwise picks the current best. Set it with `exploration_rate`. |
| Thompson sampling | `thompson.rs` | Keeps a probability distribution over each arm's reward and samples from it. Explores more where it is less certain, less where it is not. |
| UCB (upper confidence bound) | `ucb.rs` | Adds an optimistic bonus to arms that have been sampled few times, so under-used providers get tried. |
| Contextual bandit | `contextual.rs` | Runs a per-arm LinUCB model: a linear model with ridge regression over a feature vector describing the prompt, so the choice can depend on what kind of prompt it is. Cold start spreads requests round-robin until rewards arrive; each reward updates the arm's ridge model with the features that drove the selection. |
| Verified bandit | `bandit_verified.rs` | Bandit variant used with the formal verification setup described under Development. |

`src/routing/classifier.rs` provides a prompt classifier used to split traffic between stronger and weaker models.

## Prompt features and the laya sidecar

The contextual bandit and the classifier both want to know things about the prompt beyond its length. Merlin can get those signals from a small sidecar service in `sidecar/` that wraps the `laya` decision engine.

| Signal | Type | Drives |
|--------|------|--------|
| `domain` | choice (code, math, writing, factual, data, chitchat) | contextual bandit context vector |
| `difficulty` | score 0 to 1 | classifier strong/weak split, bandit context |
| `is_sensitive` | probability | forces the classifier to the strong model at 0.7 and above |
| `needs_tools` | probability | bandit context |
| `jailbreak` / `prompt_injection` | probability | pre-request guard |

```bash
pip install -r sidecar/requirements.txt
python sidecar/app.py --port 8765
./target/release/merlin serve --config examples/laya-sidecar.toml
```

The sidecar is optional and fail-open: if it is unreachable, slow, or returns something unusable, Merlin logs a warning and falls back to length-based heuristics rather than refusing to route. Prompt features are cached per process (512 entries, 300 second TTL by default). Set `guard_enabled = true` to block jailbreak and injection prompts with HTTP 400 before any provider is contacted. See `sidecar/README.md` for the HTTP API and `examples/laya-sidecar.toml` for the full `[features]` configuration.

## Configuration

| File | Purpose |
|------|---------|
| `merlin.toml` | Main configuration file at the repository root |
| `config/performance.toml` | Performance-related settings |
| `examples/governance.toml` | Full governance configuration |
| `examples/laya-sidecar.toml` | Sidecar and prompt-feature configuration |
| `capabilities.toml` | Declared provider capabilities |

`src/config.rs` is the authoritative definition of what each key means.

## Governance

Governance turns Merlin into a per-application policy gateway. The implementation is in `src/governance/`: `apps.rs` holds application records and tokens, `detect.rs` classifies request sensitivity, and `gate.rs` decides whether a request is allowed.

```bash
# 1. Enable in merlin.toml
[governance]
enabled = true
redis_url = "redis://127.0.0.1:6379"

# 2. Create an app and issue a token (shown once)
merlin app create --id myapp --name "My App"
merlin app policy --id myapp --locality local_only --max-rpm 60 \
    --max-spend-day 20 --sensitive-local-only
merlin app token issue --id myapp
```

Applications authenticate with an issued `mrl_live_...` token, a per-application policy restricts which targets may serve them, quotas cap requests per minute and daily spend, and the gate fails closed for sensitive traffic when sensitivity cannot be determined. Enforcement order and status codes: authenticate (401), route allowlist (403), quotas (429), sensitivity (sidecar `is_sensitive`, falling back to a built-in local detector), then eligibility (403 with self-explaining conflicts). Routing-side classification stays fail-open as before. Aggregate, non-streamed responses include a `merlin_trace` object recording the decision.

Two details worth knowing:

- Applications with a daily spend cap can only be routed to targets that declare `price_input` and `price_output`, because spend cannot be accounted for otherwise.
- Streamed responses are charged from usage events accumulated during the stream and charged when the stream ends. The trace object is aggregate-only by design, because adding non-standard events to a server-sent events (SSE) stream breaks standard OpenAI clients.

Denials are counted in `merlin_governance_denials_total{code}` and include an `error.conflicts` list explaining the rejection. Governance denials use a string `error.code` (for example `"policy_denied"`), while legacy error responses such as upstream failures use a numeric `code`, so check the shape before reading it.

Start from `examples/governance.toml`, and see `tests/governance_test.rs`, `tests/governed_engine_test.rs`, and `tests/gate_property_test.rs` for expected behaviour.

## Observability

Merlin depends on `prometheus`, `opentelemetry`, `opentelemetry_sdk`, and `opentelemetry-prometheus`, so metrics are exposed in Prometheus format and traces are exported through OpenTelemetry.

| Metric | Description |
|--------|-------------|
| `merlin_requests_total` | Total requests routed |
| `merlin_latency_ms` | p50/p95/p99 latency per provider |
| `merlin_cost_usd` | Estimated cost per provider |
| `merlin_reward_score` | Average reward per provider |

`src/metrics/mod.rs` defines the exported names; read it rather than a document if you are building dashboards or alerts.

A Grafana dashboard is checked in at `k8s/grafana-dashboards/dashboard.json`, with a matching Prometheus configuration at `k8s/prometheus-config.yaml`.

## Deployment

### systemd

`docs/systemd/README.md` contains the unit file and the install steps for running Merlin as a systemd service.

### Containers

`Dockerfile` builds the service image. `docker/README.md` covers running it.

### Kubernetes

`k8s/README.md` documents the manifests in `k8s/`: namespace, service account, secret, config map, deployment, service, network policy, Prometheus configuration, Grafana dashboard, and a Horizontal Pod Autoscaler (HPA) definition.

## Development

```bash
cargo build --release
cargo test
```

Integration and property tests live in `tests/`. Unit tests are colocated with the code they cover, for example `src/features_tests.rs` and `src/routing/contextual_tests.rs`.

The crate also carries a formal verification setup: `Cargo.toml` sets `[package.metadata.verus] verify = true` and declares a `verus_only` cfg, and `src/routing/bandit_verified.rs` holds the verified bandit code.

Other documents in the repository: `docs/MODEL_ROUTING.md` on routing behaviour, `DEVELOPMENT_ROADMAP.md` on planned work, `SPEC_KIT.md`, `AGENTS.md`, `CLAUDE.md`, and `memory/constitution.md`.

## Roadmap

- [x] Multi-provider routing
- [x] Epsilon-greedy and Thompson sampling
- [x] Prometheus metrics
- [x] Automatic provider failover
- [ ] TensorRT-LLM backend for local GPU inference
- [ ] Dynamic model warm/cold pool management
- [ ] Distributed routing cluster (Raft consensus)
- [ ] Circuit breakers per provider

Planned work is tracked in `DEVELOPMENT_ROADMAP.md`.

## Contributing

Contributions are welcome. Useful areas:

- Additional routing policies
- Additional provider backends
- Benchmarks and profiling
- Dashboard and alerting improvements

## License

GPL-3.0. See `LICENSE`.
