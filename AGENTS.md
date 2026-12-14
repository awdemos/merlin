# Merlin Development Guide

## Commands

### Build and Test
```bash
# Development build
cargo build

# Release build  
cargo build --release

# Run tests
cargo test

# Verify the bandit routing core specs with Verus
cargo verus verify

# Run with clippy linting
cargo clippy

# Format code
cargo fmt
```

### Running the Application
```bash
# Start the server
./target/release/merlin serve --port 8080

# With configuration file
./target/release/merlin serve --config ./merlin.toml
```

### CI/CD with Dagger
```bash
# Run CI pipeline locally
cd ci && go run main.go
```

## Project Structure

- `src/lib.rs` - Core library with Router implementation
- `src/main.rs` - Binary entry point with CLI
- `src/server.rs` - HTTP server with health/chat/metrics endpoints
- `src/features.rs` - Laya sidecar client: prompt-feature extraction, guard verdicts, fail-open caching
- `src/providers/` - LLM provider implementations (OpenAI, Ollama)
- `src/routing/` - Routing policies (Epsilon-Greedy, Thompson Sampling, UCB)
- `src/routing/contextual.rs` - LinUCB contextual bandit over sidecar prompt features
- `src/routing/classifier.rs` - strong/weak classifier driven by sidecar difficulty features
- `src/routing/bandit_verified.rs` - Verus-verified pure model of the bandit count/selection math
- `src/metrics/` - Redis-based metrics collection
- `sidecar/` - Python laya sidecar (FastAPI) that classifies prompts for routing/guard
- `examples/laya-sidecar.toml` - example config wiring Merlin to the sidecar
- `tests/` - Integration tests
- `ci/` - Dagger Go SDK CI pipeline

Note: in this environment builds/tests need `CARGO_TARGET_DIR=target LIBRARY_PATH=/var/home/a/.linuxbrew/lib` prefixes (workspace `.cargo/config.toml` redirects target-dir to an unwritable path).

## Dependencies

### External Services
- **Redis** - For metrics storage (required)
- **Ollama** - Local LLM inference (optional)
- **OpenAI API** - Cloud LLM provider (optional)

### Testing
- Unit tests use `mockall` for mocking
- Integration tests in `tests/` directory
- CI runs tests, linting, and formatting checks

## Configuration

Use `merlin.toml` to configure:
- Server settings (host, port)
- Provider settings (API keys, endpoints) 
- Routing policies and parameters
- Metrics and telemetry settings

## Docker

```bash
# Build image
docker build -t merlin:latest .

# Run container
docker run -p 8080:8080 merlin:latest
```

## Deployment

Observed deployment configuration:

- Container (`Dockerfile`) — build with `docker build -t <image> .`

General redeploy process:

1. Commit and push changes to the default branch.
2. Trigger the relevant CI/CD pipeline or run the documented deploy command.
3. If the project is served via GitHub Pages, the site redeploys automatically after the push.


## Setup commands
- Install deps: `pnpm install`
- Start dev server: `pnpm dev`
- Run tests: `pnpm test`

## Code style
- TypeScript strict mode
- Single quotes, no semicolons
- Use functional patterns where possible

## CI policy

Never use GitHub Actions in this project. Do not create or commit `.github/workflows/` files, ever. If automation is needed, run it locally.
