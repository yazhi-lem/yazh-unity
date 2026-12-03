# yazh-unity docs digest, 20 Nov 2026

Status: historical · Owner: Uyir · Verified: 2026-11-20 against `main`

Compressed record of the delivery snapshots retired in the 2026-11-20 cleanup.
Full text remains in git history. Current state is in
[`../README.md`](../README.md) and [`../docs/README.md`](../docs/README.md).

## Retired snapshots

| Doc | What it described | Why retired |
|---|---|---|
| `docs/START_HERE.md` | "Complete delivery": 7 C# scripts, 5 config files, 12-week sprint | Pre-pivot, pre-runner snapshot; the repo now has 26 C# files |
| `docs/DELIVERY.md` | Same delivery package, expanded | Duplicated `START_HERE.md` and `INDEX.md` almost line for line |
| `docs/COMPLETION_SUMMARY.md` | Completion report (no H1) | Another snapshot of the same moment; no live value |
| `docs/IMPLEMENTATION_COMPLETE.md` | SEC-001 ONNX hash verification + SEC-011 COPPA consent implementation report | The maintained details live in `docs/security/ONNX_HASH_VERIFICATION.md` and `docs/security/COPPA_COMPLIANCE.md` |
| `docs/INDEX.md` | "Complete index" with a 7-script file manifest | File counts were stale; `docs/README.md` is now the index |
| `docs/README.root.md` | Original README (Unity 2022.3 LTS, pre-runner) | Contradicts the Unity 6 LTS + runner README; kept here in compressed form only |

## Still true after retirement

- The endless-runner pivot (July 2026) and the five tiṇai landscapes are current.
- The three `.onnx` files under `Assets/StreamingAssets/MLModels/` are placeholders —
  header plus zeros, no weights, no measured latency. See `docs/MODEL_STATUS.md`.
- Store launches remain founder-gated on signing key and certificate.
- CI builds a model-less debug APK; the app falls back to scripted Tamil dialogue.

## Follow-up

Inbound links in the README and repo skills were repointed at `docs/README.md`
in the same change. Do not restore a stale delivery snapshot to the live tree.
