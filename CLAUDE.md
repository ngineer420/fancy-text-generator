# fontloom.com — working notes for Claude

Static, zero-dependency site (vanilla HTML/CSS/JS, no build step) deployed on
GitHub Pages. `README.md` covers architecture and file layout; this file
records the product/UX decisions that aren't visible in the code and the
conventions every change must follow.

## Shipping conventions

- Work in a worktree under `.claude/worktrees/`, open a draft PR, and merge
  only when Max says to (usually "merge it"). Squash-merge.
- **Cache busting is mandatory**: GitHub Pages serves `max-age=600`. When any
  JS/CSS file changes, bump its `?v=` on **every** HTML page that references
  it (styles.css is referenced by all ~10 pages, including `articles/*.html`).
- **Ads: AdSense Auto ads only.** One script tag in each page's `<head>`
  (client `ca-pub-7560786263587509`). NEVER add `.ad-slot` divs or manual ad
  units.
- **Generated files are never hand-edited.** The 34 per-style landing pages
  (`/bold-text-generator/`, `/cursive-text-generator/`, … — one per entry in
  `FancyText.STYLE_PAGES`), `/styles/`, the marked link-mesh block in
  `index.html`, and `sitemap.xml` are written by
  `python3 tools/build_style_pages.py`. Change
  `tools/style_page_copy.py` or `STYLE_PAGES` and rebuild;
  `python3 tools/build_style_pages.py --check` fails while anything on disk
  differs, and must pass before a PR. Every generated file carries a
  do-not-edit banner as its second line.
- **The character pages have their own generator.** `/kaomoji/` and
  `/symbols/` plus their 14 mood/kind pages come from
  `python3 tools/build_character_pages.py`, data in `assets/js/characters.js`
  and copy in `tools/character_page_copy.py`. It shares the page shell by
  importing `build_style_pages`, and it deliberately does **not** write
  `sitemap.xml` — that file has one writer, `build_style_pages.py`, which
  imports `CHARACTER_URLS`. Run both, and both `--check`s. Run
  `build_character_pages.py` **first**: `sitemap()` reads each page's `<lastmod>`
  from the file's own mtime, so the character pages have to be on disk before the
  sitemap is written.
- **Nothing goes in `characters.js` that has not been rendered.** The site
  loads no webfont, so a character the device lacks a glyph for is a tofu box
  and a picker full of those is worse than a smaller picker.
  `node tools/check_glyphs.mjs` paints every code point in real headless
  Chrome and fails on anything matching the bitmap of an unassigned one. It
  certifies the machine it runs on, which is still the check worth having.
  It also covers every letter of the lookalike styles (`symbol-alphabets`).
- **Faux Runic leaves S plain on purpose.** The rune that looks like S is ᛋ,
  and a double S would spell the SS insignia. `core.test.js` holds this down.
- Tests are plain Node asserts, no frameworks: `node test/core.test.js`,
  `node test/favorites.test.js`, `node test/platform.test.js`,
  `node test/characters.test.js`. For UI changes, drive the real page in jsdom
  (install jsdom in a temp dir, load the HTML, eval the site scripts, dispatch
  DOMContentLoaded, click things) rather than trusting a visual read of the
  code.

## Product shape

Ten tools sharing one transform engine (`FancyText` in
`assets/js/fancytext-core.js`, requirable from Node):

- **Homepage `/`** — flat gallery of all 42 styles; type once, copy anywhere.
- **Combiner `/combine/`** — chain up to 6 styles; each step's output feeds
  the next. URL state: `?text=&chain=id1,id2`.
- **Mixer `/mix/`** — a different style per letter (paint, or pattern
  buttons). URL state: `?text=&styles=id1,-,id2` (`-` = plain, one entry per
  grapheme).
- **34 style landing pages** — one generated page per style that substitutes
  character for character (`/cursive-text-generator/`, `/bubble-text-generator/`,
  …). Same `styletool.js` runtime, locked to one style with `data-style` on
  `<main>`; the page itself bakes in the full A–Z character map as static HTML
  and the support note, so it is real content with JavaScript off (which is
  why the locked result panel omits the note — `staticSupport`).
- **Four platform pages** — `/instagram-fonts/`, `/discord-fonts/`,
  `/tiktok-fonts/`, `/twitter-fonts/`. Hand-written, and the only pages that
  make per-platform claims. The shortlist each publishes comes from
  `tools/platform_check.js` (Unicode blocks, emoji property, RTL characters,
  code-point cost against the field limit) and is asserted against the HTML by
  `test/platform.test.js`. Never write "we tested this on an iPhone" — nobody
  did, the test forbids it, and the pages say what was actually checked.
- **Sixteen character pickers** — `/kaomoji/` and `/symbols/` (tier-1 tools in
  their own right — see *Navigation*), plus a page per mood (happy, sad,
  angry, love, shrug, cute, table-flip, animals) and per kind (hearts, stars,
  arrows, check-and-cross, brackets-and-borders, music). The
  whole of every one of them is the **grid**: somebody who lands on /kaomoji/
  came for a face, so the filter box and then the faces are the page, and a
  card click **copies**. Styling is a link out — every card's
  `＋ Add fancy text` goes to `/?text=<char> <words>`. Arriving from a
  homepage character tile, those words are the visitor's and every card
  prints them beside its face; one input at the top edits them. There is no
  composer here and no styled sample either; see *One styler, and it is the
  homepage*.
  Currency, zodiac and dingbats were
  deliberately cut: currency duplicates `/currency-text-generator/`, the other
  two were thin. Every surviving symbol page carries 40+ entries, asserted.
  `characters.js` is a build-time data file: `build_character_pages.py` bakes
  the grids into the HTML, so those pages never fetch it. The one thing that
  does is `charinsert.js`, on demand.
- **The character inserter** — `assets/js/charinsert.js`, on `/` and
  `/combine/` only. Opt in with `data-char-insert` on the `.input-shell`; it
  builds the button, the tabbed panel and the grid itself, so JavaScript off
  leaves no dead control. `data-char-insert="inside"` (the Combiner) mounts
  the button at the right end of the input row instead of after the shell,
  face only on a phone; with no pill row to sit in, it used to hang flush off
  the bottom edge of the input. It fetches `characters.js` (~12kB gzipped) the first
  time the panel opens rather than on page load. On the homepage it is also
  the **change-the-face control**: the face lives in the ordinary text box,
  so changing it is picking another one from this panel, and no second
  editing surface has to exist anywhere. It integrates with its host page
  through exactly one line — it dispatches a bubbling `input` event after
  inserting at the cursor, and knows nothing else about what the page does
  with the text. **Not on `/mix/`**: the Mixer paints one style per grapheme
  and a kaomoji is a dozen of them, so a face would fill its paint strip with
  a dozen cells nobody wants to paint.
- **Five focused pages** — `/flip/`, `/glitch/`, `/strikethrough/`,
  `/small-caps/`, `/vaporwave/`. One query cluster each, all driven by the
  single `assets/js/styletool.js` runtime off a `data-tool` attribute on
  `<main>`; the shortlist of styles and the copy live in its `TOOLS` table.
  URL state: `?text=` only. Adding a tool means an entry in `TOOLS` and a page
  from the same shell — never a sixth near-identical script.

## Navigation — one toolbar, one data file

The nav is the portfolio toolbar (spec: ngineer420.github.io#13, reference
implementation: photoshrink#7). There is exactly one definition of it:

- `tools/nav_data.py` holds TOOLS/GROUPS/HUBS. `tools/sync_nav.py` is generic
  and copied verbatim from photoshrink — do not fork it. Two optional keys let
  a site tune it instead: `RAIL_MAX` (default 8) is how many tier-1 chips the
  rail shows, and `VARIANTS` may be one dict or a list of them, for a site
  with more than one tier-2 family. Both default to the old behaviour, so the
  file still copies verbatim — but a site that already took a copy needs a
  fresh one before it can use either key.
- Hand-written pages carry a `<!-- nav:start -->…<!-- nav:end -->` region that
  `python3 tools/sync_nav.py` rewrites; `--check` exits nonzero on drift.
  `build_style_pages.py` imports `sync_nav.render_nav` and writes the same
  region into the generated pages, so both `--check`s guard the same markup.
- The **ten tools** are tier 1 (rail + grouped sheet). `/` is one of them: the
  homepage is itself a tool surface — the live gallery where you type once and
  copy from any style — not a landing page about the tools. It is also the
  tier-1 owner of the style pages, which is what stops the rail rendering
  unselected on all 34 of them.
- The **34 style pages** are tier 2: out of the rail and the sheet body,
  reached by the sheet's one hub link to `/styles/` plus the `.style-switch`
  chip cluster under the h1 of every style page (its own category's siblings,
  not all 34).
- `nav_data.STYLE_SLUGS` is asserted against the real catalogue by
  `build_style_pages.py`, so the "All 34 styles" label cannot drift.
- `/kaomoji/` and `/symbols/` are **tier 1**, with `RAIL_MAX = 10`. The tier
  test is the question a page answers, and theirs is "give me a face to put
  beside my words" — not "restyle my words". Neither is the style runtime with
  a parameter changed; they are a character catalogue on their own script.
  They spent one release as `HUBS` entries at the foot of the sheet and were,
  in practice, undiscoverable.
- The **14 mood and kind pages** under them are tier 2 — *that* is where the
  parameter is, the set loaded into the same picker — so they get sibling
  chips under each h1 and a `VARIANTS` family each, which is what marks their
  owner's rail chip `aria-current="true"`. `nav_data.KAOMOJI_MOODS` and
  `SYMBOL_KINDS` are asserted against the catalogue by
  `build_character_pages.py`, the same guard `STYLE_SLUGS` has.
- `assets/js/toolbar.js` is the toolbar's enhancement script (fades, Escape,
  click-outside), a separate file because 404, privacy, terms and the articles
  carry the toolbar but load no other JS.
- The footer's **Related tools** block is a second managed region,
  `<!-- peers:start -->…<!-- peers:end -->`, rendered by `sync_nav.render_peers`
  from `nav_data.PEERS` and written into the generated pages by
  `build_style_pages.site_footer`. It is on all 67 pages that have a footer;
  `404.html` and `signin.html` have none. Four peer domains, and only four: a
  footer that lists the whole portfolio is a link farm. The erabb.it mark stays
  where it is — the block sits beside it, not instead of it.
- Nothing in the chrome is sticky — a sticky header can overlay an AdSense
  anchor unit. Header + 45px bar is 96px of chrome on every page.

## UX rules (hard-won — don't regress these)

### Keep the copyable result above the fold
Nothing may auto-expand and push the result panel off screen. The Combiner
loads fully **collapsed** (no step editing, no gallery open). Any inline
gallery caps its height (`min(46vh, 420px)`) and scrolls internally.

Two layouts follow from this. The **Mixer result panel sits directly under
the input**, above the pattern buttons, the paint strip and the palette: the
palette is 35 tiles long, and a result below it put Copy eleven rows down on
a phone. And the **homepage has one status line** between the control bar and
the gallery (`.gallery-status`): the preview hint while the box is empty, the
character count once it is not. As two lines in two large margins they pushed
the first tile row 563px down — and the count read "10 characters typed" over
an empty box, because it was counting the sample.

### Preview before pick — no blind dropdowns
Style choices are made from **tile galleries showing the live transformed
text**, never from `<select>`s or name-only lists. In the Combiner, the
gallery expands *inside* the step being edited: tiles preview the text
**through that step** (steps 1..N-1 + that candidate), the current style is
marked active (accent border, ✓), no-op styles are dimmed, and later steps
stay put and re-derive from each pick.

### Click targets must match what looks clickable
If a card toggles something, the **whole card** is the target (buttons and
any expanded content inside opt out via `closest()`), with a visible labeled
affordance (the "✎ Change" / "▾ Done" pill) and a hover accent — never just
an unlabeled header strip.

A **character card** copies on a click anywhere, so it says so: its foot is
the homepage tile banner — the Style link at the left, a copy icon
(`.char-copy`) at the right, a 2px `--dest-chars` rule along the top. The
name stays above the banner, because a 170px card cannot hold the name, the
link and the icon on one line. Before this the only label on a card that
copies was "Style text", which is the other action.

A **style landing page** has one result and one job, so `styletool.js` builds
it as the Combiner's `.result-panel` (`buildLockedPanel`): accent border,
style name, star, and a labeled **Copy** button. A lone gallery tile with a
15px icon looked like one of many on a page that has only one.

### Introduce features with examples, not defaults
No seeded "default favorites". Preset recipes live in core
(`COMBO_EXAMPLES` / `MIX_EXAMPLES` / `CHAR_EXAMPLES`) and render on the
homepage as ordinary gallery tiles **mixed in beside their ingredient styles**
(never a pinned strip above the gallery). Each is copyable, tagged
`combo`/`mix`/`face`, filterable via the homepage-only "Combos & Mixes" and
"Faces & Symbols" pills, and carries a pill in its banner with the visitor's
typed text already in it. Favorites are strictly user-created (starred styles
pin to the gallery front; combos/mixes are named on save and appear as chips
on the tool pages).

The same goes for the offer to sync them. The `#sync-line` that `sch3ma.js`
draws above the gallery is **hidden until one favorite exists**, and is then
a quiet line with a plain link ("1 favorite, saved in this browser. Keep
favorites on every device"). As an outlined button shown to everybody it was
the brightest control above the gallery, offering to keep something the
visitor did not have.

**A character tile is an example, not a control.** All six go to the same
place — the picker page, carrying the words and never the character, because
the character is the one thing that page changes. One release had the four
pairings act on the homepage instead, putting their arrangement in the box.
That made them controls, and it duplicated *Add a face*, which is the control
for changing the face and sits six inches to their right. They are examples
of what a face and a style look like together; pressing one says "show me the
faces, for this line".

**A box that already has a face is not sold faces.** Coming back from
`/kaomoji/` the homepage input holds `＼(^o^)／ hey`, and six tiles offering
to put a face on it are noise. One of them is worse than noise: `char-symbols`
wraps the words in brackets, and to wrap it strips the picture off the front —
so it would show the visitor their line with the face they had just chosen
quietly deleted. So `render()` hides every `chars` tile, and the "Faces &
Symbols" pill with them, whenever the first or last whitespace token is a
picture. A box holding *only* a face is holding its text, and keeps them.

**The stacking guard is still load-bearing.** *Add a face* puts a face in the
box, so these tiles regularly meet text that already has one.
`applyCharExample()` strips a leading or trailing *picture* — the same "less
than half letters" test `markable()` uses, exposed as `isPictureToken()` —
before setting its own character down. Without it the gallery showed
`(◕‿◕) (◕‿◕) hi (≧▽≦)` and looked unable to read its own input. The one token
never stripped is the only one: a box holding just a face is holding its text.

**Every tile in the gallery answers to typing** — there is no exception, and
one was tried. Two tiles briefly showed a fixed row of characters to advertise
the pickers; they were the only ones in a fifty-tile grid that held still while
you typed, and that reads as broken rather than as a sampler. The pickers get
an ordinary example tile each instead (`char-kaomoji`, `char-symbols`): no
`styleId`, two different characters, one at each end. They carry no style
because there is nothing useful to apply — 186 of the 198 kaomoji contain no
letter at all, so every font style is a literal no-op on the face, and of the
twelve that do, most would get a single eye bolded (`＼(^𝐨^)／`), which reads as
a rendering fault. What varies on those tiles is the characters.

A `CHAR_EXAMPLES` entry sets one catalogue character around text run through
one style. Its `styleId` must be a substitution alphabet — combining marks
paint a bar across a face, for the reason under *Combining marks and fullwidth
do not mix* — and its `char` must be in `characters.js`, so the glyph has
actually been through `check_glyphs.mjs`. Both are asserted by
`test/characters.test.js`.

### The tile banner: one height, and colour that means one thing
Every gallery tile ends in a full-bleed banner. Three rules:
- **Colour means "this card goes somewhere", and says where — quietly.** Only
  a tile with an Edit carries any, keyed by `data-dest` to one of three
  `--dest-*` tokens (Combiner, Mixer, the character pickers), which are the
  three stops of the brand gradient. It is a **2px rule along the top of the
  banner and the pill's text, and nothing else**: no tinted banner, no filled
  pill. Two rounds of this were too loud — first every category tinted, then
  the destination tinted plus a filled pill — and the lesson each time was
  that the signal needs less, not a different hue. Categories are **not**
  colour-coded. The pill names its destination as well as wearing it, so a
  combo is distinguishable from a mix in monochrome.
- **Every banner is the same height** — `min-height: 44px`, two lines of
  label, used or not, and `.tile-name` is line-clamped to two. The banner is
  what made neighbouring cards differ in height when examples grew a tag row
  and a recipe row; a grid of cards that are all *nearly* the same height
  reads as broken in a way a grid of identical ones does not. The recipe now
  lives in the tile's `title` and the Edit link's `aria-label`.
- **The name wraps, it never ellipses.** The names that used to be cut —
  "GOTHIC × DOUBLE-STR…" — are exactly the ones that say what the tile is.
- **The banner's negative margin reads `--tile-pad-x` / `--tile-pad-b`**, set
  on `.tile`. A tile with different padding would otherwise have its banner
  hanging 2px off each edge.

### One styler, and it is the homepage
There is one place on this site where text gets styled, and it has all forty-two
styles in it. Everything else hands off to it.

The character pages spent three releases trying to be a second one. First a
composer above the grid, which answered "what does this page do" with the
wrong one of the two things it does; then the composer below the grid; then a
two-slot builder with the face and the words in separate boxes and the
arrangement carried in the URL. Each round fixed the previous round's
complaint and kept the mistake underneath: a smaller styler, six styles
instead of forty-two, one link away from the real one. Following a homepage tile
into it meant landing on a page that had *lost* the style you clicked to get
there.

So the picker pages do not style anything. Every card carries the same one
action — **`＋ Add fancy text`**, a link to `/?text=<char> `, the generator
with that character already in the box. Baked into the HTML by the builder,
so it works with JavaScript off.

Three styled advert cards used to sit spliced into each grid, from the
release where the only route to the styler was a composer at the foot of the
page. They went when every card became that link: they were a third message
saying what ninety-six cards already said, and the only thing on the page
wearing text the visitor had not typed. Don't put them back without first
having an answer to "what does this say that the ninety-six do not".

**Carrying, and only when carrying is real.** A visitor who arrived from a
homepage character tile has a line already, and on this page that line is the
*constant* while the character is the *variable*. So the page stops being
"pick a face" and becomes **"which face goes with my words"**, and every card
**prints the combination** rather than the character alone — you choose
against something you can read instead of imagining it. That is the whole
reason the page never needed a text box:
- the homepage character tiles link to `/kaomoji/?text=<words>` — the words,
  never the face;
- `characters-page.js` reads `?text=` once and uses it four ways: printed on
  every card in `.char-glyph-text`, copied with the character (copying less
  than what is on screen reads as a bug), used to relabel the card's action
  from `＋ Add fancy text` to `✎ Style text` (same link, different sentence —
  without a line the press adds one, with a line it styles what is there),
  and written into every link that leaves — the cards, the mood chips, the hop to the other family, the group
  links on a hub. Losing the line by pressing "Cute" would make the chips a
  trap rather than a filter;
- the carried words are **dimmer than the character**. On ninety-six cards
  they are the constant, and giving them equal weight makes the one thing
  that differs the hardest thing to find. They are clamped to two lines, so a
  three-hundred-character line cannot turn the grid into a wall of text;
- the `.char-carry` strip is an **input**, and editing it re-runs all of the
  above live — printed lines, links, labels, mood chips, and the address via
  `replaceState`. It began as a read-only line with "Change the text or style
  it →" back to the generator; both halves were wrong, since changing was all
  that link did and every card already offers to style. It is **built by
  `characters-page.js`, never baked**: with JavaScript off none of the
  carrying works, and an input that silently does nothing is worse than no
  input. Empty, the page is a plain picker — bare faces, no extra card
  height;
- links are built with `encodeURIComponent`, not `URLSearchParams` — the
  latter spells a space `+`, and the site would then write the same line two
  ways on one page.

**A card with no line still hands over words.** With nothing carried, the
link is `/?text=<char> Fancy Text`, not `/?text=<char> `. A bare face at the
far end gives forty-two tiles showing a face and nothing else — nothing to see
the styles on, which is the whole reason to have gone. `SAMPLE_TEXT` in
`build_character_pages.py` must match the one in `app.js`;
`test/characters.test.js` checks that it does.

Nothing is stored. The line lives in the URL for exactly as long as the
visitor is inside the picker.

And on the homepage, the face is just **text in the text box**, which is what
makes the whole arrangement hold together — the forty-two tiles restyle around it
for free, and *Add a face* changes it. No third surface, no `?face=` /
`?place=` / `?style=` parameters, nothing on the picker pages to keep in sync
with the styler.

There **is** a text box on the picker pages again, and the line above is
still the rule it lives under. It holds the carried line and nothing else: no
style previews, no per-style output, no second gallery. What it edits is the
page's own state — which face goes with *these* words — and sending somebody
back to the generator to change one word cost them their place in a grid of
ninety-six. A box that starts previewing styles is the regression; a box that
edits what the page is already displaying is not.

### Substitution is welcome inside a face; an overlay is not
This is the distinction, not "face versus word". A substitution alphabet
swaps a glyph for a same-shaped one, so it belongs inside a kaomoji —
`(T_T)` in bold is `(𝐓_𝐓)`, still a face and arguably a better one, and
that happens today with no special handling. An **overlay** draws a line
*through* the glyph, and a line through a cat's face is not a style, it is
damage.

So `markable()` gates the overlays — the five combining-mark styles and
zalgo — and works a **word at a time**. A whitespace-delimited run that is
at least half letters and digits is a word: its letters take a mark, and so
does punctuation between two marked characters, with the word's own edges
closing the run. That keeps a strike unbroken through "isn't", "3.14",
"(parenthetical)" and a trailing "!". Anything else is a picture —
`(=^･ω･^=)`, `:)`, `¯\_(ツ)_/¯` — and takes nothing at all, *including the
one Greek letter in the middle of the cat* that would otherwise qualify on
its own. Wide, fullwidth, kana and Hangul bases are never marked in either
case. Six tests in `core.test.js` hold this down; don't "simplify" it back
to marking everything but the space, and don't reduce it to a per-character
rule — per-character was the version that left a bar through the omega.

### Combo quality bar
A preset combo must (a) render cleanly and (b) look **obviously** combined.
The Unicode reality behind that: combining marks (underline, strikethrough,
slash) stack on anything but render badly on Math Alphanumeric letters
(bold/script/fraktur…) and well on BMP letters (upside-down, small caps,
super/subscript). Alphabet styles no-op on already-styled text — so recipes
are "at most one alphabet style first, then effects". Subtle results
(spacing tweaks) don't make the cut; crossed/underlined/flipped stacks do.
Zalgo (`random: true`) never goes in a preset or example.

### Say where it works, and what it costs
Every tool page carries two things that are not decoration:
- a **"where this works" note** per style, from `supportNote(id)` in core.
  Notes attach by *mechanism* (math alphabet / combining mark / enclosed /
  partial coverage / fullwidth / reordered / zalgo), because the mechanism is
  what decides the answer — not one hand-written line per style.
- a **character-count readout** (`Site.renderCharCount`), reporting visible
  characters and, when they differ, what the string counts as against a length
  limit. This is the most-reported surprise with fancy text and it is
  completely invisible without the number.

On the focused pages a note that **two or more cards share is printed once**,
below the grid, under a label naming those styles ("Every style on this page"
when it is all of them). Notes attach by mechanism, so `/flip/` printed the
same five lines on three of its four cards. A card whose note is its own
keeps it. In a `.variant-tile` the note takes the spare height, not the
output, so the outputs and banners of a row stay level.

### Zalgo has a hard cap
`ZALGO_MAX_MARKS` (12) is a safety limit, not a style choice: shaping cost is
super-linear in marks per base character, so an uncapped slider hangs the tab.
Budget in **code points**, not draws from the mark pool — one pool entry
(U+0344) is stored decomposed and is two marks in one string.

### Combining marks and fullwidth do not mix
A strikethrough or underline is drawn to the width of its base character, so
on fullwidth bases the marks meet end to end and render as solid black bars
with the letters hidden. This is enforced in the engine now — see *Where a
combining mark is allowed to land* — rather than left to whoever writes the
next preset, but don't offer the combination as a recipe either: the result
is text with nothing visibly done to it.

### Small patterns to preserve
- Tiles that contain buttons are `div[role=button][tabindex=0]` with
  Enter/Space handling — no nested `<button>`s.
- Anything expandable carries `aria-expanded`; copy actions announce via the
  `#copy-live-region` polite live region.
- Sample text is "Fancy Text" whenever the input is empty; typing swaps it in
  live everywhere (including example-tile ✎ hrefs).
- Unicode gaps (subscript missing letters, small caps q/x) fall back to plain
  characters — this is expected, not a bug; don't "fix" it.
- localStorage access always wrapped (private mode falls back to in-memory);
  the favorites store migrates via one-time flags rather than key bumps. It
  now holds four kinds — styles, combos, mixes and `chars` (kaomoji and symbols,
  stored as the literal string, which is also their identity). A store written
  before `chars` existed gains the array in place; bumping `KEY` would throw
  away every favorite anybody has.
- The homepage accepts `?text=`, because the character pages hand off to it.
  A link that says "open this in the full generator" and silently drops the
  line would be worse than no link.
