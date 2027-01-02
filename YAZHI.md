# YAZHI.md — yazh-unity

Status: current · Owner: Supriya Padmashini K · Verified: 2027-01-02 against `main`
Scope: Yazh Unity: the child-facing XR learning pet and Tamil-first endless runner built in Unity 6 LTS. This file is the standard identity file; the harness lives in `AGENTS.md`, the detail in `.yazhi/` and `docs/`. This file links, never restates.

## Vision

Every Tamil child can play and learn with a Tamil-native pet on their own device — safe, offline, and rooted in the five tiṇai landscapes.

## Mission

- Build the Yazh pet endless runner across the five tiṇai worlds with on-device Tamil dialogue and care mechanics.
- Keep bundled `.onnx` files honestly labelled as placeholders until a real trained model replaces them.
- Enforce child-safety, counsel/consent and on-device data rules before any child-facing release.

## Ownership

| Role | Who / where | Owns |
|---|---|---|
| Federal lead | Supriya Padmashini K (Yazh — harness §3; confirm in Linear) | Product outcome, priorities, final goal, scope-change approval |
| Repo owner / reviewer | Yazh federal lead; counsel for child-data changes | Harness, CI gates, security-sensitive and contract review |
| Contributors | Pulavars, agents and community contributors | Small focused PRs under `AGENTS.md` |
| Shared workflow | [`yazhi-skills`](https://github.com/yazhi-lem/yazhi-skills) maintainers | Portable skills; link, never copy |
| Consumers / producers | the Yazh learning pet app (children and families); shared `yazhi-skills` | Contract merge order via `org-cross-repo-change` |

## Contribution

Follow the read order below, then the **Clean focused PR contract** in `AGENTS.md`: one outcome per PR, one branch/worktree from `origin/main`, typical ≤300 changed lines (split at ~400), evidence command + result in the PR body, named-owner review within 48 hours, honest gaps.

Use the shared [`yazhi-skills`](https://github.com/yazhi-lem/yazhi-skills) workflow by name: `yazhi-code-orient`, `yazhi-code-frame`, `yazhi-code-design`, `yazhi-code-implement`, `yazhi-code-test`, `yazhi-code-standards`, `yazhi-git`, `yazhi-git-commit`, `yazhi-git-pr`, `yazhi-code-handoff`, `org-healthy-code`, `org-impactful-change`, `org-cross-repo-change`, `yazhi-review`, `tamil-review`, `secure-code-review`. Link them; do not copy their text into this repo.

The bundled `.onnx` files are placeholders, never present them as trained models; child-facing product rules (first name and age band only, no caste content, counsel/consent and Guard-kid gates); on-device/offline by default; follow the pinned Unity 6 LTS version and preserve `.meta`/GUID pairs; no Unity caches, signing files, credentials or large model weights in a normal PR.

## Final goals

1. Ship a child-safe, on-device Tamil learning pet in an XR endless runner across the five tiṇai landscapes.
2. Replace the placeholder `.onnx` files with a real trained on-device model, honestly labelled and latency-checked.
3. Pass the launch gates — counsel sign-off, verified parental consent and Guard-kid red-team ≥98% — before any child use.

## Read order

1. [`YAZHI.md`](./YAZHI.md) (this file) — identity, ownership and structure.
2. [`AGENTS.md`](./AGENTS.md) — harness, child-safety rules, verification and clean focused PR contract.
3. [`.yazhi/README.md`](./.yazhi/README.md) — repo-specific agent map.
4. [`.yazhi/STRUCTURE.md`](./.yazhi/STRUCTURE.md) — the `.yazhi/` layout standard.
5. [`docs/README.md`](./docs/README.md) — doc index; product overview lives in [`README.md`](./README.md).
6. [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`docs/MODEL_STATUS.md`](./docs/MODEL_STATUS.md) — setup, checks and placeholder model status.

## Structure (`.yazhi/` layout)

| Path | Owns |
|---|---|
| `YAZHI.md` | This identity file: vision, mission, ownership, contribution, final goals, structure |
| `AGENTS.md` | Harness summary: read order, hard rules, repo map, gate, clean focused PR contract |
| `CLAUDE.md` | One line: `@AGENTS.md` |
| `.pi/skills -> ../.yazhi/skills` | Pi project discovery symlink (committed) |
| `.yazhi/README.md` | This repo's internal agent map and doc table |
| `.yazhi/STRUCTURE.md` | The `.yazhi/` layout standard, skill contract and harness |
| `.yazhi/skills/README.md` | Skill index, reading order and maintenance rules |
| `.yazhi/skills/<name>/SKILL.md` | One repo-specific procedure per directory (when present) |
| `docs/README.md` | Current doc index; retired plans live in `archives/` |
| `README.md` | Product overview, install and quick start |

## Skills

No repo-local `.yazhi/skills/<name>/SKILL.md` procedures exist yet. Use the shared [`yazhi-skills`](https://github.com/yazhi-lem/yazhi-skills) catalogue; add a repo-local skill only when the knowledge is specific to this tree and not already owned by `yazhi-skills` (contract in `.yazhi/STRUCTURE.md` §3).

## Cross-repo

- Consumes: on-device ONNX model files (placeholders today); no foreign cloud or AI API call.
- Produced for: the Yazh learning pet app (children and families, closed beta gate); shared `yazhi-skills`.
- Shared skills: `yazhi-skills` (portable) — link, do not copy.

## Rules for this file

- `Status` / `Verified` lines are the freshness contract; update them on every PR that changes an invariant, a store, or a gate.
- Specific beats generic: name the real module, test, and command.
- No secrets, prompts, corpus text, or personal data. Link details; do not restate `AGENTS.md`.
