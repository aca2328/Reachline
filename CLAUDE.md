# CLAUDE.md

Native macOS dashboard (AppKit, Swift 6) monitoring ICMP/DNS/HTTPS probe latency to a fixed set of targets.

## Commands
- Run in dev: `swift run Reachline`
- Build release: `swift build --configuration release`
- Package `.app` (universal, ad-hoc signed): `./bundle.sh`; publish a GitHub release `v1.0.<commit count>` with the zipped app: `./release.sh <changes.md>` (needs a clean tree pushed to `main`). The file lists the release's new features and changes, user-facing, and goes at the top of the notes; the script refuses to run without it
- Legacy bash TUI (still maintained as fallback): `./dashboard.sh`
- Run unit tests: `swift test` (Swift Testing, in `Tests/ReachlineTests/`). Requires full Xcode installed (not just Command Line Tools) — without it, `swift test` can't locate the `Testing` framework.
- Launch a build without touching real settings: `CFFIXED_USER_HOME=<tmp dir> .build/Reachline.app/Contents/MacOS/Reachline`
- Read an installed app's version with `/usr/libexec/PlistBuddy -c "Print CFBundleVersion" <app>/Contents/Info.plist`, not `defaults read`: cfprefsd caches the plist, so after an update it can keep reporting the old version.
- Measure memory with `footprint <pid>`, not RSS, which includes shared system memory and reads far higher.
- Without Xcode, test logic by copying the types into a scratch `swiftc` harness; replace `open` in `Updater.swapScript` there so no test copy launches.

## Architecture
Single file: `Sources/Reachline/main.swift` (~1800 lines).
- `ProbeTarget`/`ProbeRow` — target list + per-target running state/history. `TargetStore` loads the list from `~/Library/Application Support/Reachline/targets.json` (falls back to `defaultTargets` if missing or undecodable); `TargetEditorController` edits it from the popover. `dashboard.sh` keeps its own hardcoded list
- `ProbeEngine` — validates and executes probes by shelling out to `/sbin/ping`, `/usr/bin/dig`, `/usr/bin/curl`; pure parsing logic (`parsePingOutput`, `parseDigOutput`, `parseCurlOutput`, `isIPv4`, `isHostname`) is split out from process execution so it's unit-testable
- `ProbeGraphView` — custom NSView drawing the neon multi-line latency graph (Catmull-Rom smoothing, glow, floating labels)
- `Updater` — checks GitHub for the latest release, then downloads, verifies, and swaps in the new app using a detached shell script that waits for the app to quit. `parseRelease` is pure and unit-tested
- `LoginItem` — asks once at launch (remembered in `UserDefaults`) whether to register with `SMAppService.mainApp`; only when installed in an Applications folder
- `DashboardController` — AppKit app delegate; owns the window, the menu bar status item/popover, and the per-probe scheduling loop. Runs as an accessory app (no Dock icon); closing the window keeps it running, quit from the popover

## Gotchas
- `CommandRunner` reads the pipes before `waitUntilExit`: output over the 64 KB pipe buffer would otherwise block the child until the timeout.
- Each probe runs its own independent async loop (`probeOnce`/`scheduleNext`), not a shared refresh timer — a slow target never blocks the others. Refresh interval is per-`ProbeType` (`ProbeType.refreshInterval`), not a single global constant — heavier probes (`HTTPS_GET`, `DNS_AUTH`) refresh less often than `ICMP_ECHO`.
- Probes require system binaries at fixed paths (`/sbin/ping`, `/usr/bin/dig`, `/usr/bin/curl`); missing ones mark a row `CONFIG_BAD` rather than failing the app.
- `Updater` depends on `release.sh`: the `v1.0.<build>` tag, the `Reachline.zip` asset name with `Reachline.app` at its root, and the `org.camerlo.Reachline` bundle ID. Changing any of them silently stops updates for installed copies.
- App version is derived at runtime from `git rev-list --count HEAD` (see `buildNumber`), not hand-bumped — don't add a manual version constant.
- The graph is time-based: samples are timestamped when a probe completes, and a 60 fps timer only advances `ProbeGraphView.now`. The right edge deliberately shows `now - displayDelay` (4s, just over the slowest cadence) so the newest segment sits between known samples and never reshapes — keep `displayDelay` above the largest `refreshInterval`.
- Performance: no `setShadow` blur in per-frame drawing — CG computes it with a CPU convolution every frame (measured ~77% vs ~30% CPU with the window open); the neon glow is layered translucent strokes instead. The 60 fps frame timer only runs while the dashboard or popover is visible (`startFrameTimer`/`stopFrameTimerIfIdle`, driven by occlusion and popover delegates), the dashboard window is created with `defer: true` and drops its layer contents on close, and the status item image is only rebuilt when overall health changes — keep all of these, they're what keep the menu-bar-idle state near 1% CPU / 16 MB.
- Design is shared with Cpuline: `Palette`, the graph canvas (radius, title/axis fonts, glow and end-dot sizes), the bare graph in the window and the popover's panel must stay identical to Cpuline's. Mirror any styling change in the other app.
- Popover layout: `preferredContentSize = fittingSize` is required or the side margins collapse. The latency column and button row reserve their widest text ("config bad", "Updating…"), so later text changes can't overflow; check any new label against that.
- User targets live outside the bundle, so updates never touch them, but every version must still decode older `targets.json` files: a decode failure silently shows `defaultTargets`. Add `ProbeTarget` fields only as optionals or with defaults, never rename fields or `ProbeType` raw values; `TargetStoreTests` pins the released format. `save` moves an unreadable file aside (`targets.unreadable-<time>.json`) instead of overwriting it.
- `TargetStore.legacyDirectoryURL` deliberately keeps the old `ReachabilityDashboard` name to migrate existing settings; don't remove it in name cleanups.
- Updates: running copies only check at launch and daily (a failed check retries hourly), so restart the app to see a new release immediately. A bug in the update path can't be fixed by an update; affected copies need a manual install.
- `SMAppService.mainApp.status` can report `.notFound` rather than `.notRegistered` for ad-hoc signed bundles, so don't gate on `== .notRegistered`.
