# Changelog — Habufuti Lexicon \& Inflection Engine (`v4\\\_habufuti\\\_trans.html`)

v0.1.0–v0.3.0 were built on 2026-11-14; v0.4.0 on 2026-11-15. Each version is one
revision pass over the single-file app. Works with Chronicle of the Thumb of
Maltos app **4.2.0** (add-on guide).

### v0.4.2- grammar fix

This update was done on my own in response to a failure in the previous update, 

where I failed to realize the importance of "sg" in the JavaScript code for running 

the declension for singular words. I went back through and fixed every instance 

that I could, while preserving the previous fixes removal or this JS note in the 

references tab.

### v0.4.1 - linguistic fixes, default data removed, additional fixes

This update was done on my own, it removed the Default Data, the Note column

under Numerals, removed the "sg" suffix as being for Singular, changed colour to

color, removed the "Family \& number suffix rule" under linguistic rules, corrected

a typo under verb structure, and adds and updates vowel sounds.

## v0.4.0 — drive save, roots-centric mode, grammar \& reference tabs

*The "save to the drive actually works now" pass, plus making the tool lean
toward Habufuti's root-centric design, and surfacing the whole tabula in-app.*

### Fixed — disk / drive save

The save feature was silently doing nothing in the add-on. Root cause: the host
detector only tried `window.habufutiHost` and `require('fs')`, neither of which
exists in a sandboxed add-on (the guide §1/§9: no Node.js), and it never tried
`window.addonAPI` — the **only** persistence the guide gives an add-on (§4). On
top of that, `localStorage` is blocked in add-on windows because they load from a
`data:` URL (guide §4 rule 5, §11), so the fallback copy was also lost.

* Persistence now routes through **`addonAPI.saveArticles` / `loadArticles`** —
the Article-Builder channel, which writes atomically with a rolling backup.
The lexicon is the add-on's own data, so it lives under a namespaced key
(`habufutiLexicon`) inside the articles file, never via `saveTimelineData`
(which would overwrite the user's timeline).
* Saves use **read-modify-write**, passing every key the add-on does not own
through untouched (guide §4, safe-writing rule 3).
* The `require('fs')` / Electron path was removed entirely.
* `saveToDisk`, `loadFromDisk`, `initLexicon`, `saveNow` and `reloadFromDisk`
are now `async`; `persist` is fire-and-forget with coalescing, so a burst of
edits produces one write and never blocks the UI. Boot is an `async` IIFE
wrapped in `try/catch`.
* Verified end-to-end with a round-tripping mock: add a root → it is written to
the articles store → empty memory → **Reload from disk restores it**.

### Added — roots-only dictionary mode

Habufuti is root-centric: one root can be a verb, a noun, an adjective and part
of a compound. The Dictionary tab now has an **All entries / Roots only** toggle.

* **Roots only** collapses every form of one root into a single row (no
Part-of-Speech, Declension or Gender columns), showing the root, its gloss(es)
merged, and **form chips** (`noun ×2`, `verb`, `adjective`…).
* **Show forms** expands a root inline to its underlying entries, each with its
own Edit / Delete. **Add form** jumps to the root-centric adder pre-filled.
* Compounds are hidden in this view (they have their own surfaces).

### Added — root-centric add with derivation suggestions

A new "Add a root (root-centric)" block on Manage Vocab: enter just a **root**
and its **gloss**, and the engine **suggests** the forms that root could take —

* a bare lookup-only root, a verb, a noun, and an adjective — each with an
editable gloss (and, for the noun, a declension + gender picker).
* Forms the root already has are pre-**unchecked**; the rest are checked.
* **Add approved forms** adds only the checked, non-duplicate forms, so a single
root begets a coherent verb / noun / adjective family in one move.

### Added — Grammar tab (from the tabula)

Read-only tables transcribed from `Habufuti\\\_Habelugi\\\_Ect.`: noun declension
endings (5 declensions × 6 cases + Ø vocative), gender \& plurality suffixes,
verb suffixes (voice / tense / mood / person / number), the full **pronoun
paradigm** (I / you-common / you-formal / he / she / they / it × Agi–Pert–Acp–
Pat–Ute), the six cases, and the **preceding-character → declension** table.

### Added — Reference tab (from the tabula)

Vowel sounds (IPA + diacriticals), diacritical marking groups (breve, macron,
circumflex, diaeresis, dot, tilde, diphthongs), the **rune alphabet** (Ruins),
numerals 0–10⁹, colours \& birds, little words / conjunctions (Sheet 14), and
**11 linguistic-rule cards** — noun \& verb structure formulas, declension
classes, gender, plurality, the vocative Ø rule, the cases, reflexive pronoun
endings, the family/number suffix rule, compaction/compounding, and the ü note.

### Other prudent improvements

* **Root-centric analyze fallback**: typing a bare root (e.g. `hab`) now shows
every form that root takes, instead of "No analysis found".
* Fixed two self-referential CSS variables (`--bg-input`, `--danger-bg`
referenced themselves) and standardised the storage-status colours on the
guide's `--danger` / `--ink-dim` variables.
* In a plain browser (opened directly, not as an add-on), `localStorage` is
treated as the persistence layer, so **Save now** and **Reload** work there too.

## v0.3.0 — add-on guide compliance \& polish

*Bringing the page up to the standard set in "Building Add-ons for the Chronicle
of the Thumb of Maltos" (§3 firewall, §3 textContent rule, §6 theming, §6 big-data).*

* **Content-Security-Policy** added (the guide's "page firewall"):
`default-src 'none'; script-src 'nonce-H4bufut1'; style-src 'unsafe-inline'; img-src data:; connect-src 'none'; base-uri 'none'; form-action 'none'`, with the matching `nonce` on the `<script>`.
* **Removed every inline handler** (\~25 `onclick`/`onchange`/`oninput` in the markup plus 7 inside JS-generated HTML) so the nonce-only CSP actually holds. They are replaced by a single delegated click listener that dispatches `data-action` / `data-sort` / `data-edit` / `data-del` / `data-idx` / `data-uid`, plus a `wireUp()` that attaches `change` / `input` / `keydown` listeners by id.
* **Escaping extended to every `innerHTML` output** — Analyze, Search, Pronoun, Compound preview, noun/verb synthesis, and Sentence Gloss now escape all data-derived values (roots, glosses, segment colours, parts, notes, tags, tokens). Previously only the Dictionary table escaped. A gloss of `<img src=x onerror=alert(1)>` now renders as literal text with no `<img>` element and runs no script.
* **Standard Chronicle CSS variables** adopted (`--bg-deep --bg-panel --bg-panel-2 --ink --ink-dim --ink-faint --rule --rule-bright --gold --gold-bright --danger --ok --blue --teal --on-accent --shadow` + `--font-body/display/mono`); every hard-coded hex was removed from rules. Old names kept as aliases that reference the standard vars, so theming still propagates.
* **Dictionary pagination** (100 rows per page) with Prev/Next and "Page X of Y · showing A–B of N" — no longer builds one DOM row per entry, so a multi-thousand-entry dictionary stays responsive. Sorting and filtering reset to page 1.
* **`\\\[hidden]` honoured** everywhere; the verb mood/person toggle now uses the `hidden` attribute instead of `style.display`.
* **Keyboard**: Enter submits in the Analyze, Search, and Sentence Gloss inputs.
* **Never a blank window**: boot is wrapped in `try/catch` that surfaces a visible `#bootError` message if initialisation fails.
* **Responsive** `@media (max-width:640px)` block for narrow windows.
* **Bug fix**: the Pronouns tab showed `undefined` for the case name because pronoun cases (`Agi/Pert/Acp/Pat/Ute`) were looked up in the noun-case map (`I/II/III/IV/V`). Added `PRONOUN\\\_CASE\\\_NAMES` and used it in both the dropdown and the result card.

## v0.2.0 — tagging, disk persistence \& CSV

*The "manage and persist" pass.*

* **Tag system**: per-entry tags, tag-chip filter bar with OR semantics (`renderTagChips`, `toggleTagFilter`), free-text filter across root/gloss/POS/declension/gender/tags/notes (`onDictSearch`), and a live "showing X of Y" count.
* **HTML escaping introduced** (`escapeHtml`) for the dictionary cells — the first defence against hostile entry text.
* **Disk auto-save**: `saveToDisk` with atomic temp-file + rename, an `autosaveToggle`, plus Save-now and Reload-from-disk controls. The working copy still mirrors to `localStorage` on every change.
* **CSV import**: paste-CSV import and `.csv` file upload (`importCSVFromText` / `importCSVFile`), with a downloadable CSV template. Skips duplicates and reports counts.
* **Demo badges**: the two placeholder roots are flagged in the dictionary so they're easy to find and delete.
* **JSON export** of the full lexicon.

## v0.1.0 — initial build

*The first working single-file app. One `index.html`, inline CSS and JS, no build step.*

* **Seven tabs**: Habufuti → English (analyze), English → Habufuti (search), Compounds, Pronouns, Dictionary, Manage Vocab, Sentence Gloss.
* **Grammar tables** taken straight from the Nouns / Pronouns / Verbs / Cases sheets: noun case endings for 5 declensions × 6 cases, verb suffixes for voice / tense / mood / person / number, and the closed pronoun paradigm.
* **Analysis engine** (`analyzeForm`): segments an inflected form back into stem + case + gender + number (nouns), stem + voice + tense + mood + person + number (verbs), pronouns, and registered or auto-detected compounds.
* **Synthesis** (`synthesizeNoun` / `synthesizeVerb`): builds an inflected form from a root plus chosen features.
* **Compound builder** (`buildCompound`) with the boundary compaction rule, applied automatically when two roots are combined.
* **Manage tab**: add / edit / delete root and compound entries.
* **Sentence gloss**: splits a sentence into tokens and lays out a three-row table — Habufuti, English gloss, morphological tags.

