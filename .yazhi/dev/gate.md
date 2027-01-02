# Gate — yazh-unity

Status: current · Verified: 2027-01-02 against `main`

The `.github/workflows/build.yml` CI runs on pull requests to `main`:

- **Validate Project** — no Unity needed; checks required project files and matching asset/`.meta` pairs
- **Build Android APK** / **Build iOS Xcode project** — pushes or manual dispatches only, not routine PR checks

Locally: open the project with the Unity version in `ProjectSettings/ProjectVersion.txt`, follow `docs/SETUP.md`, check the affected scene in Play mode, and record what you ran in the PR body. For visible gameplay/UI changes attach a screenshot or short recording. Identify platform checks you could not run under **Gaps**; do not mark them passed (`CONTRIBUTING.md`).
