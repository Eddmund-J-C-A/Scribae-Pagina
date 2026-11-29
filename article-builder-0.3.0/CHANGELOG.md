# Changelog — Article Builder add-on

## v0.3.0 — links that jump to a section
Works with app **4.2.0** (no app update needed). Your existing articles and links keep working exactly as they are.

**New: link to a section of another article.** Type `[[Lesser Elves#Majposishfalsi]]` and you get a link that opens *Lesser Elves* and scrolls
straight to its *Majposishfalsi* heading, which flashes briefly so you can see where you landed. (So a mention of the Majposishfalsi in the
Legend of the Willow can land the reader on that section under the Lesser Elves.)
- **Making one:** after `[[Lesser Elves#` the list shows that article's headings; keep typing to narrow it, Enter to pick. The **Ctrl+K**
  picker does the same: type `Lesser Elves#`. A link to the same article's own sections works too.
- **Following one:** a click in Read mode, Ctrl+click in Write mode, like any other link.
- **Hovering one** shows that section (its heading and what sits under it, up to the next heading of the same or a higher level), not the
  start of the article. Secrets stay out of it.
- **Renaming a heading does not break links.** Every heading now carries a hidden, permanent id, and a link remembers both the id and the
  heading's words. Headings are given their ids as you work, and an article's headings are stamped the first time something links to it.
  If you split a heading in two, the first half keeps the id and the second gets a new one.
- **A link to a heading that no longer exists** shows with a dotted underline. Clicking it still opens the article and tells you the section is gone.
- **Renaming an article** re-points its section links and updates their automatic wording ("Old › Section" becomes "New › Section");
  wording you wrote yourself is left alone.
- `[[Article#Section]]` also works in a summary or an infobox field.

## v0.2.1 — hover previews fixed, a find bar, and smarter layout buttons
Works with app **4.2.0** (no app update needed). Nothing in your articles changes.

**Fixed: hover previews now keep their paragraphs.** When a linked article has no one-sentence summary, the hover card shows the start of
the article itself. Headings used to run into the next paragraph (a heading and its first word became one word); now every heading and
paragraph is its own line, headings stand out, and the preview stops cleanly at a word with an ellipsis.

**Fixed: secrets no longer appear in hover previews.** A `🔒 Secret` block is left out of the preview completely, exactly as it is in
Reader view. (An article made up only of secrets shows "No text yet.") Your own search, and the word counts in version history, still
see secrets, because you are the author; only what a reader could see is shown in a preview.

**Also fixed by the same change:** word counts in version history were a little low (a heading plus its first word counted as one), and a
search phrase could wrongly match across the end of one paragraph and the start of the next. A summary that contains `[[links]]` now
shows the link text in the hover card instead of the raw brackets.

**New: find in this article.** Press **Ctrl+F** (Write or Read mode) for a find bar with a match counter, **Enter / Shift+Enter** (or F3) to
step through matches, **Aa** to match case, and **Esc** to close. Matches are highlighted without touching your text, it re-scans as you
type, it is never fooled by bold or links in the middle of a phrase, and it never matches across two paragraphs. In Reader view, secret
text can't be found. When you close it in Write mode, your cursor is left on the match so you can carry on writing there.

**Layout buttons now show only when they mean something.**
- The **☰ list button works inside Focus mode**: it brings the list back without leaving Focus.
- **Details** disappears while you are in Focus (it has nothing to show there) and returns when you leave.
- **Tools** can bring the toolbar back inside Focus in Write mode, and disappears in Read mode, where there is nothing to format.
- Leaving Focus puts everything back exactly as it was before, including a list you had collapsed.

Still to come: a Links manager (every link in one place; rename or re-point them; links grouped by kind, plus articles that
connect to nothing).

## v0.2.0 — WYSIWYG editing, footnotes, and a lot of polish
Works with app **4.2.0** (no app update needed). Your 0.1.0 articles are converted automatically when opened; the original
Markdown is kept inside the file (`legacyMarkdown`) so nothing can be lost in the conversion.

**The editor is now WYSIWYG.** You write directly on a page that looks like the finished article — headings, bold, lists, quotes
and links are shown as they will appear. The toolbar has a paragraph-style menu, bold/italic/strike, lists, dividers, links, footnotes,
secrets, clear formatting, undo and redo. `[[Name]]` still works: type it (a suggestion list appears) or press Ctrl+K, and it becomes
a link chip. Spellcheck and your custom dictionary work as everywhere else in the app.

**Footnotes.** Click *Footnote ¹* (or Ctrl+Alt+F) where the note belongs, then type it in the Notes area under the page. They are
numbered automatically in reading order, appear as small numbers in the text, and show under the article when reading. Hover a mark to
preview its note. Delete a mark and its note isn't lost — it waits under *Unattached notes* with a "Put back at cursor" button.

**Links to events.** `[[an event's name]]` now finds events in your timeline (it used to show red). Event links have their own colour,
appear in the suggestions, and clicking one creates an Event article pre-filled with the date (in your calendar's month names),
participants as links, and the description. "New article → start from something in your timeline" lists events too, and an article
can be tied to a timeline event.

**Renaming no longer breaks links.** When you rename an article (leave the title box or press Enter), every link to it — in article
text, footnotes, summaries and infobox values, including articles in the trash — follows the new name. Custom link text ("the town")
is kept. If two articles share the old name, links are left alone because they were ambiguous.

**A true category tree.** Type `Heroes / East Plains` and it becomes a folder inside a folder in the list (Group by → Category).
Folders collapse; search opens them all; the category box suggests existing paths.

**Your own templates.** *Templates* (bottom of the list) lets you change the infobox fields of any type, add new types of your own
(name, plural, icon, fields), reset a built-in, or hide/delete a type (its articles become plain Articles, nothing lost).

**Hover previews.** Hover any link for a card: an article shows its type, summary and top facts; a timeline person shows their bio
and lifespan; an event its date and description; a missing link says so.

**Export.** *Export…* saves one article or all of them as a web page (opens anywhere, prints well, links between articles work),
Markdown (footnotes included) or plain text. Secrets are left out unless you tick the box.

**Version history.** *History* lists earlier versions. One is kept automatically before each editing session (over 10 minutes after
the last), you can *Save a version now*, and restoring keeps what you had so it can be undone. Capped at 12 versions per article.

**A tidier writing view.** Collapse the article list (☰), the details (Details ▾), the formatting tools (Tools ▴), or press
**⤢ Focus** to hide everything but the page. The infobox starts collapsed and shows how many facts are filled in; when it's open
it scrolls inside its own box, so a long list never runs off-screen. Clicking the empty space around the page puts the cursor at the end.

**Safer.** Everything pasted or dragged in is cleaned first (scripts, styles, tracking junk), and the page now carries a
Content-Security-Policy: no network access, and only this page's own code can run. Colours and fonts are CSS variables so the
future Colors add-on can re-theme it.

**Fixed along the way:** taking a list off no longer merges lines into one paragraph; wrapping text in a secret and un-wrapping it
both keep your cursor; inserting a footnote or link in the middle of text could, through a browser quirk, drop the rest of the
paragraph — marks and links are now placed directly, so this can't happen.

### Known limitations / waiting on the next app update
- **Images** — waiting for the app update: storing pictures inside the articles file would make every autosave rewrite megabytes.
  They need proper file storage, which the app doesn't offer add-ons yet (the Map add-on needs the same thing).
- **Showing an entity's article from the main timeline**, and **jumping between add-ons** — need the app update.
- Placing a footnote or link isn't a Ctrl+Z step (press Backspace on it to remove it). Typing, formatting and lists undo normally.
- Tables aren't supported yet (pasted tables become paragraphs).
- Conlang words will connect to the Language add-on when that exists.

## v0.1.0 — first working version
A World Anvil–style article builder for your world. Needs app **4.2.0 or newer**.

- **Articles with templates.** Character, Location, Organization, Item, Species, Event, Magic &
  concept, Deity & religion, Language, or a plain Article. Each type brings its own **infobox**
  fields (shown in a panel beside the article); add, remove and rename fields freely. Changing
  an article's type adds the new type's fields and clears only the *blank* ones from the old type.
- **Writing editor with live preview** (Write / Split / Read). Formatting toolbar and shortcuts
  (Ctrl+B, Ctrl+I, Ctrl+K, Ctrl+S): bold, italic, strikethrough, three heading levels, bulleted
  and numbered lists (nested too), quotes, dividers, code, web links. Spellcheck and your custom
  dictionary work in the editor like everywhere else in the app.
- **`[[Wiki links]]`** to other articles, with a suggestions popup as you type `[[`.
  `[[Target|shown text]]` shows different text. Links also resolve to **entities from your
  timeline** (shown in blue); clicking one offers to create its article, pre-filled.
  A link to something that doesn't exist yet shows in red; clicking it offers to create it.
- **Backlinks** — every article lists the others that mention it ("Mentioned in").
- **Secrets.** Wrap text in `[secret]…[/secret]` (🔒 button). It's outlined in the editor preview
  and disappears entirely in **Reader view** (also from backlinks). This is a *view* for
  checking what a reader would see — it is not access control; the text is still in the file.
- **Start from your timeline.** "New article → start from something in your timeline" fills in the
  title, type, born/died years, relationships (as links) and bio from that entity. An article can
  also be linked to a timeline entity afterwards. This add-on only *reads* the timeline.
- **Organizing:** category, tags, status (Draft / In progress / Complete), search across titles,
  bodies and infobox values, filter by tag, group by type, category or status.
- **Safe by design.** Autosaves ~0.7 s after you stop typing (and on Ctrl+S and on closing).
  Stored in its own `articles.json`, separate from the timeline data, written atomically with a
  rolling backup. If the file is ever unreadable it restores the backup and keeps the damaged
  file aside — and refuses to save over an unreadable file rather than risk wiping it.
  **Delete moves to a Trash** (restore any time, or delete forever).

### Known limitations / not built yet
- **Renaming an article breaks links that used its old title** (links match by name). They turn
  red; typing the old name back, or editing the links, fixes them. Aliases/automatic link
  updating is the first thing planned.
- The editor is Markdown-style text with a live preview, not a click-to-format WYSIWYG page.
- Not yet: images, a true nested category tree, editing/adding your own article templates,
  hover previews of linked articles, export (Markdown / HTML / PDF), version history, and showing
  an entity's article from inside the main timeline view.
