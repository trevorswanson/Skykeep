# Proposed Android photo transfers

[Investigation](investigation.md) · [Verification](validation.md)

Review the unresolved Apple behaviors before beginning these changes. Use separate feature branches from the fork's current main and draft PRs against the fork after review. Obtain explicit approval for upstream PRs. Keep each direction independently opt-in. No external server, Google credentials, Google dependencies or filesystem bridge are required.

## 1. Extend backup on feature/android-photo-backup

- Extend sync/PhotoBackup.kt and ui/Main.kt. Keep existing opt-ins, folder coverage and network preferences on upgrade. New configurations default off, with DCIM/Camera, new items only and Wi-Fi only. Let users select multiple folders and include existing files. Identify folders by volume and normalized relative directory, matching path boundaries including subdirectories. Reject overlapping export roots. Always exclude prior export destinations and recorded exports.
- Keep WorkManager periodic and change triggers, charging support and account tags. Check actual Wi-Fi transport at dispatch and before each send. Retain the existing unmetered choice separately. Pause on lost permission, network, disabled settings or account change. Explain limited-library and location access. Never broaden permissions automatically.
- Track discovery per volume and selected folder. Persist candidates before advancing progress. Ignore pending and trashed media, and rescan safely after version changes. When adding a folder, apply its existing/new choice independently. Persist a stable media reference and hash the original stream during staging. Check exclusion again before dispatch, including renamed and copied exports. Defer ambiguous matches when Android may have redacted original bytes.
- Extend quince-core schema.rs and photos.rs, quince-mobile photo_backup and the existing Android worker. Reuse photo_uploads and Apple record lookup. For uncertain sends, reconcile shared membership and aliases before interpreting a missing personal record as permission to resend. Preserve a failed item after automatic retries stop. Use exponential WorkManager backoff for transient failures, renew expired sessions and require explicit retry for refusals or exhausted attempts. Offer counts, last success and specific actions for access, storage, sign-in and unsupported formats. Keep manual uploads functional.
- Preserve source bytes and embedded metadata. Avoid transcoding and never delete source or remote files. Recheck a staged source if its size or version changes. Retire only app-owned temporary data.

## 2. Native contribution on feature/android-shared-library-contribution

Skip this branch if an existing workflow passes verification. Otherwise block it until the native operation, authorization and reconciliation behavior are established. Never simulate a move through upload and deletion.

Add an explicit Move to Shared Library action to ui/Photos.kt for eligible personal selections, with single and multiple selection, destination confirmation and per-item outcomes. Keep the view selector independent. Expose an account-scoped UniFFI operation through quince-mobile, orchestrate it in quince-sync and isolate verified Apple transport in quince-icloud.

Persist the intent before sending. Refresh source and destination after confirmation, record both asset and master aliases when available and commit the new membership with the mapping. Hold potential self-exports during reconciliation. On timeout inspect both libraries before retrying. Leave uncertain outcomes visible for review. Never resubmit confirmed items from a partially successful batch. Confirm preservation of original resources, dates, edits and Live Photo associations.

## 3. Export on feature/android-shared-library-export

### Discovery and contributor policy

Extend quince-sync pass.rs and photos.rs to persist membership observations with each applied page and token. Track completion separately for each SharedSync zone. Index changes must feed a durable queue even if Android dies before a worker is scheduled. Reconcile outstanding jobs at startup and on periodic work.

Start disabled. Offer existing assets or new contributions only. For new-only, show initialization until a complete baseline has been established for the selected zone. Record baseline members as seen and define the cutoff at the committed sync token. Explain that contributions during initialization can be included in that baseline. For existing assets, enqueue eligible current members once. On expired tokens compare the completed rebuilt membership set to the retained history. Never use capture date, page order, a view filter or a partial pass as evidence of arrival.

Default to Other participants only when verified. Hold unknown identities and show why. Never silently widen to Everyone. Enable Everyone only by explicit selection and Selected participants only with verified stable account mappings. Apply destination, duplicate and known-transfer safeguards in every mode. Everyone can include self-contributions from another device. If identity is unavailable, disable contributor modes. A separately reviewed limited option could skip known local uploads using transfer history and hashes, but would miss other-device contributions. Do not present that option as reliable self-filtering.

### Resource delivery

- Extend quince-icloud with strict master-original lookup and explicit Live Photo companion lookup. Share zone resolution, expected size and date handling from quince-backup without importing desktop folder cleanup. Keep existing viewer and download behavior. Recover expired links from the correct zone. Missing originals must wait or fail visibly.
- Expose claim, download, complete, fail and status operations through quince-mobile. Keep URLs and Apple authentication inside Rust. Stream into private staging with size and available integrity checks, recording a SHA-256 digest. Android owns content resolver access, permissions, WorkManager and notifications.
- Add sync/PhotoExport.kt and settings alongside existing backup controls. Default to Pictures/iCloud Shared on primary storage. Allow compatible public media directories. Use MediaStore Images or Video, RELATIVE_PATH, original MIME type, sanitized filename and collision-safe suffixes. On API 29+ reserve an IS_PENDING row, persist its URI and provenance before publication, copy verified bytes, set supported date fields and clear pending. Preserve embedded dates and GPS exactly as received. File modification times and gallery grouping require device verification.
- Publish Live Photo still and MOV as associated resources with distinct completion records. Retry only missing parts. Never substitute previews. Warn when storage is insufficient or a device cannot index an original format. Third-party folder backup remains a user-controlled Android setting.

### Identity and recovery shared across branches

Use additive SQLite migrations in the existing account library. Keep membership and transfer receipts independent of rows pruned by sync. Key export claims by account, origin library, canonical asset and resource part. Preserve alias mappings for moves. Track contributor when verified, local volume and URI, fingerprint, destination, attempt count, retry time and error category. A hash proves byte equality only. Never infer a participant from it.

Serialize claims by durable unique keys. Recover interrupted claims by checking known Apple records or reserved MediaStore rows before sending or publishing again. Reserve a unique staging name tied to the claim so a crash between insert and URI persistence can be reconciled. Record export provenance before a file becomes visible to the backup watcher. Preserve device-local exclusions across destination changes while keeping account histories private. On sign-out respect existing data clearing rules and require reconfiguration if provenance cannot be recovered.

Retain completed receipts when files disappear. A local deletion must never remove remote media or trigger automatic restoration. A remote deletion or departure from a library must never remove local media. Pause stale work and surface uncertainty instead of guessing after an identity change. Validate these guarantees with the [failure matrix](validation.md) before release.
