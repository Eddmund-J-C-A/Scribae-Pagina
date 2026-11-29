# Changelog — Relationship Map add-on

(Formerly "Family Tree". No 1.1.0 was ever released; the numbering goes 1.0.0 → 1.2.0.)

## v1.3.0
- **Siblings are drawn as a bar.** A group of three or more siblings who are all siblings of each other is shown as one bar under
  their cards with a short drop to each, instead of a line between every pair (four siblings used to need six lines). A half-sibling
  linked to only some of them keeps an ordinary line, and a pair of siblings stays a single line. The legend notes this.
- The page now has a Content-Security-Policy (no network access; only its own code may run).
- Waiting on the next app update: jumping from a person to their article or entity in the main app.

## v1.2.0
- **Renamed** from Family Tree to **Relationship Map**, with a new icon. It now has its own id
  (`relationship-map`), so it installs as a separate add-on from the old Family Tree 1.0.0 —
  the old one can stay installed, or be archived, independently.
- **Shows every relationship in your timeline data at once**, not one person's immediate family.
  Anyone (people, places, groups, items) with a relationship appears as a card on a map; the
  relationships between them are drawn as lines.
- **Different line styles per kind of relationship** — e.g. a thick solid line for marriage, a
  thin arrowed line from child to parent, a dotted line for siblings, dashes for friends, and so
  on. A legend in the left panel shows every style with a count of how many there are.
- **Filters:** tick/untick any kind of relationship to show or hide it (All / None buttons),
  hide whole entity types (people / places / groups / items), and turn on labels directly on the
  lines. Relationship kinds you create in the main app's Builder appear here automatically, with
  an automatically chosen line style.
- **Focus:** pick one entity and how many steps out to show, to see just their corner of the map
  (the old "pick a root person" view, generalized). "Everyone" shows the whole map.
- Drag cards to rearrange them, drag the background to pan, scroll to zoom, click a card to
  highlight its relationships (and see them listed). Fit and Re-arrange buttons reset the view.
- Related pairs (Child of / Parent of, Teacher of / Pupil of, …) are drawn as one line, not
  two, since each is just the same relationship seen from either side.
- **Fixed:** adding a relationship used to save using the data loaded when the add-on opened,
  which could overwrite changes made in the main app in the meantime. It now re-reads the
  current data right before saving and changes only the relationship being added.
- **Added:** a Reload data button, to pick up changes made in the main app's Builder without
  closing and reopening the add-on.
- Works even if your data file doesn't have relationship types in it yet (it falls back to the
  built-in defaults, and writes them to the file the first time you add a relationship here).

## v1.0.0 (as Family Tree)
- Initial template. Pick anyone with a "person" entry in the timeline data as the root; shows
  their parents, spouse, siblings, and children, read from the same relationship data the main
  app's Builder manages (child_of/parent_of/sibling_of/spouse_of).
- Click anyone shown to re-center the tree on them.
- Add a relationship directly from here (pick two people + a type) — writes back to the same
  timeline-data.json the main app uses, and generates the reciprocal side automatically, the
  same as the main app's Builder does.
