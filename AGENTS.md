# InfoSpace

Native macOS 26+ SwiftUI workspace SDK (`InfoSpaceCore`, `InfoSpaceUI`) and demo app (`App`) for resizable panels.
Docs: [README](README.md) · [SDK API](docs/API.md) · [CONTRIBUTING](CONTRIBUTING.md) · [Validation](docs/01-development-validation.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Toolchain: Xcode 26.6+ (`export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`), Swift 6.3, Homebrew `xcodegen`/`swiftlint`, Python 3.
- Root `package.json` is metadata/version-only — never install Node deps; sync `project.yml` via `python3 scripts/version.py --sync`.
- Local check: `./scripts/check.sh` (version, check-only `./scripts/lint.sh`, tests, examples, release build); format via `./scripts/format.sh`.
- Native build: `./scripts/build.sh -quiet` (XcodeGen + xcodebuild; CI sets `INFOSPACE_BUILD_CONFIGURATION=Release`).
- UI check: `python3 scripts/verify-ui.py` needs an unlocked desktop, targets its own PID/window, and writes to gitignored `.local/inspections/`.

## Invariants

- Keep layout, spans, protected spaces, and host hooks generic; consumer APIs, account data, and agent behavior stay outside the SDK.
- Preserve panel/editor identity; use `resizeGrid` to retain user panels (`setDimensions` is demo-only and may drop out-of-bounds content).
- Localize built-in text via `InfoSpaceLocalization`/`InfoSpaceText`; keep defaults, custom content, and host language outside layout state.
- Observe continuous drag at canvas geometry level without rebuilding consumer factories; preserve live resizing, hidden viewport, and outer bounds.
- Preserve explicit accessibility containers so enclosing identifiers never replace child action identifiers.
- Root `package.json` owns release version; `project.yml` and `CHANGELOG.md` must match (`python3 scripts/version.py`).
- Releases ship Swift source (no signed/notarized demo) and need authorization; past runs and geometry projections are not current UI evidence.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)); no automated CD workflow.

- `G2` (no third-party Swift deps), `L2` (no worker runtime), `L3` (no HTTP API), `P1` (Swift source): `N/A`; `L4`: `manual` (unlocked desktop).
- `L1` runs `swift test` + `InfoSpaceExamples` (no coverage floor); local hooks are `planned` — run `./scripts/check.sh` and `./scripts/build.sh -quiet`.
