# Rules — yazh-unity

Status: current · Verified: 2027-01-02 against `main`
Scope: hard rules specific to this tree. Shared PR and skill workflow live in [`pr-contract.md`](./pr-contract.md) and [`skills.md`](./skills.md).

- **The bundled `.onnx` files are placeholders.** The Yazh 30K model is not trained; never present inference as a working model or claim production readiness (`docs/MODEL_STATUS.md`, `README.md`).
- **Children first.** This is a child-facing product: no child personal data beyond first name and age band, no caste content, and any feature reaching children needs the counsel/consent gate and Guard-kid layer.
- **On-device and offline.** Do not add a foreign cloud or AI API dependency; the pet's Tamil inference and voice stay on-device by design.
- **Tamil is native text.** UI copy uses Noto Sans Tamil with no letter-spacing; every user-visible Tamil string is a draft until native review.
- **Follow the checked-in Unity version and project files.** The editor version is pinned in `ProjectSettings/ProjectVersion.txt` (currently Unity 6 LTS / `6000.5.4f1`); some older docs mention Unity 2022.3 — trust the pinned version, `Packages/manifest.json` and `ProjectSettings/EditorBuildSettings.asset` (`CONTRIBUTING.md`).
- **Preserve Unity asset/`.meta` pairs and GUIDs.** Do not commit local Unity caches, signing files, credentials, model weights or large build outputs in a normal PR (`CONTRIBUTING.md`).
