# Contributing to Yazh Unity

Status: current · Owner: project maintainers · Verified: 2026-12-28 against `main`

Welcome! Yazh Unity is a prototype for a Tamil-first XR pet and endless runner.
Start with the [README](README.md) and [documentation index](docs/README.md)
for the current project direction. The bundled ONNX files are placeholders,
not trained models; model-less behaviour is supported.

## What you need

- Git and Unity Hub with Unity 6 LTS. Use the editor version pinned in
  [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt) (currently
  6000.5.4f1).
- Android 7+ (API 24+) is the Android target. Install Android Build Support
  with the SDK, NDK and OpenJDK modules if building for Android.
- iOS 12+ is the iOS target; local iOS builds need macOS, Xcode and Unity's
  iOS Build Support module. Use a compatible device to check AR behaviour.
- For a quick Editor check, open the project in Unity Hub, let Unity resolve
  [Packages/manifest.json](Packages/manifest.json), open
  `Assets/Scenes/MainMenu.unity` and press Play.

See the [setup guide](docs/SETUP.md) for additional development and
platform-specific steps, and the
[build environment guide](docs/architecture/BUILD_ENVIRONMENT.md) for tooling.
Some older setup instructions reference Unity 2022.3 or earlier package and
scene names. Follow the checked-in editor version, package manifest and
[enabled scenes](ProjectSettings/EditorBuildSettings.asset) if they differ.

## Sending changes

1. Find work in the [good first issue
   backlog](https://github.com/yazhi-lem/yazh-unity/labels/good%20first%20issue)
   or discuss a new problem in an issue first. Check whether someone is already
   working on it.
2. Fork the repository and create a focused branch from `main`. Keep the fix
   or feature small enough to review, and avoid unrelated generated files.
3. Preserve Unity asset/`.meta` pairs and GUIDs when editing or moving assets.
   Do not commit local Unity caches, signing files, or credentials.
4. Open a pull request against `main`. In the description, link the issue,
   describe the change, and list the checks you actually ran. For visible
   gameplay or UI changes, screenshots or a short recording of the change help
   reviewers. Identify platform-specific or other checks that you could not
   run instead of marking them as passed.

## Checks and continuous integration

The [Yazh-Unity CI/CD workflow](.github/workflows/build.yml) runs on pull
requests to `main`, pushes to `main` or `develop`, and manual dispatches.

- The **Validate Project** job runs without Unity. It checks for required
  project files and matching asset/`.meta` pairs. Models are optional.
- The **Build Android APK** job runs after validation on pushes or manual
  dispatches, not ordinary pull requests. It needs Unity license secrets,
  normally strips bundled model files, invokes `BuildScript.BuildAndroidCI`
  through game-ci, and uploads a debug-signed `Yazh-Android-APK` artifact.
  This is a testable APK, not a signed store release.
- The iOS Xcode export is a manual workflow dispatch with `build_ios` enabled;
  it is not a routine pull-request check. See [CI setup](docs/deployment/CI_SETUP.md)
  for build details and maintainer-only license configuration.

There is no automated Unity play-mode or edit-mode test job in the current
workflow. For code or asset changes, use the Unity Editor to check the affected
scene and behaviour; AR and platform builds require the appropriate device or
toolchain. For documentation-only changes, verify local links and stated
instructions against the checked-in project configuration. Do not request CI
credentials or start a store release to validate a contribution.
