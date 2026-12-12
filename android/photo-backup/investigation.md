# Android photo backup and Shared Library export

Phase 0 review of [c042cdf8](https://github.com/trevorswanson/Skykeep/tree/c042cdf84cfc4c486e84dca4529526da0acc2a8a), the observed head of both fork and upstream. Source references below use that revision. See the [implementation plan](implementation-plan.md) and [baseline and verification procedures](validation.md).

**Stop for review.** Existing Android backup is a useful starting point. The code establishes that Skykeep reads Shared Libraries. It cannot establish who contributed each asset, how Apple moves it or whether its identifiers survive. Those questions affect both correctness and privacy.

## From camera to iCloud

Android paths below are relative to [the application package](../../android/app/src/main/kotlin/io/github/yashwanthkamireddi/skykeep).

| Stage | Source evidence | Implication |
| --- | --- | --- |
| Opt in | ui/Main.kt around 664–749 and sync/PhotoBackup.kt lines 48–105 | Off by default. A since time selects new media and zero includes existing media. Charging and mobile data are configurable. Unmetered networks can include Ethernet. |
| Work | sync/Account.kt, sync/PhotosSync.kt and sync/PhotoBackup.kt lines 120–182, 376 onward | Account setup schedules work. Sync can trigger an immediate run. WorkManager uses a six-hour periodic job and a one-shot media watcher. Account tags guard against sending to the wrong signed-in user. |
| Discovery | sync/PhotoBackup.kt lines 198–233 | Images and videos across external MediaStore are scanned without a directory predicate. Android 11+ tracks generation and store version. Older devices use overlapping added-time scans. Keys combine store version and content URI. A rename retaining the row can be recognized, a new row can change the key. |
| Recovery | sync/PhotoBackup.kt lines 284–374 | SharedPreferences holds progress, retry keys and attempts. Failed items drop out after five attempts. Refusals can be logged and skipped. An actionable durable failure list and backoff are needed. |
| Bytes | sync/PhotoBackup.kt original and send | A temporary cache copy is passed to Rust and cleaned up. Android can redact GPS without ACCESS_MEDIA_LOCATION. Preserve this permission boundary. |

In [quince-mobile](../../crates/quince-mobile/src/photos.rs#L451), photo_backup resolves the personal library zone, checks an earlier Apple-assigned record before resending, and uses the [photo_uploads journal](../../crates/quince-core/src/schema.rs#L419). A successful send stores the Apple asset ID. A duplicate response can settle the upload without identifying a particular remote asset. This is insufficient evidence for authorship. A failed lookup defers the send, but a successful lookup with no personal record permits a retry. If a pending upload moved to a shared zone, that absence alone would be inconclusive. Check both membership history and the existing journal before staging a second copy. The code supports retry and reconciliation, with no guarantee of byte-offset resume.

[photos_upload.rs](../../crates/quince-icloud/src/photos_upload.rs#L24) accepts JPG/JPEG, HEIC/HEIF, PNG, GIF, TIF/TIFF, WebP, MOV, MP4, M4V and DNG by extension. Server codec refusals remain possible. DNG acceptance does not cover arbitrary camera RAW files. Single-file upload does not demonstrate paired Live Photo creation.

## From iCloud to Android

1. Android sync/PhotosSync.kt triggers a paged metadata pass via UniFFI. [pass.rs](../../crates/quince-sync/src/pass.rs#L756) enumerates Shared Libraries after a successful personal pass. [shared_libraries](../../crates/quince-icloud/src/photos.rs#L128) discovers SharedSync-* zones across private and shared databases. Each zone has its own photos:<zone> token. A successful personal pass alone cannot certify shared catch-up. Listing and per-zone fetch errors can leave work incomplete.
2. [photo_of](../../crates/quince-icloud/src/photos.rs#L539) joins asset information with the master resource. [Photo](../../crates/quince-core/src/photos.rs#L40) carries identifiers, dimensions, type, dates, flags and media information. [put_photos_in](../../crates/quince-core/src/photos.rs#L1940) updates zone membership by photo ID. A null zone denotes personal membership. The same-ID fixture around line 2398 establishes local behavior only.
3. [shared.rs](../../crates/quince-core/src/shared.rs#L210) tracks library zone, database and owner. The owner identifies the library context. The inspected parser and persisted model expose no verified per-asset contributor. A creator, last editor, camera owner and contributor can be different people. Shared Albums have separate membership tables and are outside this feature.
4. Android ui/Photos.kt switches between Both, Personal and Shared. The mobile photo_set_library changes the view. The inspected CloudKit operations cover flags, metadata and album membership. No native personal-to-shared move surfaced in the Android, mobile or photo service code. Adding to an album would not change library membership.
5. [Android photo_file](../../crates/quince-mobile/src/photos.rs#L622) selects display links. Full can fall back to medium. [download_choice](../../crates/quince-icloud/src/photos.rs#L1545) prefers the master for Originals but can select another slot. Require the original resource explicitly. [Links](../../crates/quince-icloud/src/photos.rs#L396) distinguishes original bytes, playable video and the Live Photo companion MOV. HEIC and RAW display support does not prove byte fidelity. Edited renditions and library-only metadata may differ from the original file.

[Core backup](../../crates/quince-core/src/backup.rs#L69) tracks pending copies and saved paths. Its shared-album query targets Shared Albums. Reuse copy bookkeeping where applicable, but keep Android publication history independent of desktop path reconciliation and index pruning.

## Upstream context

- [#312](https://github.com/YashwanthKamireddi/Skykeep/issues/312) and [#311](https://github.com/YashwanthKamireddi/Skykeep/issues/311) cover existing media and manual uploads. [#329](https://github.com/YashwanthKamireddi/Skykeep/pull/329) covers progress and retry.
- [#316](https://github.com/YashwanthKamireddi/Skykeep/pull/316) covers duplicate receipts and [#345](https://github.com/YashwanthKamireddi/Skykeep/pull/345) covers filenames and location.
- [#386](https://github.com/YashwanthKamireddi/Skykeep/pull/386) and [#426](https://github.com/YashwanthKamireddi/Skykeep/pull/426) cover session recovery.
- [#144](https://github.com/YashwanthKamireddi/Skykeep/pull/144) concerns shared assets in personal albums. It does not establish a native move operation.

Follow [CONTRIBUTING](../../.github/CONTRIBUTING.md#commits-and-pull-requests). Keep each branch focused, describe the result in the commit subject, record verification and use synthetic fixtures. Start UI discussion with the problem and a sketch, and include light and dark screenshots for UI reviews. Discuss new dependencies in the issue first and localize Android strings. Keep credentials, personal records and generated bindings out of Git.

## Reusable download code

[quince-backup](../../crates/quince-backup/src/backup.rs#L806) already resolves the right database and zone. Its copy routine around line 921 uses Originals, checks expected sizes where available, dates files and handles the original MOV separately. Extract this resource planning and verification for mobile reuse. Keep filesystem naming, folder reconciliation, album links and free-up operations out of the Android export path.
