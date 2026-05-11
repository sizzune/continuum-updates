# Continuum

Continuum is a native macOS app with a menu bar companion for privacy-first workflow intelligence and activity tracking.

It keeps the original process-running tracker intact while adding contextual workflow reporting. Open Time is still the primary metric: it counts how long a tracked app process is running, including background time behind other windows.

Continuum v1.4.1 uses JSON schema version 8.

## Install Locally

For your own Mac, install it like a normal app:

```sh
chmod +x install_local.sh
./install_local.sh
```

The script builds the Release app, copies `Continuum.app` into `/Applications`, and launches it. After that, open Continuum from Applications or Spotlight.

## App Window And Menu Bar Companion

Continuum now opens as a normal macOS app window with a Dashboard-first shell and sidebar navigation.

- Launching Continuum from Applications or Spotlight opens the Dashboard.
- Closing the Dashboard window hides the window, but tracking keeps running.
- The menu bar item remains active as the lightweight tracking companion.
- Reopen the Dashboard from the menu bar with `Open Dashboard`, or relaunch Continuum from Applications or Spotlight.
- Quit only from the menu bar `Quit Continuum` item or the macOS app menu.

Phase 2 of the V3 foundation keeps the existing tracking engine intact while adding conservative workflow grouping, workflow sessions, workflow-aware timeline lanes, workflow analytics, and more disciplined macOS inspector/form layouts.

The Xcode project and scheme are still named `AppOpenTime` internally for safe migration history. The installed app name, bundle identifier, menu text, Settings, About window, exports, logs, and sync folder now use Continuum.

## Core Metrics

- Open Time: the tracked app process is running, even in the background.
- Active Time: the tracked app is frontmost and the Mac is not idle.
- Contextual Time: optional Accessibility title/label metadata grouped into contexts.
- Direct Core Scoring: MIRA is frontmost and an explicit scoring context, especially the `Score` window, is visible.
- Inferred Core Scoring: MIRA remains open in a recent scoring state while you briefly use another app for notes, references, ChatGPT, Safari, Finder, or PDFs.
- Combined Core Scoring: unique timeline coverage of Direct Core Scoring plus Inferred Core Scoring. Overlap is merged, not double-counted.
- Scoring Support: anchor sets, rubrics, resources, PDFs, exemplars, guidance, references, and related scoring materials.
- Total Scoring Workflow: Combined Core Scoring plus Scoring Support.

Continuum clamps scoring ratios so percentages do not display above 100 percent. In debug builds it logs warnings if metric hierarchy is violated, such as Active Time exceeding Open Time or scoring coverage exceeding Active Time.

## Tracking Profiles

Continuum supports multiple tracked apps and profiles:

- Generic App Tracking
- MIRA Scoring Workflow
- Development
- Creative Work
- Research
- Communication
- Admin

Tracked apps can also be categorized as Work, Communication, Research, Creative, Development, Admin, Break, or Unknown. Per-app settings include display name, bundle ID or keyword matching, category, profile, privacy level, multi-process counting, idle behavior, contextual rules, and continuity behavior.

The built-in MIRA profile keeps the specialized scoring workflow logic.

## MIRA Scoring Workflow

MIRA is tracked by exact bundle identifier when possible: `com.measurement-inc-mira`.

Continuum prioritizes MIRA context metadata in this order:

1. active or focused MIRA window title
2. selected or checked MIRA Window menu item, when accessible
3. focused UI element title
4. focused UI element description
5. ancestor or parent titles

If the MIRA window title is `Score`, it wins over noisy labels like `?`, blank values, numeric labels, user names, password fields, or `measurement-inc-remote`.

MIRA titles are normalized into:

- Score
- Log On
- Select Item
- Score Summary
- Terms and Conditions
- Measurement Incorporated / Scoring Resource Center
- Anchor Set
- Rubric
- Resource / PDF
- Unknown MIRA Context

Contexts are classified as Core Scoring, Scoring Support, Non-Scoring, Idle / Other App, or Unknown. For example, `G5 Bus Stop Anchor Set` normalizes to Anchor Set and classifies as Scoring Support.

## Persistent Scoring State

When MIRA enters Score, Select Item, or a scoring response workflow, Continuum enters Active Scoring State. This state can persist while another app is briefly frontmost if:

- MIRA is still running.
- the same logical session continues.
- there is no evidence that MIRA moved to Log On, Terms, account, setup, admin, or another non-scoring screen.
- the scoring continuity timeout has not expired.

Settings includes a Scoring continuity timeout:

- 2 minutes
- 5 minutes, default
- 10 minutes
- Until MIRA exits

During this window, background periods are classified as Background Scoring Workflow instead of Unknown MIRA Context when confidence is high.

## Reports

Reports include Today, Yesterday, This Week, Last Week, and Custom Range.

Each range shows:

- Open Time
- Active Time
- Direct Core Scoring
- Inferred Core Scoring
- Combined Core Scoring
- Scoring Support Time
- Total Scoring Workflow Time
- Focus Ratio
- Core Scoring Efficiency
- Scoring Workflow Efficiency
- Active Core Scoring Ratio
- Active Workflow Ratio
- Sessions
- Average Session
- Longest Session

Reports support All Macs combined, filtering by machine, machine breakdowns, per-app totals, per-category totals, and per-profile totals.

Charts use readable time units:

- `45s`
- `7m`
- `1h 22m`

## Context Breakdown And Timeline

Context Breakdown shows:

- context name
- raw context
- classification
- confidence
- total time
- percent of active time
- percent of scoring workflow time
- number of segments
- longest segment
- machine name

The timeline distinguishes Direct Core Scoring, Inferred Core Scoring, Scoring Support, Non-Scoring, Unknown, and Idle / Other App. Click a timeline segment to see raw context, normalized context, classification, confidence, inference reason, start, end, duration, and machine name.

Continuum reduces fragmentation by merging adjacent matching context segments in the same logical session when the gap is under the configured threshold. The default is 5 seconds, with a 10-second option. Very short blips under 2 seconds are merged into a neighboring context when reasonable.

## Settings

The menu item is Settings and the window title is Continuum Settings.

Settings includes:

- add or remove tracked apps
- Use Frontmost App
- exact bundle ID or keyword matching
- tracking profile
- category
- privacy level
- idle pause mode
- contextual tracking
- context merge threshold
- scoring continuity timeout
- launch at login
- iCloud Drive sync
- update settings
- machine display name
- reset today
- open log file
- export CSV
- reclassify existing logs
- reclassify and merge timeline
- recheck Accessibility permission

The About window shows Continuum, app version, schema version, build number, machine name, sync status, creator attribution, and this description:

`Continuum is a privacy-first workflow intelligence and activity tracking app.`

Creator attribution:

```text
Created by Bukunmi Oyeneyin
```

The Help & FAQ window explains metrics, scoring workflow inference, privacy, iCloud sync, troubleshooting, limitations, and why company-reported time may differ.

## Data Locations

Current local log:

```text
~/Library/Application Support/Continuum/ContinuumLog.json
```

Current backups:

```text
~/Library/Application Support/Continuum/Backups/
```

Legacy data is migrated from:

```text
~/Library/Application Support/AppOpenTime/
```

Continuum copies legacy logs, settings, backups, machine IDs, session history, sync metadata, and context history into the new Continuum folder without deleting the old folder.

## iCloud Drive Sync

iCloud Drive sync is optional and off by default. It uses your own iCloud Drive folder and no third-party server:

```text
~/Library/Mobile Documents/com~apple~CloudDocs/Continuum/
```

Synced files:

- `ContinuumLog.json`
- `ContinuumSettings.json`

Legacy iCloud data is migrated from:

```text
~/Library/Mobile Documents/com~apple~CloudDocs/AppOpenTime/
```

Tracking never depends on iCloud or network availability. Continuum writes the local log first, then attempts a debounced append-and-merge sync. If iCloud is unavailable, local tracking continues and Settings shows a non-blocking sync status.

Each Mac gets a stable local machine ID and editable machine display name. Reports combine machines by default and can filter or break down by machine.

Sync safety:

- atomic writes
- local-first tracking
- debounced sync writes
- merge by record ID and logical session ID
- preserve valid timestamps
- preserve separate sessions from separate Macs
- reject unsupported newer schemas instead of overwriting them
- do not sync Accessibility permission state, app path, TCC flags, or launch-at-login state

## Updates

Continuum uses Sparkle 2 for secure app updates.

Sparkle is used for:

- Check for Updates...
- manual update checks
- optional automatic update checks

The app target is linked against Sparkle and the `Check for Updates...` menu item plus Settings update controls are wired to Sparkle's `SPUStandardUpdaterController`.

Live update checks still require release values that are intentionally not committed yet:

- real appcast URL replacing `https://example.com/continuum/appcast.xml`
- real `SUPublicEDKey` from Sparkle's EdDSA signing workflow
- EdDSA-signed release archive
- hosted `appcast.xml`

Until those placeholders are replaced, Continuum shows a setup notice instead of attempting an unsafe update check.

Do not commit or share the Sparkle private key. Keep it local/private. Do not ship unsigned updates. Do not bypass Sparkle verification.

Good appcast hosting options include:

- GitHub Pages
- S3
- Cloudflare R2
- your own website

iCloud Drive sync is only for user timing/context metadata. It is not used for app updates, app downloads, or bundle replacement.

Local development installs still use:

```sh
./install_local.sh
```

Release helper:

```sh
chmod +x make_release_zip.sh
./make_release_zip.sh
```

The helper builds `Continuum.app`, validates code signing, creates a Sparkle ZIP in `releases/`, stages only the current ZIP plus `appcast.xml` in `releases/sparkle-feed/`, creates a manual-install DMG in `releases/`, verifies archive structure, writes SHA-256 checksums, and prints upload instructions. See `generate_appcast_instructions.md` for the full release checklist.

Sparkle ZIP updates and manual DMG downloads are separate:

- `Continuum-x.x.x-build-y.zip` is for Sparkle and must be referenced by `appcast.xml`.
- `Continuum-x.x.x-build-y.dmg` is for first-time/manual installs, GitHub Releases, or a website download.
- iCloud Drive is never used to deliver app updates.

For production cross-Mac releases, the app should pass:

```sh
codesign --verify --deep --strict /path/to/Continuum.app
spctl --assess --type execute /path/to/Continuum.app
```

If Gatekeeper rejects the app, sign with a Developer ID Application certificate, notarize, and staple before publishing broadly. The release helper prints Gatekeeper diagnostics and can be made strict with `REQUIRE_GATEKEEPER=1 ./make_release_zip.sh`.

## CSV Exports

Session export includes:

```text
Date,App,Bundle ID,Machine ID,Machine Name,Profile,Category,Open Duration,Active Duration,Direct Core Scoring Duration,Inferred Core Scoring Duration,Combined Core Scoring Duration,Scoring Support Duration,Total Scoring Workflow Duration,Context Summary,Start,End
```

Context export includes:

```text
Date,App,Bundle ID,Machine ID,Machine Name,Raw Context,Normalized Context,Classification,Original Context,Original Classification,Confidence,Inference Reason,Start,End,Duration,Logical Session ID
```

Daily summary export includes:

```text
Date,Machine Name,Open Time,Active Time,Direct Core Scoring Time,Inferred Core Scoring Time,Combined Core Scoring Time,Scoring Support Time,Total Scoring Workflow Time,Focus Ratio,Core Scoring Efficiency,Scoring Workflow Efficiency,Active Core Scoring Ratio,Active Workflow Ratio,Sessions
```

Daily summaries combine all synced machines by default.

## Privacy

Continuum does not record:

- screenshots
- screen recordings
- OCR or image analysis
- keystrokes
- document contents
- private text field contents

Continuum may store:

- process names
- bundle identifiers
- app/window titles
- Accessibility title/label metadata
- idle state
- session timing
- machine name and machine ID
- context classification metadata

Contextual tracking is optional. When enabled, macOS Accessibility permission lets Continuum read title and label metadata exposed by the tracked app. MIRA anchor set or resource titles may appear in reports only as metadata exposed by MIRA. Without Accessibility permission, Continuum still tracks Open Time and Active Time.

## Performance

Continuum is designed to stay lightweight:

- process polling every 7 seconds during normal tracking
- context polling every 2 seconds only when a tracked app is frontmost or scoring continuity is active
- slower polling when no tracked app is running
- reduced context polling while idle
- cached last known context/window state
- JSON writes only when records change
- debounced iCloud sync writes
- debug-only performance logs for poll, sync, and context-read duration

Continuum does not use OCR, screenshots, screen recording, image analysis, or busy-loop polling.

## Build From Xcode

1. Open `AppOpenTime.xcodeproj` in Xcode.
2. Select the `AppOpenTime` scheme.
3. Choose `Product > Run`.
4. Continuum opens the Dashboard and also appears in the macOS menu bar.

Command line build:

```sh
xcodebuild -project AppOpenTime.xcodeproj -scheme AppOpenTime -configuration Release -derivedDataPath /private/tmp/ContinuumDerivedData build
```

Using `/private/tmp` for command-line build products avoids synced-folder metadata that can interfere with local code signing.

## Version And Migration

Current app version: `Continuum v1.4.1`

App version and JSON schema version are separate:

- App version: semantic versioning, Major.Minor.Patch.
- JSON schema version: 8.
- Build number: from `CFBundleVersion`; increment this for every Sparkle release.
- Architecture: shown in About when available.

Future version rules:

- patch version for bug fixes
- minor version for new features
- major version for breaking changes

Keep app version, schema version, and `CFBundleVersion` separate. Sparkle compares build numbers for updates, while schema version controls data migration.

Migration keeps older logs intact and writes the updated schema after successful load. Existing records without machine metadata are assigned to the current Mac. Older Scoring / Non-Scoring records are mapped to the newer classification model where possible.

Manual reclassification actions create a backup before modifying logs:

- Reclassify Existing Logs
- Reclassify and Merge Timeline

These actions preserve record IDs, raw context, original classification where available, Open Time, Active Time, session history, machine IDs, and iCloud sync metadata.

## Limitations

- Continuum must be running to track precisely.
- Force quits and target app crashes are corrected by the next notification or polling pass, so end time can be off by up to the polling interval.
- If Continuum crashes and the target app is still running, the logical session resumes on next launch.
- If the target app quit while Continuum was not running, startup repair closes that session at the last saved observation time.
- Open Time is process-running time, not company billing time.
- Active Time depends on frontmost app and idle status.
- Inferred scoring is intentionally conservative but can differ from MIRA or company-side timers.

## Changelog

### 1.4.1

- Hardened the Sparkle release pipeline with clean feed staging, ZIP root validation, extracted-app signature checks, appcast version/build/URL validation, and release checksums.
- Added manual-install DMG artifact generation and validation while keeping Sparkle updates ZIP-based.
- Added Gatekeeper diagnostics and production-signing guidance without changing tracking logic, schema, MIRA behavior, iCloud sync, Sparkle runtime wiring, or persistence.

### 1.4.0

- Added V3 Phase 2 workflow intelligence foundation with built-in workflow types, conservative workflow classification, continuity-aware workflow sessions, confidence labels, and inference reasons.
- Added workflow-oriented Dashboard, Timeline, Reports, and Apps inspector surfaces while preserving existing MIRA scoring behavior exactly.
- Added reusable V3 inspector/form primitives for aligned labels, stable dropdown rows, grouped panes, and stronger Light Mode form structure.
- Kept schema 8, Sparkle updates, iCloud sync architecture, persistence, migrations, install scripts, and privacy constraints intact.

### 1.3.0

- Added V3 Phase 1 passive system-wide app discovery using macOS workspace events plus lightweight reconciliation.
- Added all-app Open Time, Active Time, and Background Time accounting while preserving the existing MIRA Scoring Workflow path.
- Expanded the Apps view with Pinned, Tracked, Discovered, Ignored, and System Hidden states, profile/category assignment, app icons, and today totals.
- Added Dashboard and Reports sections for current active app, top active/open apps, and background-running app totals.
- Kept schema 8, MIRA scoring logic, local persistence safety, iCloud sync, Sparkle updates, install script, and privacy constraints intact.

### 1.2.3

- Refined the V2 visual system with centralized, accessibility-aware Liquid Glass helpers for chrome, toolbars, status pills, inspector surfaces, and segmented controls.
- Tightened Dashboard grid rhythm with a capped reading width, consistent gutters, and steadier card heights in Light, Dark, and System appearances.
- Improved timeline/report visual polish while keeping dense analytics tables and settings forms on readable solid surfaces.
- Preserved tracking behavior, schema 8, migrations, iCloud sync, Sparkle updates, install script, logs, and MIRA workflow logic.

### 1.2.2

- Fixed System appearance mode so it clears explicit AppKit and SwiftUI overrides and follows the current macOS appearance again.
- Existing windows now refresh their app, window, and hosted-view appearance immediately when switching between System, Light, and Dark.
- Added a system-appearance refresh path so Continuum updates while in System mode when macOS appearance changes.
- Preserved tracking behavior, schema 8, migrations, iCloud sync, Sparkle updates, install script, logs, and MIRA workflow logic.

### 1.2.1

- Refined the V2 Dashboard into disciplined sections and wide/side card rows so Light Mode no longer feels scattered.
- Added restrained Apple-style material treatment to shared V2 cards, toolbars, status pills, sidebar chrome, and segmented controls.
- Improved Light Mode card boundaries, text hierarchy, status contrast, and dashboard visual rhythm while preserving the dark graphite/navy direction.
- Preserved tracking behavior, schema 8, migrations, iCloud sync, Sparkle updates, install script, logs, and MIRA workflow logic.

### 1.2.0

- Fixed macOS app-menu routing so Settings and About open inside the main Continuum shell instead of creating blank utility windows.
- Added System, Light, and Dark appearance modes with appearance-aware V2 theme colors and readable segmented controls.
- Added a functional daily Timeline view with machine filtering, density controls, clickable workflow segments, and an inspector panel.
- Expanded Dashboard, Reports, Apps, Profiles, and Rules with denser V2 Phase 2 workflow exploration surfaces.
- Preserved tracking behavior, schema 8, migrations, iCloud sync, Sparkle updates, install script, logs, and MIRA workflow logic.

### 1.1.1

- Polished the Continuum V2 shell with shared dark-mode UI components, clearer sidebar selection, and a denser Dashboard layout.
- Redesigned Settings into readable dark cards for Tracking, Contextual Tracking, MIRA / Workflow, iCloud Sync, Updates, Tracked Apps, Advanced, and Exports.
- Brought Reports, Help & FAQ, About, Apps, Profiles, and Rules visually in line with the V2 shell.
- Preserved existing tracking behavior, iCloud sync, Sparkle updates, schema, migrations, logs, install script, and MIRA workflow logic.

### 1.1.0

- Began Continuum V2 with a full macOS app shell and sidebar navigation.
- Added a Dashboard-first window showing Today Open Time, Today Active Time, Focus Ratio, Current Session, Sync Status, App Version, and Machine Name.
- Closing the main window now hides the Dashboard while menu bar tracking continues.
- Added menu bar shortcuts for Open Dashboard, Reports, Settings, Check for Updates, and Quit Continuum.
- Preserved the existing tracking engine, logs, iCloud sync, Sparkle updates, reports, Settings, and MIRA workflow logic.

### 1.0.0

- Renamed the installed app and user-facing identity to Continuum.
- Added safe migration from AppOpenTime local and iCloud folders.
- Preserved Open Time, Active Time, contextual tracking, reports, CSV exports, Settings, install script, iCloud sync, and existing user data.
- Added tracking profiles, categories, and privacy levels.
- Kept MIRA Scoring Workflow as a specialized built-in profile.
- Added persistent scoring-state logic for brief switches away from MIRA while the Score workflow remains open.
- Fixed combined scoring accounting to use unique timeline coverage instead of overlap-add totals.
- Added About and Help & FAQ windows.
- Added creator attribution, live Sparkle 2 update wiring, placeholders, release zip helper, and appcast setup documentation.
# continuum-updates
