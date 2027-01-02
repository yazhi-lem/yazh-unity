# YAZHI.md — yazh-unity

Status: current · Owner: Supriya Padmashini K · Verified: 2027-01-02 against `main`
Scope: Yazh Unity: the child-facing XR learning pet and Tamil-first endless runner built in Unity 6 LTS. This file is the identity and entry point; details are fragmented under `.yazhi/dev/` and linked from there.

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
| Contributors | Pulavars, agents and community contributors | Small focused PRs under `.yazhi/dev/pr-contract.md` |
| Shared workflow | [`yazhi-skills`](https://github.com/yazhi-lem/yazhi-skills) maintainers | Portable skills; link, never copy |
| Consumers / producers | the Yazh learning pet app (children and families); shared `yazhi-skills` | Contract merge order via `org-cross-repo-change` |

## Contribution

Chain: `AGENTS.md` → `YAZHI.md` → [`.yazhi/README.md`](./.yazhi/README.md) → `.yazhi/dev/`. Do not restate the rules here; follow the fragment that owns the question:

- [`.yazhi/dev/pr-contract.md`](./.yazhi/dev/pr-contract.md) — clean focused PR contract (shared pattern)
- [`.yazhi/dev/skills.md`](./.yazhi/dev/skills.md) — shared `yazhi-skills` workflow (shared pattern)
- [`.yazhi/dev/rules.md`](./.yazhi/dev/rules.md) — repo-specific hard rules
- [`.yazhi/dev/gate.md`](./.yazhi/dev/gate.md) — exact commands and proof
- [`.yazhi/dev/map.md`](./.yazhi/dev/map.md) — repo map, read order and cross-repo contracts
- [`.yazhi/dev/languages.md`](./.yazhi/dev/languages.md) — language policy: C, Rust, Blood (optional) (shared pattern)
- [`.yazhi/dev/autonomy.md`](./.yazhi/dev/autonomy.md) — atomic autonomous growth rules (shared pattern)

Repo-specific rules and commands live in [`.yazhi/dev/rules.md`](./.yazhi/dev/rules.md) and [`.yazhi/dev/gate.md`](./.yazhi/dev/gate.md).

## Final goals

1. Ship a child-safe, on-device Tamil learning pet in an XR endless runner across the five tiṇai landscapes.
2. Replace the placeholder `.onnx` files with a real trained on-device model, honestly labelled and latency-checked.
3. Pass the launch gates — counsel sign-off, verified parental consent and Guard-kid red-team ≥98% — before any child use.

## `.yazhi`

Entry map: [`.yazhi/README.md`](./.yazhi/README.md) · layout standard: [`.yazhi/dev/standard.md`](./.yazhi/dev/standard.md).

## Rules for this file

- `Status` / `Verified` lines are the freshness contract; update them on every PR that changes an invariant, a store, or a gate.
- Vision, ownership and final goals are owned by the federal lead; changes need their review.
- No secrets, prompts, corpus text, or personal data.
