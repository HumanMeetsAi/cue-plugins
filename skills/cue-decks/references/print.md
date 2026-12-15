## Exporting a deck: PDF and PowerPoint

A published deck downloads as a **print-ready PDF** — `GET <CUE_URL>/api/decks/:id/pdf` —
every slide at its final step, one page each. Multilingual decks render one file per
declared language: the default language is the bare `/pdf`, the others carry `?lang=<code>`
(an unknown language 404s). The download honors the deck's access tier exactly like the
viewer — a `public` deck is zero-friction, a `gated` deck needs the owner or a named person's
signed-in account, and a `link` deck needs its `?k=<token>` share credential. A PDF may be
rendered on its first request: then the route answers `202 {"status":"preparing","pollAfterMs":…}`
(or `503` while a fresh publish is still rendering) — wait `pollAfterMs` and ask again until it
redirects to the file. Slides the published version marks hidden are left out of the PDF and of
the exact PowerPoint (where the deployment's renderer supports it); the owner or a co-author gets
every slide with `?includeHidden=1` (for anyone else the parameter is ignored), served through a
signed per-download URL.

Some deployments also offer an **exact-look PowerPoint export** — `GET <CUE_URL>/api/decks/:id/pptx`,
with the same `?lang=` behavior, the same access model and the same first-request answer
(`202 {"status":"preparing","lang":…,"pollAfterMs":…}` until the file lands, then the redirect).
It is a **faithful rendered snapshot**: one full-bleed image per slide (a high-quality JPEG,
2560 px wide) plus the speaker notes — NOT editable text, shapes, or charts (each slide is a
picture, not a re-layoutable object). Documents have no PPTX export.

Both exports render **on demand**, one language at a time, the first time a version's file is
requested — a cold render can take ~1–2 minutes (longer for a very large deck) — then the
artifact CDN serves every later download instantly.
PPTX export, like secret links, is enabled per deck owner, and an operator can pause it for everyone: where it isn't
enabled the `/pptx` route 404s, so treat it as available only where it responds.

## Documents: sent, not performed

cue also builds DOCUMENTS — a second artifact kind alongside decks. A deck is performed
(a stage, transitions, a slide/step clock); a document is SENT (paper, sections, print
geometry). Same envelope: the gate, versioned hosting, access tiers, share links, feedback
notes, and the content-string + multi-language model all carry over unchanged. Reach for a
document when the reader sets the pace and the piece may become a PDF — reports, investor
letters, proposals, statements of work, flyers, posters.

### Choosing document vs deck

- **Deck** when it is spoken to a room, paced by an arrow key, and lives on a screen.
- **Document** when it is read alone, paced by the reader, and may be printed or PDF'd.
  Prose in paragraphs, a figure that keeps its caption, a pricing table, a signature block,
  a poster headline — all document, not slide.

### The manifest

A document default-exports a `DocumentManifest` (from `@/lib/types`), not a
`PresentationManifest`. Same `title` / `languages` / `defaultLang` / `theme` / `content` as a
deck, plus:

- `paper`: `{ size: "A5"|"A4"|"A3"|"A2"|"Letter", orientation?, bleed?, marksMargin? }`.
- `mode`: `"flow"` or `"fixed"` (below).
- `sections` (flow) OR `pages` (fixed) — exactly one. Each entry is
  `{ Component, navTitle?, notes? }`; a flow section also carries `id` (its stable anchor)
  and optional `breakBefore: "page"`.
- `running?`: print header/footer strings + `pageNumbers` — manifest DATA (`mode: "static"`),
  rendered natively in the page margins, not React components.
- `toc?`: the reading-view rail; on by default once ≥ 3 sections carry a `navTitle`.

Theme tokens are `--doc-*` (`--doc-paper`, `--doc-ink`, `--doc-accent`, `--doc-font-display`,
…) applied to `.doc-root` — the paper-side analog of a deck's `--deck-*`.

### Flow vs fixed

- **flow** — reports and proposals: sections stack into one continuous, reflowing article
  (~65ch measure, adapts to a phone) and auto-paginate to exact paper size as a print-ready
  PDF. The default for anything text-driven.
- **fixed** — flyers and posters: each page is an exact paper-size canvas scaled to the
  viewport; overset (anything past the trim) is a BUG the gate blocks. For single-composition
  art, not paginated reading.

### Typographic craft (the documents analog of motion — the gate can't check these)

- **Hold the measure.** ~65ch is the readable line; the flow article already caps there.
  Don't fight it wider — a full-bleed wall of text is unread.
- **Real hierarchy, not bold-everything.** One display face, a clear step from heading to
  body, whitespace doing the separating. Restraint reads as confidence, same as in a deck.
- **Break well and let type breathe.** Body copy runs `hyphens: auto` + `text-wrap: pretty`;
  reserve `breakBefore: "page"` for the few sections that open a new part, not every one.
  Wrap charts (with captions) in `Figure` (`@/lib/primitives`) so a page break never slices
  them, and build data tables with `DocTable` so the header repeats across pages.
- **AutoFit for display type.** Poster and flyer headlines go through `<AutoFit>`
  (`@/lib/primitives`) so a longer localization can't overflow the sheet. It fits the largest
  size to the box — but a single unbreakable word is governed by its `max`, so set `max`
  width-safe for the LONGEST unbreakable word in every declared language, not for the
  average line.
- **Running content is for print.** Header/footer strings + page numbers live on
  `manifest.running` and render in the page margins; the reading view itself stays paper-first
  and near-chromeless.
- **Bleed only when printing.** Leave `bleed: 0` unless the piece is headed to a print shop;
  then set `bleed: 3` (mm) and keep every important mark inside the trim.
- **Graphics are code**, exactly as for decks: inline SVG/CSS, a `data:` URI at most. The
  artifact CSP blocks every external host — fonts included — so faces are self-hosted system
  or repo stacks (with a CJK fallback), never a remote font URL.

### Starting a document

The template library is decks only — nothing to pull and adapt here, so a document is
authored from scratch against the manifest and craft rules above.
`cue_create_deck {title, kind: "document"}` opens an empty server-held draft workspace to
write into.
`kind` is set once at creation and is ignored on every later submit, so pick it
deliberately — a deck cannot become a document afterwards. Everything downstream (gate,
versions, access tiers, share links, feedback, languages) is identical to a deck.

### The verified PDF (PDF/UA) — what "qualified" means

A published document's PDF — `GET <CUE_URL>/api/decks/:id/pdf` — is not a browser print. It is
produced by an isolated worker chain (renderer capture → packager → veraPDF verifier) and served
ONLY when it verified as PDF/UA-1 with a receipt; `GET <CUE_URL>/api/decks/:id/render-status`
reports `state: done` when it is ready, `processing` while the worker runs (~30 s), and
`document_pdf_unsupported_qualified_profile` / `document_pdf_verification_failed` when the
document is outside the qualified subset (the document still publishes and reads fine on
screen — only the verified download is unavailable). Documents that verify are called
**qualified**; `cue_templates` marks any template that can produce one with
`qualified: true` — and no shipped template is inside the subset today, so a qualified
document is authored from scratch against these rules. The rules the renderer enforces —
every rejection names one of them:

- **Fixed mode, one language, no bleed needed.** `mode: "fixed"`, `languages: ["en"]` (exactly
  one; Latin, Cyrillic or Greek script), the default screen profile. Flow documents cannot
  qualify (no `.doc-sheet`; the TOC rail is a `<button>`).
- **Each page component returns a fragment of allowed elements directly** (the engine wraps it
  in `.doc-sheet`): only `h1`–`h6`, `p`, `blockquote`, `figure` (one `img` with `alt`, png/jpeg/
  webp `data:` or same-origin), `ul`/`ol` (leaf-text `li`, `list-style: disc inside` /
  `decimal inside`), `table` (`border-collapse: separate; border-spacing: 0`, rectangular, `th`
  with `id` + `scope="col|row"`, `td` with `headers="<th ids>"`, cells leaf text), and empty
  `div.cue-safe-decoration` for bands/rules. No wrapper `div`, `section`, `header`, `span` at
  the top level; inline markup inside a block is `span`/`em`/`strong`/`code`/`a` only, unnested;
  a link is canonical public `https://…` or `#id`, and must fit on one visual line.
- **Opaque colours everywhere** (`#rrggbb` / `rgb()`; no `rgba`, `transparent`, `color-mix`
  with alpha, `opacity`). Backgrounds are a solid colour or a two-stop `linear-gradient` `to
  right` / `to bottom` — no radial or layered gradients. Borders solid, uniform, ≤ 32px,
  `border-radius: 0`. Paint (background/border) only on the sheet, on direct `h*`/`p`/
  `blockquote` children, on `div.cue-safe-decoration`, and on `th`/`td`.
- **None of:** transforms, filters, box/text shadows, outlines, `overflow` other than visible,
  `position`/`z-index`/`order` on anything but the sheet, negative margins, `letter-spacing`,
  `word-spacing`, `text-transform`, `white-space` other than normal, font-feature/variation
  settings, `::before`/`::after`/`::first-letter`/`::first-line` rules ANYWHERE in the
  document's CSS, `text-decoration` (links included: set `text-decoration: none`), hidden or
  `visibility: hidden` content, tabs/newlines/double spaces inside a text node, `<AutoFit>`
  (it is a `div`). A page may not END on a decoration — every `div.cue-safe-decoration` must be
  followed by semantic text on the same page.
- **Fonts and weight.** The PDF text is set in the pinned Noto Sans regardless of the screen
  face, and the theme's `--doc-font-body` / `--doc-font-display` stacks must map to it: end
  them in `sans-serif` (the engine's default body stack ends in `serif` and is rejected as
  "font outside the qualified Noto Sans mapping"); `font-weight` must resolve to 400 or 700,
  `font-style` normal or italic.
- **Geometry.** Everything must lie inside the sheet: inset with the children's margins (the
  page component cannot reach the sheet; a first-child top margin is safe since D143), keep
  `line-height ≥ 1.4`, leave room against the overset gate. Soft-wrapped paragraphs are fine.

No shipped template is inside the subset today, so there is nothing to start from: author the
fixed A4 sheet directly from the rulebook above — page components returning bare
`h*`/`p`/`ul`/`table` fragments, opaque colours only, a `sans-serif`-terminated font stack, no
pseudo-elements anywhere in the CSS.
When `/render-status` reports a failure, the delivery's diagnostics name the exact rule
(`unsupported safe document content: <rule>`); fix precisely that.

### Print honesty

The PDF pipeline outputs **sRGB** — no CMYK, ICC profiles, spot colors, or overprint. Call the
export a **"print-ready PDF"**, never "offset-proof" or "press-ready CMYK." It prints cleanly
on any office or short-run digital printer; a commercial offset run does its own color
conversion at the shop.

