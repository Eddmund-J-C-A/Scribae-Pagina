# Changelog — Chronicle of the Thumb of Maltos

## v4.2.0
- **Storage for add-ons that keep their own writing.** A new `articles.json` lives next to
  `timeline-data.json` in your Chronicle folder, with its own load/save bridge for add-ons
  (`addonAPI.loadArticles()` / `.saveArticles()`). Writes are atomic (a crash mid-save can't leave
  a half-written file), a rolling backup `articles.json.bak` is refreshed at most every 10
  minutes, and an unreadable file is never treated as "empty": the backup is restored (the damaged
  file is kept aside as `articles.unreadable-<time>.json`), or — if there's no usable backup —
  the add-on is told it can't load and the file is left exactly as it was.
- **Add-on windows no longer navigate away on a link click.** A web link inside an add-on opens in
  your normal browser instead of replacing the add-on (and whatever was on screen). Other
  navigation is ignored.
- **Add-ons can ask for their own window size** in `manifest.json`:
  `"window": {"width": 1500, "height": 950}` (clamped to sensible limits).
- **Article Builder 0.1.0** — new add-on; see its own changelog.

## v4.1.0
- **Add-on icons.** An add-on's `manifest.json` can now name an image file for its icon
  (e.g. `"icon": "icon.png"`); the launcher shows it, and the add-on's own window uses it. An
  emoji still works too.
- **Correction — add-ons are no longer built into the app.** 4.0.0 shipped the Family Tree inside
  the installer and copied it into your Documents folder on first run, which contradicted the
  point of keeping add-ons separate (the installer alone *did* contain an add-on). That's gone:
  the installer now contains no add-ons, and nothing is installed automatically. An add-on exists
  only if its folder is in `Documents\Chronicle of the Thumb of Maltos\addons\`.
- An add-on is now identified by its **folder name** rather than the `id` inside its manifest,
  so a folder and its manifest can't disagree and break launching.
- `tools/package-addon.js` now carries the add-on's icon along with the manifest and changelog.
- **Relationship Map 1.2.0** (formerly Family Tree) — see its own changelog. Source is in
  `addons-source/relationship-map/`; the old 1.0.0 source is kept in `addons-archive/`.

## v4.0.0
- **Add-ons.** A new 🧩 Add-ons button opens a launcher of separate mini-apps that install and
  update completely independently of this app — each lives in its own folder under
  `Documents\Chronicle of the Thumb of Maltos\addons\<id>\` with its own `manifest.json`,
  `CHANGELOG.md` (each add-on keeps its own update history), and encrypted `content.enc`.
  Launching one opens it in its own window with a bridge to the same `timeline-data.json` the
  main app uses, so add-ons read and write your real data with no separate sync step.
  Giving someone the installed app without the addons folder gives them no add-ons at all.
- Add-on content is encrypted at rest and decrypted only in memory when launched — never
  written back to disk as plain HTML. This is a real deterrent against casual copying, not
  unbreakable DRM (the key ships inside the app itself); see the note in `main.js`.
- **Family Tree** add-on (v1.0.0), bundled and installed automatically on first run: pick
  anyone as the root and see their parents, spouse, siblings, and children from the timeline's
  relationship data; click anyone to re-center; add a relationship directly from it. Built as
  a template — source in `addons-source/family-tree/`.
- `tools/package-addon.js` turns a plain-HTML add-on you've written into its encrypted,
  distributable form.
- **Relationship types are now buildable** (new **Relationship Types** tab in the Builder) and
  can be paired as mutual: set "Michael — Child of — Jacob" once and "Jacob — Parent of —
  Michael" is generated automatically on save (marked *(auto)* in the detail panel); same for
  Teacher/Pupil, Ancestor/Descendant, Ruler/Ruled by, and symmetric ones like Sibling of.
- Restored **Ctrl+-**, **Ctrl+0**, and **Ctrl+=** page zoom — removing the menu bar in 3.6.0
  had silently taken Electron's built-in versions with it.
- **Scale and Position are now two matching controls**, same size, each with a percentage you
  can click and type into: **Scale** zooms the timeline (the stepped 9-level slider, plus an
  exact percentage across the same range); **Position** jumps anywhere in the whole timeline
  (0%–100%) and follows along as you scroll normally.
- **Right-click quick-edit.** Right-click an event or an entity anywhere in the timeline — a
  lane marker or name, the sidebar, or the All History dock — for a menu to **Edit** it,
  **Delete** it, or (for any entity) **Add Event to [name]**, which opens a new event with that
  entity already tagged. Each action opens the Builder pre-filled; nothing saves until you
  click 💾 Save, same as every other change.
- Right-clicking a misspelled word now offers corrections and **Add to Dictionary** (for
  invented words like Konderknome), plus the usual cut/copy/paste/undo/redo.
- Removed the "Lifespans & Groups" divider label from the All History dock.

## v3.6.0
- Removed the default File/Edit/View/Help menu bar entirely.
- Removed the redundant "All History" side label inside the dock (the header already says it).
- **Ctrl+S** now saves while the Builder is open (same as clicking 💾 Save); does nothing on
  the plain timeline view.
- **Ctrl+F** jumps focus straight to the search box (when the Builder isn't open).
- Search no longer removes anything from the timeline itself. It now populates a **Search
  Results** sidebar section (matching entities and events, each clickable) while the actual
  timeline and All History dock stay exactly as they were.
- Fixed event/lifespan labels overlapping in the All History dock when packed tightly — row
  placement now reserves space for the label's estimated width, not just the bar's true time
  span, so two labels can no longer land on top of each other.
- Fixed the topmost row's label getting clipped up into the dock's header bar (previously
  worked around with a manual filler event) — a fixed top padding now reserves room for it.
- Groups now appear in the All History dock alongside people (rebranded "Lifespans & Groups"),
  respecting the same per-entity All-History-visibility checkbox.
- Age/Era names on the ruler are now always fully visible — they stick to the left edge of
  whatever part of the band is scrolled into view, instead of being centered and potentially
  scrolled out of sight (and no longer silently shrink to an abbreviation).
- Added seven more relationship types: Friend of, Descendant of, Ancestor of, Lives in,
  Bearer of, Teacher of, Pupil of (alongside the original five).
- Added a **percentage position scrubber** next to the zoom slider — drag to jump anywhere
  from 0% to 100% of the whole timeline, as an alternative to the native scrollbar; it also
  follows along and updates itself during normal scrolling.

## v3.2.0
- Detail panel now sits above the All History dock (z-index fix) — click anything in the
  dock and read the full panel without needing to collapse it first.
- All History dock no longer stacks one row per item — events and lifespans that don't
  overlap in time now share a row (greedy packing), so the dock is far shorter (on the real
  data: 60 events dropped from 60 rows to 16, 28 lifespans from 28 rows to 16).
- Event bars in the dock now stretch their actual time span instead of just fitting their
  label — a dot for a single day, a full bar for anything with real duration, with the
  existing "fuzzy" striped look for month/year-precision dates.
- Bar labels now stick to the left edge of whatever part of the bar is currently scrolled
  into view, and fall back to floating just above the bar when it's too narrow to hold the
  label.
- Person lifespans are now dot–line–dot everywhere (previously only birth had a dot), and
  the whole line is clickable — in both the main lanes and the dock — same as clicking the
  name.

## v3.0.0
- **All History dock** added: a floating panel pinned to the bottom of the window, showing
  every event and every person's lifespan automatically, with nothing to tag. Collapsible,
  resizable, its horizontal scroll stays in sync with the main timeline.
- Ages & Eras moved out of the app's code and into the data file, with a new **Ages & Eras**
  tab in the Builder to add/edit them.
- Entities can now carry a **bio**, **birth/death circumstance notes** (a dropdown under each
  date in the Builder, for the story behind it without a separate event), and a list of
  **relationships** (child of / parent of / sibling of / ruler of / married to / other),
  shown as clickable chips on their detail panel.
- Sidebar entities got a second checkbox — independent of general visibility — controlling
  only whether that person's lifespan appears on the All History dock.
- Search now also checks bios and birth/death notes, not just names.
- Standalone/browser use (outside the app) gained a **Load Data File** button, since a plain
  browser page can't read your files automatically the way the app can.
- Cleaned up: the manually-tagged "All History" entity and its per-event tags (a workaround
  from before this existed for real) were removed from the data — automatic now.

## v2.0.0
- Removed the per-row checkboxes on Ages/Eras and Entities in favor of click-to-jump /
  click-to-open-detail directly on the row.
- The "Fit" button became a full-screen toggle (relabeling itself "Shrink" while active).
- Ages & Eras / Entities / Entity Types sections became collapsible (click the header), and
  the whole sidebar can now collapse into a thin rail and back out.
- Added the **Entity & Event Builder**: a full-screen form to add/edit/delete entities and
  events, with a color picker, an entity search box, drag-to-reorder entities (so families
  can sit together), and import/export.
- Added **nested events**: an optional parent event and explicit sibling order, with
  Prev/Next/head navigation in the detail panel and a list of nested events under a head
  event.
- Native `alert()`/`confirm()` replaced with in-app toasts and a custom confirm dialog (the
  native ones could leave text inputs unresponsive in Electron's sandboxed renderer).
- *(Same cycle, unversioned at the time):* fixed the full-screen button being silently
  blocked by an over-broad permission lockdown; moved the actual timeline data out to an
  external file in Documents so edits never require a rebuild or reinstall again; added
  `rebuild-app.bat` to archive the previous installer before building a new one.

## v1.0.0
- Initial Electron app: window, icon, auto-update wiring (dormant until a real publish
  target is configured), and a pre-update backup of the running app version.
