# Chain One

Offline, ad-free Android app for storing crochet patterns (from URLs and PDFs) with a built-in row/stitch counter. Personal use, published open source on GitHub (GPL-3.0-or-later).

## Tech stack
- Kotlin, Jetpack Compose (Material 3), single-activity architecture
- Room for local storage; MVVM with ViewModels and Kotlin Flow
- Jsoup for HTML parsing; Coil for images
- Min SDK 26, target latest stable SDK
- Ask before adding any dependency not listed here

## Core rules
- Offline-first: the network is used ONLY when importing a pattern from a URL
- No analytics, ads, accounts, or cloud services
- Imported images and PDFs are stored locally in app storage
- Always keep a pattern's original source URL
- Every parsed field must be editable by hand
- Counter changes save automatically
- Untrusted input stays contained: files from other apps only as `content://` (`SharedItem`), the saved-page WebView loads only its own folder, only http(s) links open, copies in are capped (`FileStore.MAX_IMPORT_BYTES`, download limits in `PatternImporter`), and backups unpack only the files they list, no bigger than listed

## Features (see milestones)
- Import from URL (paste screen + Android share sheet), with a readable-snapshot fallback when parsing is poor
- Import and view PDFs (Storage Access Framework)
- Library: search, tags, favorites, status (Want to make / In progress / Finished)
- Multiple named counters per pattern: large tap targets, undo, optional volume-button counting, keep screen awake
- Backup: export/import everything as a single zip

## Milestones (build in order; app must compile and run after each)
1. Project setup, data model, manual pattern entry, library screen
2. URL import + share sheet (moved ahead of the counter at the owner's request)
3. Search, tags, status (moved ahead of the counter at the owner's request)
4. Counter
5. Row highlighting: the Instructions tab highlights the row the counter is on (added at the owner's request)
6. PDF import and viewer
7. Backup/restore

## Working style
- I don't have any experience with Android development; explain any steps I need to do in Android Studio
- Propose a plan before large changes and wait for approval
- Write unit tests for the parser and database layer
- Run a build after changes and fix errors before saying a step is done
- Keep README.md build instructions up to date

## Conventions
- Package / applicationId: `io.github.juliegaunt.chainone`
- Versions live in `gradle/libs.versions.toml`; AGP 9 uses built-in Kotlin (no `kotlin-android` plugin)
- Manual DI via `AppContainer`; ViewModels use `viewModelFactory { initializer { appContainer ... } }`
- Navigation Compose with string routes (`ui/navigation/ChainOneNavHost.kt`)
- File paths in the DB are relative to `filesDir`, under `patterns/<id>/` (see `FileStore`)
- UI strings go in `res/values/strings.xml`
- Each screen's `XScreen.kt` holds the scaffold and wiring; its parts live in their own files beside it (e.g. `OverviewTab.kt`, `CounterCard.kt`, `LibraryTopBar.kt`). Pieces used by several screens go in `ui/components` (`ConfirmDialog`, `RenameDialog`, `ProgressRow`, `ErrorCard`, `PatternCover`, `StatusChip`); reuse them rather than building another `AlertDialog`
- Data access is one DAO and one repository per area: patterns (`PatternDao`/`PatternRepository`), PDFs (`PdfDao`/`PdfRepository`), categories (`CategoryDao`/`CategoryRepository`), counters (`CounterDao`/`CounterRepository`), backups (`BackupDao`/`LibraryBackup`)
- Logo source is `design/chain-one-logo.svg`; `ic_logo.xml` and `ic_launcher_foreground.xml` are hand-converted from its path
- The launch screen (Android 12+, `values-v31` and `values-night-v31` themes) uses `ic_splash.xml`: the same logo path plus "Chain One" as Noto Sans Medium outlines (made with fontTools), kept inside the 192dp circle of the 288dp canvas
- DB tests use Robolectric (`./gradlew testDebugUnitTest`)
- F-Droid will publish the owner-signed APK once its build reproduces it (reproducible builds, chosen 2026-12-12), so release builds must stay byte-for-byte reproducible: `dependenciesInfo` stays off (F-Droid rejects that signing block), Gradle runs on Java 25, and a release is built from a clean clone of its tag (see `RELEASING.md`; keep it up to date). Store listing is `fastlane/metadata/android/en-US/` (add `changelogs/<versionCode>.txt` every release)
- Releases are signed from `keystore.properties` (gitignored; the key lives in `~/AndroidKeys/`, never in the repo). Never read or print that file's passwords. Debug builds use applicationId suffix `.debug`, so they install beside the real app
- Saved web pages hide the site's own promotions (`Promotions`: "link to purchase/pin" descriptions, pictures linking to shops or Pinterest, promo file names, short "click here to buy" lines, and short lines introducing a hidden one such as "Want to pin it for later?") by marking them `data-chain-one-hidden`, never deleting; a style rule in the page hides them. `SavedPageEditor` hides a picture by hand, shows all again, and tidies pages saved before this once (the `chain-one-tidied` meta tag records the tidy version; pages at an older version only get the newer steps, around what is already hidden). Hidden parts stay out of Instructions and cover photos
- The network is used only in `data/importer/WebClient.kt`; imports wait in `cache/imports/<id>/` (`ImportStaging`) until saved from the review (edit) screen
- Schema changes: bump the version, add an `AutoMigration` (or a manual one), commit the new `app/schemas/*.json`, and extend `MigrationTest`
- `InstructionRows` finds rows ("Row 3:", "Rnd 3", "R7-R19:", "3.") and splits them into sections where numbering restarts; the main counter's `rowSection` picks the section
- Counter values are totals; repeat counters derive "3 of 4, repeat 2" via `RepeatProgress`. Undo pops `counter_history` per pattern (capped at 200). The counter bar under the reading tabs (and volume-key counting there) appears only once a counter is above 0 (`CounterUiState.isStarted`)
- Categories (schema v5): a `categories` table (name, comma-separated `extraWords`, `position`) and `patterns.categoryId` (hand-picked, `SET_NULL` on delete). `CategoryMatcher` decides a pattern's category from the title's main item: only the first part counts (split at with/and/bonus/for/&/dash/colon…), read right to left, the last word a category recognises wins; once an uncategorized item is passed only a category's own non-item words count (so "Cap Sleeve Cardigan" isn't a hat). Words are whole and plural-folded by `baseForm`; built-in synonyms live in `ItemFamilies` (broad families are only joined through their general words); a hand-picked category beats the title. `CategorySuggestions` proposes families (by each title's main item) and words shared by titles in "Other". Folded sections are a setting (`AppSettings.foldedSections`). Backups are format version 2 (categories); version 1 backups still restore
- Library filters are one SQL query built by `LibraryQuery` (LIKE search, all-of tags) that loads only the card fields (`PatternSummary`); tags are NOCASE-unique and unused ones are deleted automatically. Status and tag filters only show (and only apply) while the search area is open; closing it clears them, but not favorites
- PDFs are `pattern_attachments` rows; `PdfImporter` stages them like web imports (title from file name, page 1 as cover). Rendering is Android's `PdfRenderer` via `PdfPages` (one thread per open PDF); Robolectric can't render, so tests use a fake `PdfInspector`
- Backups (`LibraryBackup`): one zip with `backup.json` (`BackupJson`, versioned; every field written out by hand, no undo history) and `files/patterns/...`. Restore replaces everything: unpack to `filesDir/.restore`, swap folders, then `BackupDao.replaceAll` in one transaction (keeps ids, so paths match), rolling the files back if the database refuses. New tables or columns must be added to `BackupJson` and `BackupTest`
- `ui/pdf`: `PdfViewer` draws pages itself in one canvas (custom zoom/pan/fling, then sharp re-renders of the visible area); `PdfViewport` holds the zoom/scroll maths; `PdfOverlay` the buttons. The row marker is stored per PDF as page + fractions of page height (schema v4)
- Parser test pages in `app/src/test/resources/pages/` are hand-written; never commit copies of real pattern pages

## Progress
- Milestone 1 done (all tables exist; schema v1 in `app/schemas/`)
- Milestone 2 done (URL import + share sheet, pink #D14D72 theme, "ch1" logo as icon and library title)
- Milestone 3 done (search, status and tag filters, tag rename/merge/delete, status badge on cards and pattern page)
- Milestone 4 done (counter; schema v2 for repeat counters)
- Milestone 5 done (row highlighting; schema v3 for `counters.rowSection`)
- Milestone 6 done (PDF import, viewer, row marker; schema v4). Links to PDFs on the web import screen import the PDF
- Milestone 7 done (backup/restore). All planned milestones are done
- 1.0.0 released 2026-10-30 on GitHub Releases (tag `v1.0.0`, `chain-one-1.0.0.apk`). Signing certificate SHA-256: ea5c32b25e8ada5f9061e4c60f23151dee223013ddd319b8900377c3a1382560. For each release: raise `versionCode`, set `versionName`, `assembleRelease`, test on the phone, tag `vX.Y.Z`, attach the APK
- Categories done (schema v5; the owner tried them on their real library). 1.1.0 (versionCode 2, categories) released 2026-10-31 on GitHub (tag `v1.1.0`); it installed over the owner's 1.0.0 and upgraded the database cleanly
- 1.2.0 (versionCode 3) built 2026-11-05: labelled Category and Tags on the Overview; tag suggestions only while typing; saved web pages hide the site's own "buy"/"pin" graphics and the lines introducing them (press-and-hold hides a picture, ⋮ → Show hidden pictures undoes it; the page keeps its place); the counter bar on the reading tabs appears once counting has started; AGP 9.5.1. 159 tests; checked against the owner's example page (ineeditcrochet.com Bauble gloves) and on the emulator; installed over 1.1.0 on the owner's phone with the library intact. Tag `v1.2.0`, `chain-one-1.2.0.apk`
- F-Droid in progress (2026-12-12): `dependenciesInfo` off, fastlane listing (icon, 5 screenshots from the owner's phone, `changelogs/4.txt`). 1.2.1 (versionCode 4, no app changes) tagged `v1.2.1` and built from a clean clone of the tag. Next versionCode: 5. The fdroiddata recipe (`Binaries` = the GitHub release APK, `AllowedAPKSigningKeys` = the certificate above, `sudo` installs openjdk-25) reproduced the GitHub APK byte for byte in F-Droid's buildserver container (podman, following their CI job). Release steps are in `RELEASING.md`. Merge request opened on GitLab fdroiddata 2026-12-12 ("New app: Chain One"); its pipeline needs F-Droid to trigger it (GitLab wanted phone/card verification, so a comment asks them to). Waiting for review. Possible later: row highlighting on the Web page tab (would need scripts enabled for the app's own code only); copying a PDF's text into Instructions (Android 15+ only)
