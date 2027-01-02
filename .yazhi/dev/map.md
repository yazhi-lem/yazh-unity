# Map and read order — yazh-unity

Status: current · Verified: 2027-01-02 against `main`

## Read order

1. [`YAZHI.md`](../../YAZHI.md) — identity, ownership and final goals.
2. [`.yazhi/README.md`](../README.md) — index of `.yazhi/dev/` fragments and skills.
3. [`README.md`](../../README.md) and [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — game overview, Unity version, platform setup and checks.
4. [`docs/README.md`](../../docs/README.md) — doc index and rules (older snapshots in [`archives/`](../../archives/)).
5. [`docs/SETUP.md`](../../docs/SETUP.md) and [`docs/MODEL_STATUS.md`](../../docs/MODEL_STATUS.md) — setup and placeholder model status.
6. [`docs/security/COPPA_COMPLIANCE.md`](../../docs/security/COPPA_COMPLIANCE.md) — child-safety constraints.

## Repo map

| Path | Owns |
|---|---|
| `Assets/Scripts/Core/` | Game state machine, pet lifecycle, dialogue |
| `Assets/Scripts/AI/` | On-device ONNX inference (Barracuda) and latency checks |
| `Assets/Scripts/AR/` | AR Foundation / ARKit / ARCore session |
| `Assets/Scripts/Gameplay/` | Survival mechanics, YazhLife |
| `Assets/Scripts/Runner/` | Tiṇai endless-runner loop |
| `Assets/Scripts/Audio/` | TTS/SFX and lip-sync audio sync |
| `Assets/Scripts/UI/`, `Assets/Scripts/Editor/` | UI styles and build scripts |
| `Assets/Resources/Config/` | JSON-driven survival, pet and achievement config |
| `Assets/StreamingAssets/MLModels/` | Placeholder `.onnx` files (not trained models) |
| `Packages/`, `ProjectSettings/` | Unity packages and project settings |
| `docs/` | Setup, model status, architecture, gameplay, security, deployment |
| `skills/`, `archives/` | Repo-local skills pointer; historical snapshots |

## Cross-repo

- Consumes: on-device ONNX model files (placeholders today); no foreign cloud or AI API call.
- Produced for: the Yazh learning pet app (children and families, closed beta gate); shared `yazhi-skills`.
- Shared skills: `yazhi-skills` (portable) — link, do not copy.
