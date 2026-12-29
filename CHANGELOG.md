# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Fixed
- Awards from KART's own loot council go to WowUtils with the full character name and an id in RCLootCouncil's form.

### Added
- **Export to WowUtils** on the history screen sends the archive through the website import preview and confirm. A receipt is stored only when WowUtils calls that award a duplicate or accepts it. A confirm that does not answer clearly is not sent again while WowUtils still calls it new.
- Failed exports are shown as errors, and a second click is ignored while an export is running.
- **Reasons** on the history screen chooses which loot reasons Export to WowUtils sends. A reason that is off stays in the list and is left out of the upload. The choice is kept until it is changed.

### Changed
- The loot-council sync no longer runs. The timer and **Read history** only read loot history from SavedVariables.
- Loot history JSON uses the addon's award id. The old time-plus-position id is gone.

### Removed
- **Copy for WoWUtils** as the way to get history into WowUtils. **Save a copy** still writes a local JSON file.

## [1.5.0] - 2026-08-08

### Added
- **Loot history archive.** The Companion reads the addon's `KART_LootHistory` out of the WoW
  SavedVariables file and keeps its own copy in `%AppData%\KARTCompanion\loot-history.json`, so
  history survives the addon's 500-entry cap and its raid-wide wipe. Read on each sync tick, plus a
  **"Read loot history now"** entry in the tray menu. Reading only — nothing is written back into
  the game's files, and no contact is made with the game process: staleness is decided purely by
  the SavedVariables file's last-write time.
- Awards that vanish from a snapshot are classified as cap-evicted, wiped, or **withdrawn** (a
  revoke or a re-decision). Nothing is deleted from the archive; a withdrawal is recorded so a
  later export can leave it out instead of crediting somebody with an item that was taken back.
- All Battle.net account folders are archived, not just the configured one, and the balloon says
  when there is more than one.
- `ArchiveStore.Save` keeps one generation of the previous archive as `loot-history.json.bak`. An
  archive that cannot be read — or that this build does not understand — is moved aside and
  reported, never replaced.
- **History screen** showing every award the archive holds, with filters for player, timeframe and
  status, and search over item names and award reasons.
- **Copy for WoWUtils** puts selected awards on the clipboard in RCLootCouncil format and records
  that they were exported. What is selected is what goes: with nothing selected both export buttons
  are disabled, and `Ctrl+A` selects everything the filters currently show. A withdrawn award is
  never exported, decided against the archive as it is at the moment the button is pressed.
- **Save a copy** of an export to a file without recording the export.
- **Correcting an award.** The history window can correct an award's **player** and **reason**, and
  mark an award as **never exported** — for a row a defect logged wrongly. The addon's own values are
  kept alongside the correction, so "Use the addon's values" always gets back exactly what the game
  wrote, including a field it never wrote at all. Corrected values are shown in the accent colour, so
  a correction never gets mistaken for a record from the game.
- Corrections live in the Companion's archive only. **Nothing is written back into the game's files** —
  the addon keeps its own record, and a correction there is still made in the game, by revoking and
  re-deciding.

### Changed
- **The window can be resized.** Drag any edge or corner of the borderless card. Both screens follow:
  the history list grows in both directions, its footer stays at the bottom, and Settings' right-hand
  and status cards follow the right edge. The size survives switching screens, and the window will
  not go below the size the history list's six columns actually need (954x492).
- **The history list's columns adapt.** The five fixed columns are scaled for the display — at 125%
  scaling `exported (companion)` grows from 125px to 158px, and the column widths used to stay put
  and clip it — and the **Item** column takes whatever width is left over, so a wider window gives
  the one column with no natural maximum more room. Too narrow for all six and Item stops at a
  readable minimum and the list scrolls sideways instead of a column collapsing.
- **The shell window no longer resizes when you switch screens.** Settings and the history screen
  used to each dictate their own window width (488px vs 1042px), so switching screens changed the
  window's size — and since its position is only set once at startup, it grew rightward from
  wherever it had been centred for the narrower screen, running the history screen off the right
  edge of a 1366px-wide display. The shell now owns one fixed size (1042x700) that both screens
  fill.
- **Settings redesigned** to fill that wider frame: a Connection card (group key, WoW folder) and a
  Sync card (interval, the two toggles) side by side, a full-width Status card below them, then the
  buttons. The status line is now a single line with an ellipsis and a tooltip for a long
  SavedVariables path, plus a "Last sync" line. Same settings, same behaviour — no functional
  change. The two remaining German strings ("Automatisch synchronisieren", "Mit Windows starten")
  are now "Sync automatically" and "Start with Windows".
- **History list's Difficulty column is now Raid.** It shows the raid name and its difficulty
  (`March on Quel'Danas — Mythic`) once the addon starts logging `instance`/`instanceID` on new
  awards; existing awards, which never carry those fields, keep showing just the difficulty. The
  difficulty name itself now comes from the same table the export uses, so the list can no longer
  show a localized string (e.g. "Mythisch") or a raw difficultyID number that disagrees with what
  gets exported. An award decided with `/kart add` from outside the instance has no raid for the
  addon to read, and the column now says so (`manual add — Mythic`) instead of leaving a blank that
  cannot be told apart from a raid name that genuinely failed to carry through. Nothing about the
  export changes — this is a label in the window only.

### Fixed
- **The window's smallest size now always fits the screen it is on.** Dragging the card onto a
  smaller display left it with a minimum size the new display could not hold, so it could not be
  resized to fit and there was nothing on screen to say why.
- The Settings dialog rebuilt the config from a fixed list of fields on OK, dropping any field it
  did not name.

## [1.4.0] - 2026-07-18

### Added
- **"Mit Windows starten" toggle in Settings.** Registers the app in the per-user registry Run
  key (no admin needed); the toggle reads its state straight from the registry, so it stays in
  sync even if the entry is removed via Task Manager.

## [1.3.0] - 2026-07-17

### Changed
- Settings dialog redesign by OpenDesign: borderless rounded floating card, dark icon rail with
  sync-health status dot, icon-prefixed input fields, and a custom toggle switch.
- Sync interval input replaced with a digit-only text field (no native spinner buttons) to match
  the new field styling.

### Added
- "Automatically sync" toggle in Settings — when off, only the manual Force Sync button syncs;
  the background timer stays paused.

### Fixed
- The WoW install folder field in Settings was cleared every time the dialog was reopened or the
  app restarted, even after successfully picking a folder. The folder path was never persisted to
  `config.json` (only the resolved SavedVariables file path was) — it's now saved and restored
  correctly.

## [1.2.0] - previous release

See git history prior to this file for earlier changes.
