# docs/

Status: current · Owner: Uyir (with Kaaval for security) · Verified: 2026-11-20 against `main`

Documentation index for Yazh Unity. Product status, the runner pivot and the
model limitation are in [`../README.md`](../README.md); repo-local skills are in
[`../skills/README.md`](../skills/README.md).

## Start here

| Document | Covers |
|---|---|
| [`SETUP.md`](SETUP.md) | Development environment and build |
| [`CONTRIBUTING.md`](../CONTRIBUTING.md) | Local setup, checks, CI and pull requests |
| [`CHECKLIST.md`](CHECKLIST.md) | Feature checklist |
| [`MODEL_STATUS.md`](MODEL_STATUS.md) | Placeholder ONNX files — no trained model yet |
| [`LATENCY_BENCHMARK.md`](LATENCY_BENCHMARK.md) | ONNX latency measurements (historical, placeholder models) |
| [`TEAM.md`](TEAM.md) | Production roles |

## By area

| Folder | Documents |
|---|---|
| [`architecture/`](architecture/) | [`ARCHITECTURE.md`](architecture/ARCHITECTURE.md) · [`BUILD_ENVIRONMENT.md`](architecture/BUILD_ENVIRONMENT.md) |
| [`security/`](security/) | [`SECURITY_AUDIT.md`](security/SECURITY_AUDIT.md) · [`COPPA_COMPLIANCE.md`](security/COPPA_COMPLIANCE.md) · [`ONNX_HASH_VERIFICATION.md`](security/ONNX_HASH_VERIFICATION.md) |
| [`deployment/`](deployment/) | [`DEPLOY.md`](deployment/DEPLOY.md) · [`CI_SETUP.md`](deployment/CI_SETUP.md) · [`PLAY_STORE_PLAN.md`](deployment/PLAY_STORE_PLAN.md) |
| [`gameplay/`](gameplay/) | [`ENDLESS_RUNNER_DESIGN.md`](gameplay/ENDLESS_RUNNER_DESIGN.md) · [`ONBOARDING_DESIGN.md`](gameplay/ONBOARDING_DESIGN.md) · [`ART_DIRECTION.md`](gameplay/ART_DIRECTION.md) |

## History

The June/July 2026 delivery snapshots were consolidated into
[`../archives/2026-11-20-docs-digest.md`](../archives/2026-11-20-docs-digest.md).
They describe the pre-pivot, 7-script prototype; use this index and the README
for current state, and git history for the full old text.

## Rules

- One H1; a `Status:`/`Owner:`/`Verified:` header on new or rewritten docs.
- Add a row here in the same change as a new doc.
- Never present the placeholder `.onnx` files as trained models.
