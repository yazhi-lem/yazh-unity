# AGENTS.md — yazh-unity

Status: current · Owner: Yazh federal lead (Linear) · Verified: 2027-01-02 against `main`

Scope: the agent and developer harness for changing `yazh-unity`, the Yazh XR learning pet. Read this before the first edit of a session. The links below own current detail; this file is the map and the gate.

## Read order

1. [`YAZHI.md`](./YAZHI.md) — identity: vision, mission, ownership, contribution, final goals.
2. [`.yazhi/README.md`](./.yazhi/README.md) — repo-specific agent map; `.yazhi/STRUCTURE.md` is the layout standard.
3. [`README.md`](./README.md) — game overview, current project structure, model status.
4. [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Unity version, platform prerequisites, checks, CI and PR rules.
5. [`docs/README.md`](./docs/README.md) — current docs index and rules (older snapshots live in [`archives/`](./archives)).
6. [`docs/SETUP.md`](./docs/SETUP.md) — development environment and build steps.
7. [`docs/MODEL_STATUS.md`](./docs/MODEL_STATUS.md) — placeholder ONNX files; no trained model yet.
8. [`docs/security/COPPA_COMPLIANCE.md`](./docs/security/COPPA_COMPLIANCE.md) — child-safety constraints.
9. [`skills/README.md`](./skills/README.md) — repo-local skills pointer.

## Hard rules

1. **The bundled `.onnx` files are placeholders.** The Yazh 30K model is not trained; never present inference as a working model or claim production readiness (`docs/MODEL_STATUS.md`, `README.md`).
2. **Children first.** This is a child-facing product: no child personal data beyond first name and age band, no caste content, and any feature reaching children needs the counsel/consent gate and Guard-kid layer.
3. **On-device and offline.** Do not add a foreign cloud or AI API dependency; the pet's Tamil inference and voice stay on-device by design.
4. **Tamil is native text.** UI copy uses Noto Sans Tamil with no letter-spacing; every user-visible Tamil string is a draft until native review.
5. **Follow the checked-in Unity version and project files.** The editor version is pinned in `ProjectSettings/ProjectVersion.txt` (currently Unity 6 LTS / `6000.5.4f1`); some older docs mention Unity 2022.3 — trust the pinned version, `Packages/manifest.json` and `ProjectSettings/EditorBuildSettings.asset` (`CONTRIBUTING.md`).
6. **Preserve Unity asset/`.meta` pairs and GUIDs.** Do not commit local Unity caches, signing files, or credentials, and do not commit model weights or large build outputs in a normal PR (`CONTRIBUTING.md`).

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
| `Assets/Scenes/`, `Assets/WebGL/` | Scenes and WebGL fallback assets |
| `Packages/`, `ProjectSettings/` | Unity packages and project settings |
| `docs/` | Setup, model status, architecture, gameplay, security, deployment |
| `skills/` | Repo-local skills directory |
| `archives/` | Historical delivery snapshots — not current state |
| `.github/workflows/build.yml` | CI validation and Unity build jobs |

## Development loop

1. **Orient** with `yazhi-code-orient`: read `README.md`, `CONTRIBUTING.md`, `docs/SETUP.md`, and the touched script/config/scene.
2. **Frame** with `yazhi-code-frame`: one outcome, out-of-scope, main risk (child safety, model status, platform).
3. **Implement in slices** with `yazhi-code-implement`; keep the Unity project openable.
4. **Verify** in the pinned Unity 6 LTS editor: open `Assets/Scenes/MainMenu.unity` and press Play, or check the affected scene; capture evidence. There is no automated Unity play-mode or edit-mode test job.
5. **Document** the owning doc and `docs/README.md` when a scene, config, or contract changes.
6. **Hand off** with `yazhi-code-handoff` and `org-impactful-change`.

## Gate

The `.github/workflows/build.yml` CI runs on pull requests to `main`:

- **Validate Project** — no Unity needed; checks required project files and matching asset/`.meta` pairs
- **Build Android APK** / **Build iOS Xcode project** — pushes or manual dispatches only, not routine PR checks

Locally: open the project with the Unity version in `ProjectSettings/ProjectVersion.txt`, follow `docs/SETUP.md`, check the affected scene in Play mode, and record what you ran in the PR body. For visible gameplay/UI changes attach a screenshot or short recording. Identify platform checks you could not run under **Gaps**; do not mark them passed (`CONTRIBUTING.md`).

## Shared skills — leverage `yazhi-skills`

The portable workflow lives in the [`yazhi-skills`](https://github.com/yazhi-lem/yazhi-skills) collection. Install it once (`claude plugin marketplace add yazhi-lem/yazhi-skills`, then `claude plugin install yazhi-skills@yazhi-skills`) or run `./install.sh` from a clone. Do not copy shared skill text into this repo — cite the skill by name.

| Step | Skill |
|---|---|
| Orient (read-only) | `yazhi-code-orient` |
| Frame one outcome | `yazhi-code-frame` |
| Design across a boundary | `yazhi-code-design`, `code-architect` |
| Implement in slices | `yazhi-code-implement`, `yazhi-code-standards` |
| Test and prove | `yazhi-code-test` |
| Branch, commit, PR | `yazhi-git`, `yazhi-git-commit`, `yazhi-git-pr`, `yazhi-code-handoff` |
| PR scope and evidence | `org-healthy-code`, `org-impactful-change` |
| Cross-repo contract | `org-cross-repo-change` |
| Review | `yazhi-review`, `reviewer-matrix`, `yazhi-pr-comment` |
| Tamil text and UI | `tamil-review`, `language-native-review`, `tamil-content-writing`, `tamil-localization` |
| Security-sensitive diff | `secure-code-review`, `pr-loophole-review`, `llm-security-review` |

Repo-local skills, when present, add rules specific to this tree. Shared skills own the portable workflow. If this file conflicts with the repository tree, trust the tree, fix this file in a small PR, and note it.

## Clean focused PR contract (mandatory)

1. **One outcome per PR.** One issue or behaviour, one short-lived branch, one worktree from `origin/main`. Never commit on `main` or push directly to a protected branch. Do not commit another agent's dirty tree; stage only files this change owns.
2. **Keep it reviewable.** Typical PR ≤300 changed lines; split at ~400. Never mix a refactor, feature, docs rewrite, and contract change. If the outcome sentence needs "and", split the PR.
3. **Link the source of truth.** Open or cite the issue, ADR, or plan. If none exists, open the PR as draft until the intent is written.
4. **Evidence, not adjectives.** The PR body must fill: What / Why / Test plan (exact command, where it ran, result) / Evidence / Contract impact (or "none") / Status (`done`, `draft`, or `plan only`) / Gaps. "Tests pass" without a command is not evidence.
5. **Cross-repo contract?** Name the consumer repo and merge order: consumer tolerance first, producer next, cleanup last (`org-cross-repo-change`).
6. **Human gates remain.** Request the named owner for auth, secrets, CI, migrations, or a large diff. A second human reviews within 48 hours; a green check on an older SHA is not a gate. Merge only when the reviewed head SHA is unchanged, every **BLOCK** is closed, and evidence is in the body. Then remove the worktree and delete the branch.
7. **Aram and language gates.** No foreign cloud or API call on the default path; no secrets or personal data. Tamil is native text in Noto Sans Tamil with no letter-spacing; every user-visible Tamil string is a draft until native review. Child-facing, legal, or data-moving changes name their counsel/security gate in the PR.
