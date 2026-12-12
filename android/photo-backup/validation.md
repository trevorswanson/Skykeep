# Baseline and validation procedure

[Investigation](investigation.md) · [Proposed changes](implementation-plan.md)

## Phase 0 record

The source checkout was c042cdf84cfc4c486e84dca4529526da0acc2a8a, Skykeep 0.1.61, on Debian 13 x86_64. Only review documents were added. These results describe existing behavior. None of the proposed features have been exercised.

| Check | Result |
| --- | --- |
| Node workflow pinning test | Passed, one test |
| quince-core development build | Passed with the locked dependency graph |
| quince-icloud library | Passed 757, failed 0, ignored 0 |
| quince-sync library | Passed 61, failed 0, ignored 0 |
| quince-core library | Passed 254, failed 0, ignored 1 (IPC paging needs a real library copy) |
| quince-mobile host library | Passed 17, failed 0, ignored 0 |
| Android debug app, JVM tests and instrumentation APK | Blocked during task dependency resolution. Gradle 9.9.1 ran and plugins resolved after proxy configuration. Android SDK location was missing. No APK or JVM result. |
| Full scripts/check.sh and desktop build | Not run. The complete desktop toolchain and Android prerequisites were unavailable. |
| Device, Apple accounts and household sharing | Not run. No signed-in test device or authorized paired accounts were provided. |

Across the four Rust suites, 1,089 tests passed and one was ignored. The first sandboxed iCloud run reported 275 failures, including a permission denial binding a loopback TCP listener in bounded.rs. Rerunning with local sockets available and proxy bypass for loopback passed all iCloud and sync tests. These use local fixtures and do not verify live Apple behavior.

## Reproducing the baseline

Use a clean checkout of the recorded revision. Follow [host setup](../../.github/CONTRIBUTING.md#linux-desktop) for the C compiler, pkg-config, GLib, GStreamer core and base development libraries, D-Bus and related dependencies. Rustup should use the repository pin (1.98.1). Linux host tests link platform dependencies that an Android target build may omit.

```sh
node --test .uiverify/workflows-pinned.test.mjs
cargo build --locked -p quince-core
cargo test --locked -p quince-core --lib
cargo test --locked -p quince-sync -p quince-icloud --lib
cargo test --locked -p quince-mobile --lib
```

The initial combined Rust invocation failed at glib-sys. Staging Linux development dependencies in a temporary directory resolved it. The core suite used repository defaults. To reuse the unoptimized test builds for the other three packages, insert the following flags after cargo test.

```sh
--config 'profile.test.package."*".opt-level=0' --config profile.test.opt-level=0
```

For the Android build use [the upstream setup](../../.github/CONTRIBUTING.md#android), JDK 17, Android command-line tools and an SDK root in ANDROID_HOME. Use a machine with approved SDK licenses. From the repository root run

```sh
sdkmanager "platforms;android-37" "ndk;30.0.16248370"
export ANDROID_NDK_HOME="$ANDROID_HOME/ndk/30.0.16248370"
rustup target add aarch64-linux-android x86_64-linux-android
cargo install cargo-ndk --version 4.1.2 --locked
cargo install cargo-about --version 0.9.3 --locked
cd android
./gradlew assembleDebug testDebugUnitTest assembleDebugAndroidTest
```

Gradle builds both Android engine targets, generates UniFFI bindings and prepares licenses before the app. Keep generated files out of commits. Run scripts/check.sh from the root on a fully provisioned host before submitting code.

Use a disposable test device or emulator. Install matching debug and test APKs, inspect the runner with `adb shell pm list instrumentation`, then run reviewed test classes via `adb shell am instrument -w -e class <qualified-test-class> <test-package>/<runner>`. Follow the [Android instructions](../README.md) and avoid Gradle connected tasks that uninstall the application. BackupSessionTest covers JVM session decisions. The existing PhotoSyncTest exercises contact pictures, so it cannot validate iCloud Photos.

## Apple verification required before implementation

Use an explicitly authorized isolated Shared Library with two consenting participants and disposable synthetic images and videos. Keep all raw records, links, credentials, account IDs and media private. Use consistent synthetic aliases in any fixtures. Do not run mutation probes against a production account.

1. As owner and invitee, inventory the same zones, tokens, asset and master identifiers, resource sizes and original hashes. Confirm an independent mapping from each authenticated account to the participant identity namespace.
2. Have each participant contribute a distinct image using Apple's native client. Repeat with an old image, an edited image, a video and a Live Photo. Examine both participants' views. Have the other participant edit an item. A candidate contributor field must distinguish the two origins, survive the edit and identify self from both perspectives. Unknown or contradictory values block self-filtering.
3. For a native move, compare before and after membership, IDs, hashes, dates, captions and paired resources. Record whether the source disappears before the destination arrives. Determine the actual supported operation, permissions, acknowledgement and per-item error reporting from authorized client evidence. Observing an end state alone cannot establish a safe write operation. No upload-and-delete fallback.
4. Replay incremental sync from the prior token and compare with a fresh read. Confirm the old photo arrived through membership, and inspect duplicate pages and token expiry. Test additions while the baseline is being built. Identify how to recover a missing intermediate response before retrying.
5. Compare the master bytes to a trusted unmodified-original download. Test missing masters, expired links, independent Live Photo parts, HEIC, DNG and representative video codecs. Record any transformations and embedded versus library-only metadata separately.

Report a supported, unsupported or unresolved conclusion per capability. Return for review before code changes if any critical capability remains unresolved.

## Acceptance matrix for later branches

Each automated case below is proposed coverage. Device checks require a separate run, with real Apple accounts for cloud behavior.

| Scenario | Automated check | Integration evidence |
| --- | --- | --- |
| 1. New camera photo | Race watcher and periodic work against the same row | Exactly one personal asset after repeated sync |
| 2. Video | Stream a large fixture and classify codec refusal | Compare playable personal original and metadata |
| 3. Interrupted upload | Fail before and after Apple assigns an ID, restart and reconcile | Interrupt network and kill process, count server copies |
| 4. Self move | Match contributor and transfer aliases across same or changed IDs | Move Android upload with Other participants only active, verify zero exports |
| 5. Other participant | Replay shared pages, verify one claim per resource | Exactly one published file after repeated sync |
| 6. Old capture, new contribution | Insert old capture date after committed baseline | Contribute historical media from the second account |
| 7. Media visibility | Check URI, MIME, timestamps and pending state | Open the completed file in a separate Android media app |
| 8. Loop prevention | Reject overlapping paths, renamed exports and matching bytes | Move exported media into a source directory and verify no enqueue or upload |
| 9. Restart | Crash before and after publication and receipt commit | Reboot device, verify unchanged counts and recovered pending work |
| 10. Independent deletion | Retain receipts through index pruning and local removal | Remove distinct disposable copies on each side, confirm the other survives |
| 11. Existing Photos | Run sync, paging, flags, album, viewer and manual upload regressions | Browse all three views and manually upload |
| 12. Quality gate | Run host suites, migrations, JVM tests and APK builds | Record device model, OS, account roles, failures and skipped cases |

Also cover API 29 and current Android, partial access, lost location permission, store rebuilds, changing folders, metered Wi-Fi versus Ethernet, revoked membership, account switching, filename collisions, storage exhaustion and failures between Live Photo parts. Check both opt-ins remain off on a fresh install and existing backup preferences survive migration.
