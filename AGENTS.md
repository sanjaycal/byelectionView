# AGENTS.md

Notes for anyone (human or agent) working on this repo. Read this before
changing the UI.

## What the app is

A client-only Svelte 5 + Vite dashboard. It polls the Elections Canada results
download every 10 seconds and renders one card per by-election, plus a modal
with the current and previous results. There is no server, no database and no
build-time API dependency — `npm run build` produces a static bundle.

```
npm run dev              # vite dev server (5173, or 5174 if 5173 is taken)
npm run build            # static bundle into dist/
npm run preview          # serve dist/
npm run fetch:previous   # regenerate src/data/previous-results-2025.json
```

A dev server is often already running in the workspace; check before starting
another one.

## Data flow

1. `src/App.svelte` calls `fetchResults()` in `src/lib/ec.js` on a timer. The
   interval is 30s by default and is user-selectable (30s/1m/2m/3m/4m/5m) from the
   settings panel; it is clamped to the 30s-5m window and persisted in
   `localStorage` under `byelection.refreshTime`.
2. The Elections Canada endpoint sends no CORS headers, so the request goes
   through a CORS proxy. `PROXY_TEMPLATES` in `src/lib/ec.js` lists them;
   r.jina.ai is the only entry left (the others repeatedly served stale,
   blocked or unusable responses). The fallback loop in `App.svelte`
   (`fetchViaFallback`) still walks whatever entries the list has, so
   re-adding one later restores the automatic fallback. The winner is shown
   in the header and stored in `localStorage`.
3. `parseResults()` splits the tab delimited file. It locates the header row by
   looking for `Electoral district number` rather than assuming it is on line
   2, because some proxies (r.jina.ai) prepend their own preamble. Column
   indexes are resolved from the header names, not hardcoded positions.
4. Rows are grouped by riding and by result type. Only `preliminary` rows are
   used for the live view.
5. The modal's right hand column comes from `src/data/previous-results-2025.json`,
   looked up by riding name through `src/lib/previous.js`.
6. "Polls reporting" is scraped from the per-riding ENR pages (the download has
   no poll counts); see the note below for how that works.

## Things that are true and easy to break

- **"Polls reporting" comes from the per-riding ENR web pages, not the download.**
  The tab delimited file still has no poll counts. Each riding's page
  (`ElectoralDistricts.aspx?ed=<ed>`) carries a `Polls Reporting: N of M (P %)`
  line; the `ed` ids are an internal numbering (not the district numbers in
  the download) and are mapped from the districts listing page once, then
  cached (`districtIds` in App.svelte). Matching normalises em/en dashes to
  `--` (`normalizeRidingName` in ec.js). Polls are scraped through the same
  CORS proxy fallback as the results but at most once a minute
  (`POLLS_REFRESH_MS`), not on every poll, and failures are silent — the
  cards fall back to `N/A`. Ballots cast is shown alongside. The same page
  also carries a `Number of electors on list: E` line, and the download has
  no electors column, so `parsePollsReporting` scrapes that too; the modal's
  current column shows the electors count and a live turnout derived from it
  (`ballots cast ÷ electors`, computed in the modal from the download's
  total, so it moves on every results poll even though the riding page is
  only fetched once a minute). r.jina.ai serves stale cached snapshots of
  these pages (a riding stuck at "0 of 0" while the live site was already
  reporting), so `fetchText` in `ec.js` appends a minute-resolution
  `_=<timestamp>` cache-buster to every proxied target. Do not remove it.
- **The 2025 file is generated, not hand-edited.** `scripts/fetch-previous-results.mjs`
  pulls riding results from Wikipedia (whose underlying source is Elections
  Canada). It keys them by the Elections Canada spelling (`Chicoutimi--Le
  Fjord`) while the UI shows em dashes; `previous.js` normalises both. Some
  riding articles are titled `... (federal electoral district)` because the
  bare name redirects elsewhere (Rosemont's points at the neighbourhood) —
  `toEcName` strips the suffix, so pass the full title to `--only`.
  `previous.js` also derives a surname per candidate (last word of the name):
  the modal keys its rows by surname + party, and several 2025 races ran
  multiple Independents, which would otherwise collide.
  Current-vs-2025 comparisons (the swing column and the triangle markers in
  both the card and the modal) all go through `compareKey()` in `format.js`:
  parties match by label alone, but an Independent is not a party, so
  Independents match by surname + party — a by-election Independent is only
  compared with the 2025 Independent of the same name, and one without a
  namesake gets no swing and no marker at all.
  Several English data templates were left half-filled (empty turnout /
  rejected cells — Yorkton—Melville among them); `--fill` re-fetches those
  entries and tops the gaps up from the French data template
  (`Modèle:Élection générale canadienne de 2025 — <riding>`, params
  `rejetés=` / `inscrits=`), then derives ballots cast (valid + rejected) and
  turnout (ballots ÷ electors). Re-run `npm run fetch:previous -- --fill`
  whenever entries show `null` summary numbers.
- **Wikipedia rate limits aggressively.** The generator runs one request at a
  time with backoff and writes progress to disk so it can be re-run. Do not add
  parallel workers — that is what caused the 429s before.
- **`border-radius: 0 !important` is global** in `src/app.css`. Everything is
  meant to be square corners. Do not add rounded corners anywhere.
- **The theme is light mode** with Share Tech Mono (`@fontsource/share-tech-mono`).
  Colours are CSS custom properties in `src/app.css`; the dark palette it
  replaced is gone.

## Svelte gotchas that bit us

These cost real time; check them before assuming the CSS is broken.

- **The compiler prunes CSS rules it cannot statically match.** A selector like
  `.cparty.is-short .full` is dropped from the build when `is-short` is only
  ever added at runtime with `classList`. Write it as
  `.cparty:global(.is-short) .full`. This is why the party abbreviation
  appeared to "do nothing" until it was fixed.
- **Scoped styles do not reach into a child component's markup.** An attempt to
  build a reusable `<BarText>` component left the party labels unstyled,
  because the parent's `.cparty` rules never matched the element the child
  rendered. Shared markup now lives in the parent, and the shared helper
  classes (`.bar-wrap`, `.bar-under`, `.bar-over`) are global in `app.css`.
- **`text-overflow: ellipsis` only works when the text is a direct inline
  child of the clipped box.** Wrapping the text in an `inline-flex` child
  silently loses the ellipsis. Keep the text inline.
- **Measuring text in the DOM is unreliable right after mount.** The webfont
  arrives after first paint and changes every width. The actions in
  `src/lib/partyLabel.js` re-measure on `ResizeObserver`, on `window.resize` and
  on `document.fonts.ready`. Keep all three.

## Layout gotchas

- **Grid and flex items have an automatic minimum size of `auto`**, so a long
  unbreakable riding name used to force the whole card wider than its column
  and push a horizontal scrollbar onto the page (visible around 900–1000px
  with a devtools panel docked). The fix was `min-width: 0` on the card,
  `overflow-wrap: anywhere` on the riding title, and a stats row that wraps.
  If a new column is added, give it the same treatment.
- **The modal's foot stats are an auto-fill grid, not a flex wrap.** The
  stat pairs under each results list are sized `repeat(auto-fill, minmax(8rem,
  1fr))` — `8.5rem` for the 2025 column, which runs five pairs to the current
  column's six and would otherwise strand its last pair alone on a second
  row at full width — so they sit on one row while they fit and wrap onto
  aligned table rows with however many pairs land on each. The minimum is
  the wrap point: smaller crams every pair into one squeezed row, larger
  breaks the rows early and lopsided. Do not go back to flex-wrap; its
  second row is ragged because the pairs have different natural widths.
- **Tables size their columns to their content.** The modal's rows used to be
  tables with `table-layout: fixed` and sized numeric columns, because a long
  candidate name used to push the votes column off the edge of the modal. They
  are flex rows now, and the numeric columns have fixed widths instead.
- **The modal's column header has to be laid out like the rows.** The header
  cells carry the same classes as the row cells (`num votes`, `num pct`,
  `num delta`) and the candidate cell grows like the rows' `.who` does
  (`flex: 1 1 auto; min-width: 0`). Without that the header sat wherever the
  word "Candidate" happened to end, and the column titles did not line up
  with the numbers under them.
- **Card sections are aligned across each grid row with subgrid.** Each card
  is `display: grid; grid-row: span 3; grid-template-rows: subgrid`, so its
  three rows (name header, stats, candidate list) share the implicit row
  tracks of the card grid. A riding name that wraps to two lines sizes the
  header track for every card in that visual row, and the rule under the
  name stays level across the row. The card also declares
  `grid-template-columns: minmax(0, 1fr)`: without it the single implicit
  `auto` column sizes to the max-content of the widest candidate row and
  overflows the card, which `overflow: hidden` turns into the badge and the
  vote/pct columns being clipped on narrow screens. Without subgrid (older
  browsers) the rows declaration is dropped and the card degrades to a
  plain stacked grid, which looks like the old flex column. If a fourth
  section is added to the card, bump the span and keep the section a direct
  child of the card.

## The bar-with-text technique

Each candidate row is the bar: the row's background is a gradient that fills to
the candidate's share, and the text sits on top of it.

To change the text colour exactly at the edge of the fill, the text is drawn
twice:

- `.bar-under` — the normal colour, in the flow, keeps the ellipsis.
- `.bar-over` — the contrast colour, absolutely positioned on top. It is the
  full width of the box and is clipped at the fill edge with
  `clip-path: inset(0 calc(100% - var(--visible)) 0 0)`.

The over copy has to be laid out exactly like the under copy, or the two end
up at different x positions and the row looks doubled up. That is why it is
`width: 100%` and cut with `clip-path`, rather than sized to `--visible`:
a narrower box re-flows the right-aligned text (the vote and percentage
columns) so it no longer sits on top of the copy underneath.

It also has to be truncated the same way, so both copies use
`text-overflow: ellipsis`. The browser makes room for the ellipsis, so a copy
that clips instead is cut a character further along and the dark ellipsis and
the white text land on top of each other. With the ellipsis in both copies they
sit exactly on top of each other, and the one on the coloured part of the bar
is the contrast colour.

`barContrast()` in `src/lib/partyLabel.js` measures the fill edge and sets
`--visible` on each label, so the boundary lands mid-glyph. The fill edge is
the only cut the over copy gets; the right hand edge of the box is where both
copies put their ellipsis.

The contrast colour is chosen per party by `contrastText()` in `format.js`:
white on the red, blue and green fills, near-black on orange, where white is
unreadable. That means the split is invisible on orange rows.

## The 2025 marker triangles

The pair of triangles that mark where a party stood in the 2025 election uses
the same split as the text. Each triangle is a `.tri` element with `data-on-bar`,
so `barContrast()` measures the fill edge for it the same way it does for the
labels, and sets `--visible` on it.

The triangle is not drawn twice. It is one element with a background gradient
that runs `--on-fill` up to `--visible` and `--text` after it, so the colour
changes exactly at the fill edge. The shape comes from `clip-path`, not the
border trick the old `::before`/`::after` markers used.

`.marker` and `.tri` are global in `app.css`, because both the card and the
modal render them and scoped styles would not reach across.

Markers are suppressed below `MARK_MIN_PCT` (1%) in `format.js`: a party that
won a sliver last time parks its triangles hard against the left edge of the
row, where they read as noise. The same rule hides the by-election markers on
the previous column while the by-election counts are still at zero.

`barContrast()` also watches the row's `style` attribute. New results change
`--pct`, which moves the fill edge without changing the size of the row, so
neither the `ResizeObserver` nor the class `MutationObserver` fires. Without
that watcher the split goes stale after the first poll.

## Party abbreviations

The party label is shortened per row when the full one will not fit next to the
candidate name. `abbreviateParty()` maps the long labels to the short ones
(`NDP-New Democratic Party` → `NDP`, `Liberal` → `LPC`, and so on), falling
back to initials for anything unknown, and `shortenIfNeeded()` decides per row
whether to swap it in. Both live in `src/lib/partyLabel.js` and are shared by
the card and the modal.

Measuring that is fiddly, because the name is clipped with an ellipsis:

- **The name's width has to come from `scrollWidth`, not `clientWidth`.**
  `clientWidth` is the width the text was squeezed into, which is exactly the
  thing being tested.
- **The hidden full label keeps `width: max-content`.** It is taken out of the
  flow with `position: absolute` when the row is short, and without that the
  absolute box gets clamped to the width of the abbreviation that replaced it.
  The measurement then reads the short width, the row decides it fits, and the
  label flips back and forth.
- **The row's width changes when the label is swapped**, which moves the label
  along the bar, so `barContrast()` watches for class changes with a
  `MutationObserver` and measures the fill edge again.

## Verifying a change

There is no test suite. Check things by eye:

```bash
npm run build                                     # must be clean
npm run dev &
google-chrome --headless --disable-gpu --no-sandbox --hide-scrollbars \
  --window-size=1600,900 --virtual-time-budget=13000 \
  --screenshot=/tmp/shot.png "http://localhost:5173/?proxy=jina"
```

Add `--force-device-scale-factor=2.5` to read small text in the screenshot.
Useful query strings: `?proxy=jina` (pick the proxy that works from this
machine), `?source=/EventResults.txt` (no network), `?open=24018` (open a
riding).

Check for horizontal overflow at the widths that broke before — 900, 950,
1000px — by comparing `document.documentElement.scrollWidth` with `clientWidth`;
they must be equal.

## Branch workflow

`master` is the stable view and the `experiment/*` branches are the
playground. When an experiment is done, `master` moves on and the experiment is
rebased onto it:

```bash
git checkout master && git commit ...      # land the shared fix on master
git checkout experiment/bar-text
git rebase master                          # replay the experiment on top
```

An experiment that is good enough to ship is merged into `master` instead
(`git merge --ff-only experiment/bar-text`), which brings the whole stack with
it — `experiment/bar-text` was stacked on `experiment/cards-cleanup`, which was
stacked on `master`. Nothing is pushed to `origin` unless it is asked for.

## Conventions

- Svelte 5 runes (`$state`, `$derived`, `$props`), `onclick={...}` handlers.
- Component styles are scoped; shared or dynamically-classed selectors use
  `:global()`.
- Colours come from the custom properties in `src/app.css`.
- Two decimal places are not needed anywhere; percentages are shown to one.
- Commit messages are short and lowercase, e.g. `fix horizontal overflow
  between 900-1000px`.
