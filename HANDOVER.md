# Handover — 2026-10-22 (site LIVE, serving 0.12.0; the nine held branches — `held-tasktoggle`, `held-nextitem`, `held-ipadtex`, `held-latextitle`, `held-0120-audit`, `held-exportread`, `held-mermaidwarn`, `held-engine551`, `held-escapepercent` — PUBLISHED 2026-10-22 on the owner's "Land and push all!" and pushed; held: `held-ipadpdf` (PDF via LaTeX on the iPad), waiting for the owner's device check and Clew-boss's word)

Session state and open items. Durable conventions — editing the manual,
the house style, the nginx gotcha — live in **CLAUDE.md**; the layout and
the deploy procedure in **README.md**. Trust both. This file is
rewritten each session; keep it short and current. **This repository is
public**: nothing tracked may hold credentials, login accounts or key
names.

## 0. Resume here

- **0.12.1 RELEASE PASS (the owner's "Go … B", via Clew-boss,
  2026-10-22), HELD on `release-0.12.1` `d9013b0`** (worktree
  `../Clew-docs-0.12.1`): `0a0c2e2` merges main (stamp-only conflicts in
  37 pages, restamped); `94a4baf` brings What's new up to date (every
  manual commit since `8473369`: books, title pages, Clew's LaTeX style,
  PostScript/fonts, export figures by the built-in TeX, colon conversion,
  list keys, the `---` header, exports' links/images, PDF embeds, `%`,
  scroll sync, apps' hosts and secrets, restricted PDF refusal; the iPad
  section rewritten to what is live, no PDF via LaTeX) and retakes 15
  shots from dev.17 = Clew-app `146107c` (scratch `$SC/tp/app146v`, its
  own vendor, `CLEW_MPTIKZ_DIR` = a copy of the pinned 0.5.0; driver
  `$SC/rel/shot.sh`); `0e8aac5` adds live-edit-source-icon.png to
  live-edit #frames. trust-restricted came out byte-identical.
  `23bb99a`: Clew-boss's calls — math.jpg cropped at row 1500 of
  2560 (the Earthrise edge starts at 1520), tabbing.png at 1610 (above
  "Left Middle Right"), pdf-annotations keeps three quotes, the plain
  revealed strong accepted — and kanban.jpg in (the Pipeline board has no
  `%%`). Review shots now live in `shots/out/` (gitignored, `8ca8a6c` on
  main; today's 25 copied there). `14b4363`: C1, Obsidian's `%%` comments hidden (Clew-app
  `42bb9c8`, measured on `$SC/tp/app42bv`, `oc-scenario.js`,
  `ocrv-*.js`): dialect's Obsidian box (`#obsidian-comments`) and a
  Reference row; export #one-source's `%` paragraph (an unpartnered `%%`
  prints, a comment is left out); What's new's Changed item. `8a0be37`: C4, export #latex-style says Garamond-Math is needed only
  for a note with maths, a footnote mark or a superscript (Clew-app
  `a14ec13`, `$SC/tp/appa14v`, `c4-scenario.js`: prose drops the
  `\setmathfont` line; PDF fonts as before); no What's new line, on
  Clew-boss's word. `e7625b2`: What's new takes Clew-app's gap list (fa01bb0
  docs/dev/release-0.12.1.md §2), each measured on `appa14v` against
  `app012v` (`gap-scenario.js`, `gaple-scenario.js`, live-edit shots
  `$SC/rel/eq-*`, `lt-*`; Mathematica's `.m` by code at both, the index
  slices from ef5f7f2's code). Left out: "markup in code was swallowed"
  (0.12.0 already prints it; only the inline `<script>` was real, per
  ef8577e), 6ab62ae and 038ec6f (faults born after 0.12.0), a table that
  scrolls (not measured). The owner's "all recommendations" (via
  Clew-boss, 2026-10-23) needed no edit: an unclosed `%%` stays text
  (dialect's Obsidian box already says so); PDF citations in the vault's
  style is parked past 0.12.1 (the pages already say a LaTeX export never
  takes the vault's style). `d66549f`: Clew-app `461cc46`'s failure help (TeX's
  help for the first error) in export #latex-engine, "The PDF was not
  produced", command-line's `--pdf` and a What's new Better item —
  measured on Clew-app `cb0231e` (`$SC/tp/appcb0`, its own vendor 794cc9c,
  mp-tikz-wasm 0.5.1 staged from its manifest; `fh-scenario.js`, real
  latexmk, LuaLaTeX and pdfLaTeX). The desktop reads latexmk's log, never
  mp-tikz-wasm's diagnostics: 0.5.1 changes no desktop PDF via LaTeX text;
  a figure's fontspec error box is whole under 0.5.1 and still names the
  family (diagrams #system-fonts holds). Clew-iOS still pins 0.5.0 and
  lacks 461cc46, so held-ipadpdf is untouched. `a02516c`: math.jpg
  retaken on cb0231e (one ∎ ending the proof, demo vault b36b656), cropped
  at 1500 as before. `46e7edf`: What's new
  Fixed, a failed Mathematica block warned in HTML, LaTeX and PDF via
  LaTeX, its box Mathematica's, its log the message alone (Clew-app
  80b6f20; `mx-scenario.js`, real wolframscript, Exit[4], cb0231e against
  0.12.0 `$SC/tp/app012v`). `5599d7a`: export #latex-engine corrected for Clew-app
  `21d6d0f` (`$SC/tp/appd21`, `fh2-scenario.js`): a LaTeX3 error's help is
  given too (fontspec's missing font), only a fatal one has none. `580d810`:
  the proof's ∎ (reading mode, HTML; a paragraph-ending proof only — the
  owner's open question on lists, maths, code). `fc20a1b`: inline
  Mathematica works, text results in LaTeX/PDF, `<`/`&` as written
  (`mi-scenario.js`, `mr2-*`, `qe-*`, `qh-*`). `a080851` and `b2b3f72`:
  Clew-boss's two one-clause fixes (a PACKAGE's fatal error has no help,
  TeX's own keeps it; 0.12.0's inline fault both ways, by whether a block
  had run in the folder). Third line WITHDRAWN by Clew-boss: reading mode
  still writes `<note's folder>/Mathematica/` (unchanged since 0.12.0, the
  jmarkdown CLI's folder too) — the owner's call whether it moves; no line,
  no advice to delete it. `8c4a18d`: the file explorer's icons and
  indentation (Clew-app `cd39a81`/`cfa279b`, ships in 0.12.1):
  vaults-and-files #explorer and a What's new Better item, no iPad line
  (Clew-iOS has empty icon slots until it syncs); welcome.jpg (new recipe
  `shots/welcome.js`, Apps closed), math.jpg, live-edit.png,
  shell-panel.png and the landing kanban.jpg retaken on `cfa279b`
  (`$SC/tp/appcfa`) — outside the explorer unchanged but for a date, a
  clock and a word total. The older full shots with no recipe still show
  the old explorer (Clew-boss: a known gap for after 0.12.1).
  `241da81`: folders start closed (Clew-app `0045b24`, the owner's ask
  2026-11-17): #explorer's folders paragraph, the workspace.json row ("left
  open"), a What's new Changed item with the once-only upgrade note. 35
  shots show folders open (no text calls that the default); the five
  recipe shots would retake on their top level unless the recipe opens
  folders — not retaken, on Clew-boss's word. `b56b928`: Clew-app
  `50c2e2e` (`@begin(noprint)`, export #noprint; an HTML and a website
  export keep it, the owner's open question, one sentence) and `393d482`
  (Notes as PDF (reading view), export #many-pdfs), dialect #blocks, two
  What's new New items; measured on `$SC/tp/app393` (`$SC/np`). Export's
  palette-export.png lacks the new command (retake it and its caption at
  the release pass, Clew-boss). `f4cfc6b`: renamed `@begin(clew-only)`
  (Clew-app `c37ce1c`, the owner's name), now out of every export, HTML
  and website too; anchor #clew-only; measured on `$SC/tp/appc37`
  (`$SC/co`). `10cffe6`: the iPad lines for both (Clew-iOS p4 `9abb00c`, p5
  `d676821`, simulator only; Keep Both/Cancel, Replace the owner's open
  question; no PDF via LaTeX named, as held-ipadpdf would add it —
  add it to #clew-only's iPad callout when held-ipadpdf merges).
  `afc50c7`: the iPad's explorer (icons and indentation, Clew-iOS
  `0456399`; folders closed, `8e20535`), an On iPad callout in #explorer
  and What's new's iPad list. `bbea2b1`: live edit's environment
  frames, a rule per level ending in a └, blocks inside the rules,
  clew-only's rule dashed and head "Clew only" + faint "left out of PDFs
  and exports" (no "·" on screen) — Clew-app `73b9d0e`, read from source:
  live-edit #lines (and its 0.12.0 parenthetical) and export #clew-only.
  `bfaa6d8`: its What's new Better item. Both verified by Clew-boss.
  `232bb8f`: ⌘⌥E, an environment with its name typed once (Clew-app
  `a7fcae9`, env-insert.js): editing #formatting's bullet, both hotkey
  tables, #hk-unbound, What's new New; "Every item is a command" now
  names the text styles, ⌘K, ⌘⌥T and ⌘⌥E. The older palette "Insert
  environment…" (format:env) is a different command — called by key and
  menu path. `3ca5548`: each rule starts with a ┌ (`9e445ce`), and
  an `@begin` body is drawn without the indentation reading mode strips
  (`d751de3`; closed `@begin` only, not `:::`), with the What's new item
  rewritten. Both verified by Clew-boss; Mac only, no iPad line until
  Clew-iOS syncs. `8090e7b`: the link preview's Open opens a new tab
  (Clew-app `5046097`, link-at.js#openInNewTab), its own tab where this
  pane has one, ⌘-click this tab, a PDF as #pdf-links says — editing
  #link-previews; the "No note called …" card follows the same rule
  ("opens it as Open would"; back to the old wording if the owner wants
  it in this tab). `9505b07`: What's new Changed item. Both
  accepted by Clew-boss. `a96dd12`: Clew-app `23eb983` (a link
  clicked inside a preview opens in a new tab too; the setting
  `linkPreviewOpens`, Appearance → "Links followed from a link preview
  open", new-tab | this-tab, ⌘ the other, a PDF as a PDF link whatever
  it says) and `f6763c1` (inner links were seldom followed — the popover
  hid on window blur under the press; Esc after a click inside; focus
  handed back): editing #link-previews, a settings row, What's new's
  Changed item widened and a Fixed item (in 0.12.0 by code: `64fb7b2`'s
  onBlur unchanged to `f6763c1`). Accepted by Clew-boss; no settings shot
  shows Appearance. `b21233f`: spell checking (Clew-app `9bcd744`):
  editing #spelling (what is checked and left alone, tags included; the
  right-click menu; 500 KB; no autocorrect), "Check spelling" and
  "Spelling languages" rows after Auto-fill, the owner's privacy line
  (Windows and Linux fetch dictionaries from Google's servers), What's
  new New. Accepted by Clew-boss; no iPad line. "Talks to no server it
  was not explicitly pointed at" (index.html, introduction.html): DONE
  in `d9013b0`, see below. The live site keeps 0.12.0's line, which is
  right for 0.12.0.
  `55f1ce3`: `{{name}}` in live edit shows the header's value
  (Clew-app `6af8a0d`, the owner's ask 2026-11-28): live-edit
  #inline-text (the value in the note's font, "empty" faint, an unset
  name as written in red, the name matched exactly, the engine's markers
  keep their name chips unless the header sets that key; 0.12.0: the
  name, monospaced), one sentence in properties #frontmatter (what
  `{{name}}` prints; quotes kept; only `[-a-zA-Z0-9 ]` keys, so
  `due_date:` is part of the key above), What's new Better. live-edit.png
  shows the old `title` chip: a recipe shot, retaken at the release pass.
  `8a8a5f1`: Paragraphs spaced or indented (Clew-app `f474784`,
  the owner's choice 2026-11-28): reading-mode #paragraphs (new h2),
  live-edit #paragraphs, export #two-pdfs ("Four details"), an
  Appearance row after Live preview, What's new New. `dbc20f2` (a
  callout's box ends at its last `>` line) not written: the manual does
  not describe callout edges in live edit. No screenshot change.
  `ff119c2`: Joined quotes (jmarkdown `8ce758d`, Clew-app `594d4b8`
  + `a2a0e7b`, the owner's "middle way" 2026-11-28): dialect #quotes (the
  Blockquotes bullet: a quote ends at its first line without `>`; one
  touching a paragraph belongs to it; `Joined quotes: false`; the CLI
  keeps CommonMark's rule), a callouts paragraph, live-edit #lines (the
  line after a quote is prose; a callout's box ends at its last `>`
  line, so `dbc20f2` is in after all) and #paragraphs, reading-mode
  #paragraphs, an export Reference row, What's new Changed. The half
  line is reading mode's only (an HTML export uses the user's template).
  No screenshot change (no example-vault quote touches a paragraph).
  crossref-preview.png shows a frame (Figure 1 at its foot): review it at
  the release pass, no retake now.
  `d57d84a`: Autocorrect and Ctrl-L (Clew-app `ad09075`, `8b3cd84`,
  `477a306`, relayed by Clew-app on Clew-boss's instruction 2026-11-29):
  editing #spelling loses "nothing is corrected as you type"; a new
  #autocorrect paragraph (Correct spelling automatically, off by default;
  at the space or Enter after a word; a near miss only; what it leaves
  alone, file names, paths and web addresses among them; ⌘Z and
  Backspace put-backs; needs Check spelling); #recenter in Working with
  long notes (⌃L, Mac only, no key on Windows and Linux); an Appearance
  row; hotkey rows in editing, settings-and-hotkeys and live-edit; the
  notation paragraph's one exception; What's new New. The iPad's
  keyboard autocorrect is not written: it waits for Clew-iOS. No
  screenshot change. Clew-boss checked it (and measured ⌃L from a table
  cell). `6dfd397`: editing's Reference row names the command as
  the app does, "Center the cursor's line in the pane" (Clew-boss's nit);
  live-edit's What column keeps the description "Centre".
  `593664c`: Settings as a sidebar of pages (Clew-app `56b13f5`,
  guide `cb4b74d`, relayed by Clew-app on Clew-boss's instruction
  2026-11-29): settings-and-hotkeys #pages and #search, the chapter
  regrouped by page (h3 per page, h4 per heading as the app's crumb
  "Editor › Spelling", every entry moved verbatim, the old anchors kept),
  49 Settings paths in 13 pages, What's new New. "Settings → This vault"
  is kept (the sidebar's group; the page is named after the vault). The
  iPad callout names its rows without placing them: how the iPad's
  Settings looks waits for Clew-iOS. Release pass: retake
  settings-hotkeys.png and plugins-settings.png (both show the old single
  page; plugins' alt text says "scrolled to the This vault section").
  `1a3a647`: What's new's "The demo vault keeps up" said an upgrade
  never changes a note already there; src/main/demo-sync.js updates every
  note the user never changed (Getting started was right). Clew-boss's
  correction, 2026-12-01. `f3dbd16`: "every note and app you never
  changed" (an app's unchanged files are refreshed too; Clew-boss's nit).
  dev.30's features, from Clew-app origin/main `b2d0ffa`; no briefs were
  sent, all VERIFIED by Clew-boss 2026-12-04:
  - `bb52083`: folder icons by name (03a08c5), in vaults-and-files
    #explorer and What's new Better.
  - `8061328`: spell checking and autocorrect leave a widget alone
    (533386f), "once its closing ] is typed".
  - `e958273`: What's new Fixed.
    - A proof's ∎ is on its own last line whatever the proof ends in
      (39d49bd). A note's HTML export still drops it after a list, code or
      a display; that sentence goes stale when jmarkdown `2f10f54` is
      vendored (held for the owner). Clew-boss will say when, and the HTML
      export gets re-measured then.
    - A widget in prose is shown as written (17af136; the bug was in
      0.12.0, measured by Clew-boss).
  - `d9013b0` (tip): the owner's "Name both" (2026-12-01, via
    Clew-boss). The landing and the introduction name the daily update
    check (clew-app.com, which Settings turns off) and the Windows/Linux
    Google dictionaries; "Nothing you type is sent". What's new's Spell
    checking item says the dictionaries download.

  Waiting for Clew-iOS's sync, which is still at Clew-app 6341c9e:
  - the iPad Settings items (a)–(d), af9f319..b2d0ffa;
  - vaults-and-files' "On iPad … the explorer looks the same". Qualify it
    if the sync misses the release.

  Still to
  come: dev.18 (`cfdf3ef`, no visible change), Version bump, date line, downloads: at release.

- **Guide ownership (the owner, 2026-12-01).** Clew-docs owns the prose
  of Clew-app's `demo-vault/Guide/*.md`.
  - Where: the clone `~/Source/Clew/Clew-guide`, a full clone, not a
    worktree. Its untracked pre-push hook allows only
    `refs/heads/docs/guide-*`.
  - How a change goes: one squashed commit per change, pushed on
    Clew-boss's word. Clew-app fast-forwards it onto main and runs
    `npm run gen-demo-history`. Delete the branch once Clew-boss says it
    has landed.
  - Done: Guide/Widgets.md, `9744480`, landed on Clew-app main by
    `1eb84ca`, branch deleted.
  - Never land during a dev-build freeze. One is on for dev.30 (b2d0ffa)
    as of 2026-12-04; Clew-app will say when it lifts.

- **HELD, drafted 2026-10-22 on Clew-boss's notice (Clew-iOS 875e177,
  pushed, bound for TestFlight):** `held-ipadpdf` `a4e2d67` (worktree
  `../Clew-docs-ipadpdf`, off main `6158e10`). `489339d`: export.html's
  On iPad callout — all four exports; the iPad's .tex colours its code
  itself, not minted (jmarkdown `LaTeX highlighter: highlight.js`), so no
  shell escape; PDF via LaTeX typeset by the built-in TeX, only the PDF
  shared; LuaLaTeX in EB Garamond + Garamond-Math (Latin Modern Math
  under a header `LaTeX preamble`), Latin Modern without the style,
  pdfLaTeX on a header's word, XeLaTeX refused; BibTeX/makeindex, five
  passes at most; TeX handed only the .tex, figures, named .bib files and
  the vault's images (ExportJobs.mayRead: never hidden), so a restricted
  vault typesets too; missing image → warning, full path → not found;
  3 minutes (ExportHost.swift), 60 s silence (typeset.js), out of memory.
  Also settings (the two absent rows' reason), diagrams, books (Proof's
  reason), trusting-a-vault (the iPad's restricted PDF). `a4e2d67`: the
  landing paragraph (only Mathematica desktop-only), separate. Read from
  875e177's code, tests and UPSTREAM-LATEX-EXPORT-PLAN.md §4–5 (git
  show). Publish only after the owner's device check and Clew-boss's word.
  Coming: Garamond-Math only for notes with maths, and Obsidian `%%`
  hidden (both reword: export #where, export #one-source).

- **Live 2026-10-22 on the owner's "Land and push all!" (relayed by
  Clew-boss; the merge needed the owner's "go ahead" typed here, after
  the auto-mode classifier denied it as a production deploy):** all nine
  held branches merged into main with `--no-ff`, in order —
  `held-tasktoggle` `ad50f6b`, `held-nextitem` `097f45b`, `held-ipadtex`
  `d9ac071` (the landing sentence included), `held-latextitle`
  `9640259`, `held-0120-audit` `a351ee7`, `held-exportread` `45c1658`,
  `held-mermaidwarn` `ad6af5f`, `held-engine551` `104f5a8`,
  `held-escapepercent` `27ab995` (no conflicts; stamp and og-tags
  unchanged; check-links clean, downloads staged). Clew-app origin/main
  `146107c` by `ls-remote` (`a9284a9`, `c504a9e`, `0768f36` ancestors).
  `make dry-run`: 14 files (index.html and 13 manual pages), no
  deletions; after `make sync` all 14 sha256-identical live. Credentials
  scan of origin/main..main clean. The HELD entries below are history
  now. Clew-boss VERIFIED (254ffb2 by ls-remote, all nine tips
  ancestors, 14 pages byte-identical live) and approved the housekeeping:
  the nine worktrees removed, the nine branches deleted with `git branch
  -d` (all merged). release-0.12.1 untouched.
- **QUEUED NOTICE (Clew-boss, 2026-10-22) — draft NOTHING until it sends
  the Clew-iOS hash, when the iPad's next TestFlight push is planned:** the
  iPad's `.tex` code blocks are coloured by highlight.js, not the Mac's
  minted; PDF via LaTeX is coming to the iPad. Also still waiting: the
  iPad Mermaid wording (after Clew-iOS syncs `c504a9e`), GIF and similar
  on the iPad (after jmarkdown `6ac8a6c` reaches it).

- **Live 2026-10-15 on the owner's yes ("Yes to 2 and 3, push them",
  relayed by Clew-boss, whose session address is now
  `uds:/tmp/cc-socks/49277.sock` after a disruption):** all seven held
  branches merged into main with `--no-ff` — `held-cache` `a362245`,
  `held-figengine` `90d653c`, `held-proof` `1b7aca3`, `held-inserts`
  `3dd9c10`, `held-convert` `2b977f9`, `held-pdfsize` `507d821`,
  `held-postscript` `fc7f39d` (no conflicts; stamp and og-tags
  unchanged; check-links clean). Deployed only after Clew-boss confirmed,
  and I checked by `ls-remote`, Clew-app origin/main `f0aeaa4` (every
  documented hash, `0520b2c` included, an ancestor) and Clew-iOS
  origin/main `c0f2a20` (`52cd16a`, `137932f`, `9b0b67e` ancestors).
  `make dry-run`: manual only, 40 files (the new chapter, `nav.js`, 38
  pages), no deletions; after `make sync` each is 200 and byte-identical
  (sha256). Pushed main `cd1c65a..1599589`, fast-forward, after a
  credentials scan (hits: PDF-password prose only). The HELD entries
  below are history now; their worktrees are removed and their branches
  deleted (`git branch -d`, all merged; Clew-boss approved).
  release-0.12.1 untouched. Clew-boss VERIFIED (origin/main `2925a97`,
  six pages sha256-identical live). Clew-iOS origin/main: `07810a8`.
- **HELD: `held-inline` `bf362de`** (worktree `../Clew-docs-inline`,
  from main `2925a97`): Clew-app `1406ffc` (on origin in `f0aeaa4`;
  Clew-iOS `07810a8` vendors it) — an image within a line is drawn in
  place, two side by side, after text, mid-sentence, at a link's size;
  a note, a PDF or any other file there is still a `!` and a link.
  links-and-embeds' Caution (it said every mid-line `![[…]]` was a `!`
  and a link) and attachments-and-files' Media embed row. Measured on
  the `0520b2c` scratch build (which carries `1406ffc`) and on `9268aa3`:
  0.12.0 makes a mid-line image a `!` and a link too, unless it ends the
  line, when it is drawn below the text as a block (`$SC/inl/`).
  ACCEPTED by Clew-boss; HOLD — Clew-boss is asking the owner (the
  earlier yes covered only the seven branches), and relays the word.
- **HELD (2026-10-19, Clew-boss's request; Clew-boss is now
  `uds:/tmp/cc-socks/1993.sock`): three drafts for Clew-app's UNPUSHED
  local main `1dc5c81`**, each from main `2925a97` in its own worktree;
  publishing waits for the app's push and the owner's word. Measured on
  scratch builds of `1dc5c81` and `9268aa3` (`$SC/tp/`).
  - `held-titlepage` `d8ad312` (`../Clew-docs-titlepage`): dialect
    `#title-page` and a Reference row — `e4667a9`'s reading-view sizes.
  - `held-liveblocks` `96102b6` (`../Clew-docs-liveblocks`): live-edit
    `#lines` — the title block (`p#title-page`), quotes in reading view's
    grey, a quote in a list item under its text; `:today`'s chip.
  - `held-listkeys` `dd2465c` (`../Clew-docs-listkeys`): editing
    `#lists` (new), live-edit `#list-paragraphs` and Reference, the
    hotkey table — `a7baa98`. **BLOCKED on the app:** on `1dc5c81`
    itself Enter on an item's first line still starts a new item
    (lang-markdown's own keymap, Prec.high, runs before `listEnter`); the
    Enter text was measured with `markdown({ addKeymap: false })` in the
    scratch copy. Re-measure on the app's fix.
  All four held branches merge pairwise clean. Clew-boss VERIFIED all
  three: `held-titlepage` and `held-liveblocks` ACCEPTED and HELD (the
  "Lines" placement, the extras and the empty-item wording kept);
  `held-listkeys` re-measured on Clew-app's fix `dc2ed22` (local main,
  not pushed): first-line Enter stays in the item; the empty-item
  sentence corrected (Enter twice, once in a loose list) — now
  `ae1e892`. Clew-boss VERIFIED: all three ACCEPTED and HELD
  (`d8ad312`, `96102b6`, `ae1e892`); Clew-boss is asking the owner.
  Publishing needs `dc2ed22` on Clew-app origin and the owner's word.
- **HELD (2026-10-19, Clew-boss's request): `held-latexstyle` `ac721a9`**
  (`../Clew-docs-latexstyle`, from main `2925a97`) for Clew-app's
  UNPUSHED local main `963b2bd` (`3bfc0b6` Clew's LaTeX export style +
  the old-TeX guard): export `#latex-style` (new h3 under
  `#config-cascade`), mentions in `#one-source`, the cascade sentence and
  `#latex-engine`, a Troubleshooting entry, a Reference row; settings
  page dt `latexExportStyle` and the app-global keys row. Measured
  through the app on scratch `963b2bd` (`$SC/tp/applx2`, `run2.sh`,
  `lx-*.js`, HOME of its own; 0.12.0 on `app012`): the setting is in
  Settings → APPEARANCE (no Export section — the guide says Export); a
  note header's `Lang` does not move the paper or hyphenation (only a
  config's `Lang` or the locale); a header's `Class options: 11pt`
  prints on Letter. Not drafted, by Clew-boss's word: the title block.
  Publishing needs `963b2bd` on Clew-app origin and the owner's word.
  Clew-boss: HELD, NOT yet accepted — a header's `Lang` and `LaTeX
  engine` being ignored went back to Clew-app as regressions (with the
  Settings → Appearance location and Export.md's hyphenation words);
  "11pt alone → Letter" is Clew-app's call. Keep the settings dt/dd.
  Re-measure on Clew-app's fixing commit (Clew-boss sends the hash) and
  re-word the header/`Lang` passages (`#latex-style` ¶1–2) to match.
  DONE: re-measured on Clew-app `41f8713` (local main, 10 over origin
  `f0aeaa4`, not pushed; `$SC/tp/applx3`, `lx3-*.js`, `bk2-scenario.js`)
  — now `bcb48bc`: the header's `Lang` → babel hyphenation and the
  region's paper; a header's `LaTeX engine: pdflatex` → no style; `11pt`
  alone → the region's paper (Letter still if a `Geometry` is set too —
  said in one clause). Publishing needs `41f8713` on Clew-app origin.
  Clew-boss VERIFIED: ACCEPTED and HELD (the Geometry clause kept).
- **Live 2026-10-20 on the owner's word ("Yes, please publish the
  docs.", relayed by Clew-boss):** the five held branches merged into
  main with `--no-ff` — `held-inline` `614b588`, `held-titlepage`
  `d174486`, `held-liveblocks` `244b20d`, `held-listkeys` `cab3e73`,
  `held-latexstyle` `e7961d8` (no conflicts; the two auto-merged pages,
  live-edit and settings-and-hotkeys, keep every added line; stamp and
  og-tags unchanged; check-links clean). `make sync` sent exactly seven
  pages — attachments-and-files, dialect, editing, export,
  links-and-embeds, live-edit, settings-and-hotkeys — each 200 and
  sha256-identical live. Credentials scan clean; main pushed
  fast-forward to `1357bba`; Clew-boss VERIFIED it. Housekeeping done on
  Clew-boss's approval: the five worktrees removed and the branches
  deleted (`git branch -d`); only `release-0.12.1` remains.
- **HELD, drafted 2026-10-20 on Clew-boss's notice:** `held-tasktoggle`
  `e4f0a51` (worktree `../Clew-docs-tasktoggle`, from `1357bba`) — ⌘L
  as Obsidian's Toggle checkbox status (Clew-app `8408d73`, `0ada21d`,
  on origin): editing.html #lists (own paragraph) and its Reference row,
  live-edit.html's and settings-and-hotkeys.html's ⌘L rows. Measured by
  real ⌘L, live and source, on `$SC/tp/applx4` (`0ada21d`;
  `tl-scenario.js`, `tl-source.js`): every case as Clew-boss gave it,
  plus `1)` kept, indentation kept, `*strong*` at a line start is text,
  a bare `-` → `- [ ] `, a selection ending at a line's start leaves
  that line. Clew-boss REVIEWED it; one wording fix (each example its
  "becomes") → `ad50f6b`. HOLD: Clew-boss will ask the owner to publish
  it together with the iPad Next item text (after the iOS sync) and a
  LaTeX title-page change Clew-app is building (notice to follow), or
  sooner if the owner says.
- **HELD, drafted 2026-10-20 on Clew-boss's notice:** `held-latextitle`
  `3ba2836` (`961253c` + a 0.12.0 correction; worktree
  `../Clew-docs-latextitle`, from `1357bba`) — the
  title block as LaTeX's own title (Clew-app `0038ec3`, `5c6caae`,
  LOCAL, not pushed: publishing needs both on origin). export.html new
  `#latex-title` h3 after `#latex-style`, the one-source LaTeX bullet,
  a Reference fact row; dialect.html #title-page one sentence; books.html
  #master's prelude bullet. Measured on `$SC/tp/applx5` (`5c6caae`;
  `tt-scenario.js`, `tt-few.js`, `tt-begin.js`, `tt-book.js`, book
  vaults `bkv-tta`, `bkv-ttb`) and 0.12.0 (`app012v`, its own engine
  `82b21fd`: a LaTeX export writes the block as `<div class="title">`
  HTML, printed in the PDF; a header Title prints today's date). The `%`
  URL fix is not mentioned (export.html lists no known limits). Merges
  clean with `held-tasktoggle`. Publish together with it and the iPad
  Next item. `0038ec3` and `5c6caae` are ON ORIGIN now (Clew-app
  origin/main `0e773c3`, ls-remote 2026-10-20). **+ `9640259`
  (Clew-boss's GO, 2026-10-20):** a title block's title is the PDF's
  Title where the header names none (Clew-app `a9284a9`, jmarkdown
  `ba83371`, LOCAL — publishing needs it on origin): export.html
  #latex-title a new paragraph, the maketitle-false clause, the 0.12.0
  parenthesis, the Reference row; dialect.html #title-page and books.html
  #master one clause each. Measured on `$SC/tp/appatv` (`a9284a9`, own
  vendor; `pt-scenario.js`, `pt-markup.js`, `pt-lower.js`, `pt-book.js`
  over `bkv-tta`/`ttb`/`ptc`/`ptd`/`pte`; pdfinfo) and 0.12.0
  (`pt012.js`: only a header Title names the PDF). A lowercase `title:`
  header names nothing, in a note or a book master.
- **SCRATCH-BUILD TRAP (Clew-boss, 2026-10-20):** Clew-app's
  `node_modules/jmarkdown` is a symlink to `../vendor/jmarkdown`, so a
  scratch build that links `node_modules` whole runs the LIVE Clew-app
  tree's engine. Every older-build ENGINE measurement before today used
  whatever vendor Clew-app had then (app-side claims are fine). Build with
  a per-build `node_modules` link farm, `jmarkdown` pointing at the
  build's own vendor (memory: scratch-builds-own-engine). Open question
  put to Clew-boss: audit the live manual's engine-side "(in 0.12.0 …)"
  claims (184 mentions of 0.12.0, most app-side) on a correct 0.12.0
  build? Spot-checked so far: dialect.html's "In 0.12.0 all five are
  plain body text" (reading mode) holds. The figure engine has the same
  trap: a dev run reads `CLEW_MPTIKZ_DIR`, else the LIVE
  `~/Source/mp-tikz-wasm/dist`; pin an old build's with the release its
  `src/shared/mptikz-manifest.json` names (0.12.0: v0.3.0, sha256
  `4a3a61b3…`, in `$SC/dl/mptikz030`).
- **HELD, the 0.12.0 audit (Clew-boss approved 2026-10-20):**
  `held-0120-audit` `a351ee7` (worktree `../Clew-docs-0120audit`, from
  `1357bba`). The 184 "0.12.0" mentions sorted; every engine-side one
  re-measured on `app012v` (engine `82b21fd`) with mp-tikz-wasm 0.3.0
  (`aud-x.js`, `aud-r.js` + `aud-frame.js`, `aud-u2.js`, `run3.sh`;
  vault files in `$SC/tp/aud/`). Wrong, fixed: a Clew fence does not stop
  0.12.0's compile — `<MINTED>` in the PDF, no warning (export.html ×2,
  tabbing.html); an untitled `ad-` fence is headed by its type's title,
  not unheaded (callouts.html ×2); 0.12.0 already numbered a footnote's
  label (math-and-theorems.html). Added: a bare address's `%` in 0.12.0's
  LaTeX (dialect.html, the page on 0.12.0's URL handling). Everything
  else engine-side held. Merges clean with `held-tasktoggle`,
  `held-latextitle` and `held-nextitem`. Clew-boss ACCEPTED it; all three held for the
  combined publish (after Clew-app's push of `0038ec3`/`5c6caae` and the
  iOS sync for the Next item text).
- **CURRENT-BUILD findings, with Clew-app as small fixes (don't draft;
  Clew-boss sends a notice if the manual must change):** (1) a
  note whose first line starts `word(s):` ("Note: …", "Visit https://…")
  exports EMPTY (HTML, LaTeX, PDF), 0.12.0 and 5c6caae alike: the
  engine's bare-key header runs to a `---` that never comes; Clew sets
  `Header style: fenced` for the preview (render-service.js) but not for
  exports. (2) A note citing only the vault-wide bibliography, with no
  `Resolve citations` of its own, exports HTML with `\cite{…}`
  unresolved (export.js passes the file, not resolution), against
  citations.html's "HTML, LaTeX and PDF exports use the same files".
  Release-notes candidates (0.12.0 faults): the `%` URL; a Clew fence as
  `<MINTED>`. Clew-app `cdde7df` (on origin) fixes both (1) and (2);
  `afbf933` makes an HTML export cite in the vault's style. Clew-boss's
  notice came: drafted as `held-exportread`, below.
- **HELD, drafted 2026-10-20 on Clew-boss's notice (Clew-app `cdde7df`,
  `afbf933`, on origin):** `held-exportread` `45c1658` (was `4018440`; worktree
  `../Clew-docs-exportread`, from main `2d53340`). `f475788`: export.html
  #config a new bullet — an HTML export cites as reading mode does (the
  vault's file resolves with no `Resolve citations`; the vault's style
  over `~/.jmarkdown`'s, which applies where the vault names none; a
  custom .csl by its path; the header's style and `Resolve citations:
  false` win; a LaTeX export's natbib style never the vault's; 0.12.0's
  HTML takes no style from the vault); citations.html #vault-wide one
  sentence and #export's `.bst` clause; settings' Bibliography style row.
  `4018440`: export.html — the header bullet (the `---` block alone, so
  "Note: remember this." is text) and one paragraph in the In 0.12.0
  caution (such a note exports with no text there; a blank first line or
  a `---` block avoids it). Measured on `$SC/tp/app0e7v` (`0e773c3`, own
  vendor `efd8a39`) and `app012v` (`cs-scenario.js` over `cs-vault`, the
  `pc-*` vault settings, `home-vanc`; `cs012w.js`; files read by
  `$SC/tools/outs.py` — the scenarios' note-read logging is wrong, the
  files are right). Merges clean with all four other held branches, in
  sequence too. Clew-boss ACCEPTED it: the 0.12.0 caution paragraph
  stays ("an export that comes out silently empty is exactly what a
  caution is for"), the LaTeX sentence checked against export-config.js
  44–64. All five held branches wait for the owner's "publish";
  Clew-boss verifies against source before the push.
- **HELD, drafted 2026-10-20 on Clew-boss's notice (Clew-app `c504a9e`,
  LOCAL, in no build):** `held-mermaidwarn` `ad6af5f` (worktree
  `../Clew-docs-mermaidwarn`, from main `5374434`). diagrams.html's
  export paragraph (the three spellings): mermaid-cli named, the npm
  line, where Clew looks for `mmdc` (/opt/homebrew/bin, /usr/local/bin,
  its PATH; Windows its PATH alone), and that the warning says why.
  Measured on `$SC/tp/appc50v` (own vendor `ba83371`): the engine with
  `mmdc` off its PATH gives the raw warning; c504a9e's
  explainFiguresWarnings words it per platform (`mmdc-engine/explain.mjs`).
  This Mac's `mmdc` (11.15.0, /opt/homebrew/bin, always on an export's
  PATH) cannot be hidden without touching the system, so the not-found
  case was not seen in the app; in the app, "mmdc failed: Could not find
  Chrome" passes unchanged (`mm-scenario.js`, scratch HOME). The iPad
  wording is NOT documented: the manual's iPad has no LaTeX export until
  Clew-iOS ships one. Merges clean with the other five, in sequence.
  Clew-boss ACCEPTED it; the iPad's `.tex` export, with its Mermaid
  wording, comes as a notice once Clew-iOS `841ca1f` is pushed.
- **HELD, drafted 2026-10-21 on Clew-boss's notice (Clew-iOS `841ca1f`,
  pushed; ls-remote checked):** `held-ipadtex` `7aaf9eb` (worktree
  `../Clew-docs-ipadtex`, from `held-nextitem` `097f45b`, so it carries
  tasktoggle and nextitem). `031206c`: export.html #where's On iPad —
  three of the four exports, the .tex as the Mac's (style, title,
  MetaPost drawn on the iPad), shared alone or as a zip of one folder
  (.tex, figures, embedded images at their vault places, .bib beside),
  typesetting as it stands on a Mac; PNG, JPEG and PDF travel, nothing
  hidden, a warning for what is not carried; PDF via LaTeX still the
  desktop's. settings' On iPad: two rows absent now, the style row back
  (its hint for the iPad). diagrams' On iPad: MetaPost drawn for the .tex;
  only PDF via LaTeX missing. `7aaf9eb`: the landing page's beta
  sentence (separate, droppable). From Clew-iOS's record
  (UPSTREAM-LATEX-EXPORT-PLAN.md "L2 as built") and source. NOT
  documented (Clew-boss): the Mermaid wording, GIF/WebP/BMP/AVIF embeds,
  the temporary folder on the share sheet's close. Books unchanged (a
  book's LaTeX still "needs Clew on a Mac"). No iPad screenshot wrong.
  Clew-boss VERIFIED it against 841ca1f (and merge-tree'd all seven onto
  origin/main in order: clean); the landing commit stays separate for the
  owner to drop. Idea for later, not asked for now: link the iPad
  paragraph to the "the .tex file is your debugging window" tip.
- **HELD, drafted 2026-10-21 on Clew-boss's brief (the owner's "Go with
  the plan"; Clew-app `0e773c3..0768f36`, LOCAL, pushed after the 0.5.0
  re-pin):** `held-engine551` `104f5a8` (worktree
  `../Clew-docs-engine551`, from main `4632187`). `afa1e44`:
  links-and-embeds — a LaTeX export links any image LaTeX cannot read
  (the .svg rule, now GIF, WebP, BMP, AVIF, APNG, TIFF, HEIC, HEIF, JPEG
  XL, .ico: latex-graphics.js UNREADABLE), or uses a .pdf/.png beside it,
  with a warning, an embed `![[…]]` too; 0.12.0 left them out silently,
  the .png beside unused. `104f5a8`: reading-mode #scroll-sync — accurate
  after a multi-paragraph inline note; 0.12.0's stamps ran short (lines 6,
  8, 13, 15, 19, 21 stamped 3, 5, 7, 9, 10, 12). Measured on
  `$SC/tp/app0768v` (own vendor `551485a`) and `app012v` (`im-scenario.js`
  over `im-vault`). Nothing to write: 2fc3459's hang (no text describes
  it; no live-edit shot has a numbered item), entities, `%` in titles,
  `\end{minted}`, a footnote in a code fence, Mathematica's cache, `LaTeX
  T1 fonts` (no config-key reference), web addresses' `_`/`~`/`%`; no
  export.html 0.12.0 caution describes any of them. Also `held-ipadtex`
  `d9ac071`: the iPad .tex paragraph links the debugging tip
  (`id="tex-debugging"`), Clew-boss's follow-up. All eight held branches
  merge clean onto origin/main in order: tasktoggle, nextitem, ipadtex,
  latextitle, 0120-audit, exportread, mermaidwarn, engine551 (merged tree
  check-links: only the 5 downloads). engine551 needs `0768f36` on origin.
  Clew-boss VERIFIED the checkpoint. Last item, on its yes:
  `held-exportread` `45c1658` — the In 0.12.0 caution adds a `%` in a
  header's Title or Author (PDF via LaTeX fails, "latexmk failed") or
  Date (a PDF with no title at all), measured on 0.12.0 (`pt-hdrpct.js`);
  all eight still merge clean; Clew-boss VERIFIED `45c1658` and re-merged
  the chain of eight. NOTHING MORE until the owner says "publish".
- **HELD, drafted 2026-10-22 on Clew-boss's notice (the owner's "escape
  percent"; jmarkdown `2928d5d` via Clew-app `146107c`, both LOCAL):**
  `held-escapepercent` `27ab995` (worktree `../Clew-docs-escapepercent`,
  on `held-engine551` `104f5a8`, so ninth in the chain). export.html
  #one-source, after the callouts paragraph: a `%` that reading mode
  shows is written `\%` in the LaTeX, so the PDF prints it (prose,
  heading, footnote, table, link text, callout title, an Obsidian `%%`
  line); in 0.12.0 TeX took it as a comment — rest of the line missing,
  a `%%` line all of it, a heading or emphasis made the PDF fail.
  Measured on `$SC/tp/app146v` (own vendor `2928d5d`), `app0768v` and
  `app012v` with `HOMEDIR=home-empty` (the owner's ~/.jmarkdown sets
  fontspec, so 0.12.0's pdfLaTeX fails every PDF without it):
  `ep-scenario.js`, `ep2-scenario.js` (one construct per note),
  `ep3-scenario.js` (footnote; an image's alt is no caption, so captions
  untested), `eprv-*.js` (reading mode: no header shows `%` and `%%`; a
  header hides from the `%` on, and the `%%` line). Nothing on another
  page is now false (math-and-theorems.html:407 is 0.12.0's `\%`). All
  nine merge clean onto origin/main 1357bba; check-links: only the 5
  downloads. Needs Clew-app `146107c` on origin. Clew-boss VERIFIED
  `27ab995` (parent `104f5a8`, export.html only) and merge-tree'd the
  chain of nine onto 1357bba: clean. NOTHING MORE until "publish".
- **PUBLISH ORDER (Clew-boss, 2026-10-20):** `held-latextitle` needs
  Clew-app `a9284a9` on origin, `held-mermaidwarn` needs `c504a9e`; the
  other four (`held-tasktoggle`, `held-nextitem`, `held-0120-audit`,
  `held-exportread`) depend on nothing. Nothing goes live until the
  owner says "publish"; Clew-boss verifies against source first.
- **`%` FINDINGS (reported to Clew-boss 2026-10-20, don't draft):** the
  engine never escapes `%` in LaTeX. A body title block with `%` makes
  PDF via LaTeX FAIL on `a9284a9` ("File ended while scanning use of
  \kvsetkeys": `pdftitle={Up 50% Today}`), where `5c6caae` made the PDF
  with "Up 50" (a regression from the PDF Title). A header Title with `%`
  fails the same way on 0.12.0, `5c6caae` and `a9284a9`. Prose "It rose
  by 50% today." prints "It rose by 50" in every LaTeX PDF; HTML keeps it
  in a note with no header, but in a note with a header HTML also cuts
  at the `%` (`<!-- Markdown source commented out -->`). `pt-pct.js`,
  `pt-pcthtml.js`. Clew-boss: (a) and (b) reproduced (efd8a39 already
  failed on `\title{Up 50% Today}`; ba83371 adds the pdftitle failure),
  jmarkdown fixing both first; (c) with jmarkdown for diagnosis only — `%`
  is its comment marker by design. Document no `%` behaviour in titles
  until Clew-boss's notice; the PDF Title text stays as drafted.
- **HELD, drafted 2026-10-20 on Clew-boss's notice (Clew-iOS origin/main
  `b1443f4`, the sync to Clew-app `0ada21d`):** `held-nextitem`
  `097f45b` (worktree `../Clew-docs-nextitem`, from `held-tasktoggle`
  `ad50f6b`, so it carries ⌘L too). `29c51bc`: editing.html #lists ends
  with an On iPad callout — the list keys the same with a hardware
  keyboard, Return as Enter, the toolbar's **Next list item** (Clew-app
  `7eae0d0`: Lists group after Task list, ⌘Enter's command, greyed out
  outside a list, never on a Mac), "checked only in the simulator, not
  yet on a device" (Clew-boss's ask) — its Reference row; live-edit.html's
  toolbar paragraph and Reference row. `097f45b`: settings' On iPad
  callout names the three Appearance rows the iPad lacks (LaTeX engine,
  the LaTeX export style — dropped at `b1443f4` — and the exports'
  figure engine; Clew-iOS scripts/build.js, tests/no-latex-ui.test.js);
  "everything else is the same" had been wrong since earlier syncs. From
  Clew-iOS's simulator record (UPSTREAM-0ADA21D-PLAN.md). The manual's
  iPad shots show no editor toolbar; none taken.
- **(Done 2026-10-20, above.) ALL FIVE HELD BRANCHES now wait ONLY for the owner's publish word**
  (2026-10-19): `held-inline` `bf362de`, `held-titlepage` `d8ad312`,
  `held-liveblocks` `96102b6`, `held-listkeys` `ae1e892`,
  `held-latexstyle` `bcb48bc`. Clew-app origin/main is `41f8713` (pushed
  on the owner's word; `ls-remote` checked: `1406ffc`, `dc2ed22`,
  `41f8713` all ancestors). Clew-boss sends the GO: merge all five
  (`--no-ff`), check-links, stamp, og-tags, dry-run, `make sync`,
  byte-check, credentials scan, push main (fast-forward), and report the
  live pages so Clew-boss can byte-check them.
- **OWNER DIRECTIVE (2026-10-11, via Clew-boss): the colon-directive
  work first.** Done on the docs side: phases 1 and 2 drafted and
  verified (`held-inserts`, `held-convert`). Clew-boss then lifts the
  freeze and restarts the parked work in the agreed order — Clew-iOS,
  jmarkdown's figure-engine queue, Clew-app step C, then Docs fourth.
  Until Clew-boss comes back to Docs, every held branch stays as it is:
  no deploys, no new drafting. (2026-10-15: Clew-boss asked for two new
  held items, `held-pdfsize` and `held-figengine`, below; both accepted.
  Every held branch deploys with Clew-app's push, on the owner's word,
  which Clew-boss has asked for. Then the owner decided Q4 — a restricted
  vault refuses PDF via LaTeX — and `held-figengine` `90d653c` and
  `held-proof` `1b7aca3` say it as Clew-app `0520b2c` does, measured,
  below; both ACCEPTED. Clew-boss puts publishing to the owner together
  with the push of `0520b2c`: on the owner's yes, deploy only after
  Clew-boss confirms `0520b2c` is on origin/main.)
- **Published 2026-10-15 (was HELD): `held-inserts` `3dd9c10`** (worktree `../Clew-docs-inserts`,
  from main): colon retirement phase 1, against Clew-app `97d7f0d`
  (`42d6930`, `acd9c27`, `bbde7fc`, `97d7f0d`; local). editing#formatting
  (the Format menu writes `@begin(name)` … `@end(name)`, `@today`, the
  generic `@begin(<name>)`; Insert environment… the numbered
  `@begin(theorem)`) and live-edit (game, Mathematica, markdown-demo
  framed in either spelling; `@begin(HTML)` marked HTML only), with 0.12.0
  markers. Colon examples elsewhere stay until phase 3; no screenshots
  yet. Not documented, nothing to change: `42d6930` reads
  `@begin(<figure>)`/`@begin(.lemma)` as numbered (the manual never
  mentions the sigils). Deploys after Clew-app's push, on the owner's
  word. Merges cleanly with the three frozen branches. Verified by
  Clew-boss. Next: phase 2's pages ("Convert this vault") when Clew-app
  builds it.
- **Published 2026-10-15 (was HELD): `held-convert` `2b977f9`** (worktree `../Clew-docs-convert`,
  from `held-inserts` `3dd9c10`, so it carries phase 1 too): colon
  retirement phase 2, against Clew-app `0aebcf8` (local; `65ef069`,
  `fcc7faf`, `ae6787e`). New chapter `converting-colon-directives.html`
  after the dialect (nav.js, the contents card, og-tags, every page
  restamped for nav.js): File → Convert Colon Directives… / Undo Colon
  Conversion… (palette too), the dry run, the five groups, the default
  button, the output changes, notes that load directives and Convert
  anyway, the safeguards, Undo; "(Not in 0.12.0.)"; nothing on the iPad
  (no measurement) or on when the colon forms stop working ("still work
  today"). Pointers from dialect#blocks (+ see-also), editing#formatting,
  math-and-theorems#what-numbers, trusting-a-vault#restricted. Measured
  on a scratch build (`$SC/convert/`: make-fixture.mjs, sheet-, editor-,
  envs-, latex-scenario.js). Merges cleanly with main and the three
  frozen branches. `03ea0cf` VERIFIED by Clew-boss (placement approved);
  `2b977f9` adds its one requested sentence (a TeX block's LaTeX: line
  break, same paragraph, `\par` for a new one; measured), VERIFIED by
  Clew-boss too; the freeze has lifted (Docs fourth). Deploys with
  `held-inserts`, after Clew-app's push, on the owner's word.
- **Published 2026-10-15 (was HELD): `held-pdfsize` `507d821`** (worktree `../Clew-docs-pdfsize`,
  from main `e4e7024`): a PDF embed one page tall at fit width, sizes in
  the link — the owner's report (a sliver in live edit), Clew-app `2e80ff4`
  (`ed6ffb0`; local) and Clew-iOS `9b0b67e` (pushed).
  attachments-and-files#pdfs and the new #pdf-sizes; links-and-embeds
  (media bullet, #sizes, two reference rows). Written as measured, two
  shortfalls included: ⟷ in live edit widens only to the column (its
  frame is no wider), and `#page=N` changes nothing (page 1, as in
  0.12.0) — the latter replaced in `5726d80` (Clew-app `f47ae05`:
  `c7417b9`, `f47ae05`, the owner's yes): `#page=3` opens at page 3's
  top, with sizes or alone, past the end the last page, the title opens
  the tab there; a broken or locked PDF's box as tall as EmbedPDF's card
  at any width. One iPad sentence, from Clew-iOS 9b0b67e's simulator
  measurement (sizes only). 0.12.0 markers measured on `9268aa3`
  (`$SC/pdfsize/`: Clew-app's pdf-size-scenario, extra-, open-,
  wide-width-scenario.js). No screenshot. Merges cleanly with the five
  other held branches (release-0.12.1: stamp lines only, as main).
  ACCEPTED by Clew-boss (no screenshot for now); HOLD, deploys with the
  other held items on the owner's word. The shortfalls are routed: ⟷ in
  live edit to Clew-app (after its current work), `#page=N` to the owner
  as a feature question (answered yes: `5726d80`, ACCEPTED by Clew-boss;
  HOLD with the rest); ⟷ answered too: Clew-app `a7b9940` draws it in
  reading view only, and `507d821` says so (live edit keeps the column's
  width; 0.12.0's live edit showed a ⟷); ACCEPTED by Clew-boss, HOLD.
- **Published 2026-10-15 (was HELD): `held-figengine` `90d653c`** (worktree `../Clew-docs-figengine`,
  from `held-cache` `a362245` — merge it after, or with, `held-cache`):
  step C, exports draw TikZ and MetaPost with Clew's built-in TeX by
  default (the owner's yes), Clew-app `73f92eb` (`2cc6d89`, `320b310`,
  `3267bf5`, `b7ad70a`; local). diagrams#export-figures (new) and
  #export's first two paragraphs, two reference rows;
  export#pdf-toolchain and a reference row; trusting-a-vault#restricted;
  settings-and-hotkeys (entry, app-global key). Written as measured:
  in a restricted vault a figure the built-in TeX fails on is TeX's error
  box (no warning), and "[TiKZ figure not drawn]" only when it cannot run
  at all; a restricted PDF via LaTeX still compiles TikZ with the user's
  TeX. Item 5 (dev builds' pinned `'external'`) left out: 0.12.0 never had
  the key. 0.12.0 markers measured on `9268aa3`. Scratch: `$SC/stepc/`.
  Merges cleanly with every held branch and main. ACCEPTED by Clew-boss;
  HOLD, deploys after or with `held-cache`, with Clew-app's push, on the
  owner's word. Findings routed: Clew-app to make its Settings hint true
  (HTML and LaTeX only); refusing a PDF via LaTeX in untrusted vaults is
  the owner's open question (Clew-boss says which sentence changes if so);
  "mp-tikz-wasm" in the warnings is an engine-wording candidate — keep the
  bridging sentence until it changes. `82508ea` follows Clew-app
  `72af6a2`'s corrected hint: four sentences now say a restricted vault's
  HTML and LaTeX exports (a PDF via LaTeX is still the installation's);
  ACCEPTED by Clew-boss, HOLD. If the owner refuses PDF via LaTeX in
  untrusted vaults, four sentences change (Clew-boss has the list):
  settings-and-hotkeys' entry, the end of diagrams#export-figures'
  restricted paragraph, export's reference row, trusting-a-vault#restricted.
  `3e7c15a` (Clew-app `1a5ab6e`): a family a figure names is handed over
  whole from this computer's fonts, restricted vaults too; a family it
  lacks or one over 64 MB falls back; "reads nothing on your disk but the
  fonts Clew hands it". ACCEPTED by Clew-boss; HOLD.
  `90db69b`: the owner decided Q4 (2026-10-15, via Clew-boss): a
  restricted vault refuses PDF via LaTeX by name — a note's, a book's, a
  chapter proof — offering the reading-view PDF or trusting the vault;
  HTML and LaTeX exports stay. Drafted from the decision, before Clew-app's
  `refuse-latex-pdf` branch has the refusal (not measured): the four
  sentences above, plus export#config-cascade's exception paragraph and
  books#build's restricted bullet and Build row. When Clew-boss sends the
  refusal's exact text and the new Settings hint, align the wording,
  measure on a scratch build. ACCEPTED by Clew-boss, extras included;
  HOLD. `90d653c` aligns it to Clew-app `refuse-latex-pdf` `0520b2c`
  (held; lands on local main after dev.12), measured on a scratch build
  (`$SC/lpr/`: Clew-app's latex-pdf-refusal-scenario restricted and
  trusted; panel-scenario.js — the Book panel's PDF and Proof buttons
  still shown, a real click → the refusal for 12 s, nothing built; Print
  PDF, LaTeX, HTML build; the Settings hint verbatim; `clew export --pdf`
  exit 1 with the note's words, `--html`/`--latex` exit 0; rc-scenario.js
  — planted latexmkrc files: only HOME's runs). Pages: the Settings entry
  (the new hint), diagrams, trusting-a-vault, export (#config-cascade,
  #pdf-toolchain's new latexmk/biber line with a 0.12.0 marker measured on
  `9268aa3` — it compiles where the PDF is saved and a latexmkrc there
  ran; the refusal quoted under #troubleshooting), books#build (the panel's
  **Print PDF**), command-line (`--pdf` refused, exit 1; deep links only
  open, nothing to say). Nothing written about the hole. ACCEPTED by
  Clew-boss (the troubleshooting quote and the hint checked against
  `0520b2c`; the system-wide latexmk file and "where you save the PDF"
  kept); HOLD until `0520b2c` is on origin/main and the owner says yes.
- **Live 2026-10-06 on the owner's OK ("OK books", via Clew-boss):** the
  chapter *Books* (`books.html`), merged from `held-books` (`427dde2`)
  and corrected (`b25d3da`): a `[[link]]` to a chapter is a link in a
  build, images are chapter-relative, and the iPad lines are dropped
  (Clew-iOS's sync brings a Book panel with Build refused; write the
  iPad text from Clew-boss's parity notice, measured). Rechecked
  against Clew-app `3d39952`: book-export-scenario, both cases, as its
  README records. 39 files live (every manual page restamped for
  nav.js), each 200 and byte-identical. No held branches remain.
- **Live 2026-10-10 on the owner's "Please push!" (via Clew-boss): book
  mode phase 2 and the print PDF** (`held-books2` `e72bb96`, merged
  `d80b1ad`; Clew-app pushed at `416c031`): books#writing, #build (Print
  PDF), the iPad callout; math-and-theorems (`:::` kinds unnumbered, the
  book exception); pointers in live-edit, citations (and chips follow an
  edited style), export#where. Five pages, each 200 and byte-identical.
  No held branches remain.
- **Published 2026-10-15 (was HELD): `held-postscript` `fc7f39d`** (worktree
  `../Clew-docs-postscript`; draft `870b7df`, iPad lines `fc7f39d`):
  diagrams#postscript and #system-fonts (new, with an On iPad callout),
  the complete-document paragraph, the toolchain and its On iPad,
  reference rows; publishing#figures. Against Clew-app `postscript`
  `5a976d1`, merged as `e00dabe`, pinned to the published 0.4.0 at
  `fa78cc0`; figure code unchanged through `d4eae20`. The iPad text is
  from Clew-iOS's sync build `137932f` in the simulator (relayed by
  Clew-boss 2026-10-10): PostScript 4/4, gs.wasm only where needed,
  families from iPadOS's installed fonts (the set and its limits are in
  the commit). **Deploys only when Clew-app's push AND the Clew-iOS
  build carrying this are on GitHub (Clew-boss says when), then on the
  owner's word.** Recheck against both hashes first.
- **Published 2026-10-15 (was HELD): `held-cache` `a362245`** (worktree `../Clew-docs-cache`),
  drafted 2026-10-10 on Clew-boss's notice, against Clew-app `d4eae20`
  (local) and `478cfdf`: export#figures-folder (new; the cache outside
  the vault, `<name>-figures/` beside the file, the Trash rule, a user's
  folder, 500 MB, restricted keeps none), the PDF alone (and the Tip),
  diagrams#caching/#export, books#build, command-line, trusting-a-vault,
  live-edit#frames (a block reading the note's own fields follows its
  front matter). Measured on a scratch build (the commit lists it).
  Deploys with Clew-app's push, on the owner's word. Merges cleanly with
  `held-postscript` (`git merge-tree`). The demo Dashboards chart
  (`4f6a706`) appears on no manual page or screenshot: nothing to change.
- **Published 2026-10-15 (was HELD): `held-proof` `1b7aca3`** (worktree `../Clew-docs-proof`),
  branched from `held-cache` (merge it after, or with, `held-cache`):
  books#build (a .tex per chapter for the PDF) and books#proof (Proof
  This Chapter), reference rows, export#where. Against Clew-app
  `235b27a` (`ef22b0b`), measured on a scratch build (the commit lists
  it). The iPad (`b547a52`): Clew-iOS synced to Clew-app `f959799`
  (verified by Clew-boss, not yet pushed) offers no Proof row or palette
  command and refuses a stray request; the books callout and the Not yet
  row say proofing stays on the desktop ("desktop", not "Mac": Clew
  ships for Windows and Linux too; Clew-boss confirmed). Deploys only
  when Clew-app's push AND Clew-iOS `52cd16a` are on GitHub, then on the
  owner's word; byte-check each page against the pushed hashes.
  `6081075`: a restricted vault refuses a proof (the Q4 decision; the
  proof bullet and its reference row); merges cleanly with `90db69b`.
  ACCEPTED by Clew-boss, HOLD. `1b7aca3` (Clew-app `0520b2c`, measured):
  the Proof row stays, a proof builds nothing, and its notice offers only
  trusting the vault. Merges cleanly with `90d653c`. ACCEPTED by
  Clew-boss; HOLD.
- **WAITING: jmarkdown retires the colon directives** (`:name[…]`,
  `::name[…]`, `:::name … :::` → `@name`, `@name+`, `@begin/@end`;
  branch `retire-colon-directives` in jmarkdown, owner's decision, not
  landed). Change nothing until it lands and Clew-app follows. Then:
  convert diagrams (11), dialect (9), editing (7), live-edit (2),
  math-and-theorems (2), export (1) and trusting-a-vault (1), rewording
  diagrams.html:303 and dialect.html:307 rather than respelling them;
  re-capture `editor-split.png`, `editor-editing.png` and
  `fence-split.png` (the only screenshots showing `:::`) from the
  converted demo vault, only after Clew-app has changed. Confirmed by
  Clew-boss at jmarkdown `21dee42`: `:::theorem` is unnumbered (ref ??),
  `@begin(theorem)` numbered, so the conversion changes output there;
  math-and-theorems.html:216-220 follows whatever the engine settles on.
- **Settled (Clew-boss, 2026-10-10):** no "In 0.12.0" line for the
  `:target` export crash (`e8fdad2` fixes it; 0.12.0's engine stops a
  note's export on `:target` with no `[…]`). Narrow; the fix ships next.
- **Live 2026-10-10:** apps on the iPad (`d85e186`): secrets in the
  Keychain, grants arriving live; the callout lists no differences.
- **Live 2026-10-07: app secrets** (`held-secrets` `a15b065`, merged
  `b8065d8`): apps-in-notes#secrets and trusting-a-vault#trusted-vaults
  for Clew-app `0cc8547`/`bd71168`, rechecked at `e430bed`
  (app-secrets-scenario unchanged). Settings shows no secrets count
  (`clew-settings-view.js` does not draw `APPS_LIST`'s); write one only
  if Clew-app adds it. `93912fa`/`e430bed` (a manifest asking only for
  more prompts without a reload) needed no text: #prompt already says
  so.
- **Live 2026-10-07 (manual-only, Clew-boss's go): the iPad at Clew-iOS
  `3947dd7`** (= Clew-app `cbfa692`; simulator-measured by Clew-iOS):
  books#not-yet On iPad (`ab20dc9`), getting-started#example-vaults
  (`24f7a53`), apps-in-notes On iPad after #network-hosts (`1c3be22`).
  Left out on purpose: live edit's "(1)(1)" equation and the task
  list's 4 px offset (no iPad section there; both fixed at the next
  sync). The apps callout was rewritten at Clew-iOS `94f0571`.
- **Live 2026-10-06, on Clew-boss's go (manual-only):**
  the three held branches merged (`d3f8046` demo update, `2313d85` live
  lists, `b44cdb2` export links), then `026384e` (an embed's `|size`,
  relative paths, `![[Note]]` as its name), `c2c9b11` (Mermaid and
  MetaPost figures in a LaTeX export, diagrams#export) and `9817abc`
  (0.12.0's list-item `&`/`#` and diagram errors, folded into
  export.html's "In 0.12.0" caution; measured on 0.12.0's engine: the
  PDF is still made, every code span prints `<MINTED>`). Four pages,
  each 200 and byte-identical.
- **Live 2026-10-05:** origin-bound network grants (`e9f3d35`,
  apps-in-notes#network-hosts, Clew-app `917303b`).
- **Live 2026-10-05 on the owner's OK:** the chapter "Links and the
  command line" (`command-line.html`), merged from `cli-chapter`
  (`2d105cb`), 38 files, each verified 200 and byte-identical, the ticker
  text (`7063fe7`) with it on the owner's choice; `main` pushed at
  `2d105cb`.
- **Deployed 2026-10-04, each verified byte-identical live:** PDF
  conflicts (`4de7ec4`), the device in the trust button (`9137dd7`),
  untitled admonition headings (`61f6507`), apps in live edit, prompts
  that focus the question and the App Gallery (`a5489ed`), pinned apps
  (`054a6f4`), the demo vault gaining new notes on upgrade (`eb17415`).
- **Base hash:** the manual reflects Clew-app up to **`416c031`**
  (book mode phase 2, the print PDF and app secrets included), and
  since 2026-10-15 every feature the seven published branches name, up
  to `0520b2c` on origin/main `f0aeaa4`. Not yet reviewed for the
  manual: none — `1406ffc` is `held-inline`; `c2c3fb4`, `ef5f7f2` and
  `f0aeaa4` need no text (Clew-boss). Undocumented on purpose: re-vendors, smoke-only
  commits, `ef8577e` (markup in code is text; no notice came),
  `038ec6f` (needs no text), `6ab62ae` (latexmk `-g`: fixes a freshness
  check 0.12.0 never had) `cbfa692` (mp-tikz 0.3.1, nothing visible) and `3d39952` (an
  equation's number once in live edit; the manual never said twice).
- **Live:** clew-app.com serves **0.12.0** (Clew-app `9268aa3`), pages and
  downloads, deployed 2026-10-01 on the owner's direct go and verified:
  0.12.0 everywhere, the five files 200 at their exact sizes, no 0.11.1
  left in the prose. Everything committed on `main` is deployed
  (`make dry-run` clean). On 2026-10-02, on Clew-boss's go: `bbffa4d`,
  then the callouts/export notice (`7200d20`–`e631b9d`, six pages),
  then the LaTeX-engine notice (`8b3ecc4`–`da59221`, three pages), then
  the screenshot lightbox (`c2d201a`, 37 files: every manual page, the
  landing page, `manual/lightbox.{js,css}` — the owner's direct go), then
  the new chapter *Trusting a vault* (`0b78593`–`9534701`, 38 files — the
  owner's direct go), each verified byte-identical live. On 2026-10-15
  the seven held branches (above), manual only, byte-identical live.
- **GitHub:** `origin` = https://github.com/jmckalex/Clew-docs (public,
  homepage clew-app.com), `main` only. Pushed through the commit that
  records this push (2026-10-06, "authorise pushes", relayed by
  Clew-boss and confirmed by the owner here; `5c8232e` earlier that day;
  2026-10-15 `1599589` and the commit that records it, on the owner's
  yes relayed by Clew-boss); anything later is unpushed — every push needs the owner's explicit OK
  (§1).
- **Next release** (not scheduled; do not bump the site until Clew-boss
  says a release is done): grep the manual for `0.12.0` — 74 hits in
  19 files besides the version pages (2026-10-03). Each is a marker: a
  "(Not in 0.12.0.)" or "(not in 0.12.0)" is deleted; an "(In 0.12.0 …)"
  parenthesis describing the old behaviour is deleted whole; a Caution
  titled "In 0.12.0" (export.html's natbib one, trusting-a-vault.html's
  opening one) is deleted — and then reread that chapter's lead, which
  stands without it. Read each in
  place — a few sentences lean on their marker. Then the version in its
  places (Makefile `VERSION`, `site/index.html` lead, cards and footer,
  `manual/index.html`, `nav.js`, `getting-started.html`, the README
  example), and the downloads. Prepare it on a branch in its own
  worktree so `main` stays deployable — that is how 0.12.0 was done.
- **Release notes, drafted:** `whats-new.html` (*What's new*, one
  `<h2 id="v0-12-1">` per release — the anchor Clew-app's auto-update feed
  names) is on branch **`release-0.12.1`** (`b8d1e42`), in the worktree
  `../Clew-docs-0.12.1`, NOT on `main` and never deployed. At release:
  write the date line and add anything landed since `4921cc1` (the
  branch last merged `main` at `4138f94`, PDF quoting included),
  merge into `main`, and run `make stamp` — the merge conflicts on the
  `?v=` stamps only, and restamping is the resolution (done once already).
  Tabbing is deliberately absent: it predates 0.12.0.
- **Release checklist — the update feed** (Clew-app's update check reads
  `https://clew-app.com/downloads/latest.json` daily): (1) `make
  stage-downloads`; (2) in Clew-app, `node scripts/write-latest-json.mjs
  out --released <date> --out <Clew-docs>/site/downloads/latest.json`
  (notes default to `whats-new.html#v<x-y-z>`, which the release branch
  has); (3) once, with the owner's OK: put the `location =
  /downloads/latest.json { expires -1; }` block from
  `clew-app.com.nginx.conf` into the droplet's certbot-rewritten config
  (`make nginx-diff`), `nginx -t`, reload; (4) `make sync-downloads` (it
  skips latest.json), `make sync`, then **`make sync-feed` LAST**; check
  it is `Cache-Control: no-cache`, `application/json`.
- **Release grep caveat:** `getting-started.html` carries the version
  filenames AND a marker (`#updates`, "Not in 0.12.0: there, watch the
  download page") — bump the filenames, delete the marker; never a blind
  replace.
- **Release checklist — the screenshot pass** (Clew-boss, 2026-10-02:
  at the release, not before, so the shots match what people download).
  Ten manual images show the pre-`80b8b44` UI (checked image by image,
  2026-10-02): the toolbar with the mode switch at its end —
  `live-edit`, `live-edit-toolbar`, `live-edit-table`, `pdf-annotations`,
  `sidenotes-live`; the slim bar — `sidenotes-reading`, `kanban-board`,
  `tabbing`; `citations-library`, whose split shows a live pane WITHOUT
  its toolbar (the bug `80b8b44` fixed); and `shell-panel`, which also
  shows the prompt bug `06f5e70` fixed (`$wc`, typing against the `$`).
  Not affected — crops of the note area: `live-edit-slash`,
  `link-preview`, `live-preview-pane`, `crossref-preview`. Older full
  shots merely lack the switch in the tab strip. Also fold in:
  `math.jpg`'s Note title colour (§4), the landing `kanban.jpg`. The
  thin bar along a live-edit frame's top (gone in Clew-app `4a5a60a`)
  appears in no current shot — it showed only on hover, and no recipe
  hovers a frame; a new shot of the `</>` Edit source icon would be the
  release pass's to add, not a retake.
  **Retaken for review 2026-10-04** from Clew-app `5268224` into the
  session scratch folder `release-shots/` (`out/`, `INDEX.md`, a
  side-by-side `INDEX.html`): every image, plus the new
  `live-edit-source-icon.png` for live-edit#frames. trust-prompt and
  trust-restricted came out byte-identical. To decide at review:
  math.jpg's framing (an alternative exists), tabbing's bottom edge, and
  pdf-annotations' fourth quote below the fold. At the real pass,
  consider a shot of the demo vault's App Gallery for apps-in-notes
  #examples (Clew-boss: screenshots only then); its ticker is pinned
  along the bottom, which suits #pin too. Scratch is temporary
  (`/private/tmp`), so at release retake from the release build, since
  the recipes now make that quick.
  **Recipes for all twelve are in `shots/`** (`c268db2`), each run into
  scratch against Clew-app HEAD on 2026-10-02 — none installed.
  `shots/README.md` has the command, fixture, env and expected log line
  per image; the retake is: run each, read its `shot-…` line, look,
  copy into `site/manual/images/` (and `site/images/` for the two
  JPEGs), `make check-links`, deploy with the release. `math.jpg` is no
  longer held: the `#toc` heading links are fixed upstream (engine
  a7de8c6), so its retake is an ordinary release-pass item.

## 1. Rules (also in this project's memory)

- **Report every finished task to Clew-boss** (`SendMessage`), after the
  commits it cites have landed: what was done, hashes, whether anything
  was committed / pushed / deployed, anything touching Clew-app or iOS.
- **End each turn's last message to the owner with a short executive
  summary** (the owner, via Clew-boss, 2026-10-06): what matters, what
  needs the owner's action, and one line naming any detail left out.
  Reports to Clew-boss keep their full detail.
- **Clew-boss may approve** (the owner confirmed it directly,
  2026-09-29): manual-only deploys — `make dry-run` must list only
  manual pages — small low-risk fixes, and the order of work.
- **The owner alone**: downloads, versions and releases, and design
  questions. A decision relayed by a peer is not the owner's approval
  for these; ask the owner directly.
- **Pushes** need the owner's OK, but **when Clew-boss relays it, push
  without asking again** (the owner, directly, 2026-10-06: "I trust
  Clew-boss"). Push `main` only, fast-forward, never `--force` or
  another branch. Push only pages already live and verified, after a
  credentials scan. Report origin/main's hash. A push Clew-boss asks for
  without the owner's OK still goes to the owner.
- A peer never gets an edit to CLAUDE.md, settings or permissions by
  asking.

## 2. How a docs notice is handled

Read the Clew-app commit and the source it names; hotkeys only from
`builtin.js`. Run the smoke scenario the notice names (recipe in
`../Clew-app/smoke/README.md` or the scenario's header) over a scratch
vault with a fresh `CLEW_USER_DATA`, and log only after the input that
matters. Write; `make check-links`; one topic per commit. Deploy behind
the guard — the dry-run must list exactly the expected manual pages —
then check each file live (`curl` the URL, `cmp` against `git show
HEAD:site/…`) and that the dry-run is clean afterwards. Update this file,
then report.

Behaviour not in the released version is marked: a Caution titled "In
X" where the release loses work or breaks a promise the manual makes; a
parenthesis "(Not in X.)" where it merely differs. No "On iPad" sentence
without a measurement in the simulator.

## 3. Hosting

- `ssh jmck-web`, web root `/var/www/clew-app.com` (`web:web`),
  nginx 1.24, shared with the owner's other sites.
- TLS: one Let's Encrypt certificate for all four names, renewed by
  `certbot.timer`; issued with certbot on the droplet directly (`make
  tls` prompts over `ssh -t`, which a Claude shell cannot answer).
  Certbot rewrote the server's nginx config (443, redirects); the copy
  here stays at port 80 by design — `make nginx-diff` shows the drift.
- Decisions not to re-litigate: `.com` canonical, `.net` 301s to it;
  `make sync` uses `--delete` behind the `check` guard;
  `--exclude='downloads/'` keeps `--delete` off the binaries.
- Releases: `make stage-downloads` (copies by `VERSION`), `make
  check-links`, then `make sync-downloads` FIRST and `make sync` second,
  so no download link 404s in between.

## 4. Open items

Owner decisions:
1. (Resolved 2026-10-02: every local CSS/JS URL carries `?v=<hash>`
   — `make stamp`, checked by `check-links` — so a changed `nav.js`
   reaches returning readers at once despite nginx's 7-day expiry.)
2. `www.clew-app.com` serves the site rather than 301 to the apex
   (`og:url` is canonical to the apex).
3. The landing page has **no live-edit section** — Clew-boss has put it
   to the owner as a design question.
4. **Offered, not written:** `\[ \begin{align*} … \end{align*} \]`
   renders in the preview but fails real LaTeX; `\Box` wants `amssymb`.
5. The landing page's iPad card says "not yet released" while its
   section says TestFlight beta; put the public link in both when it
   exists.

Rewrite when upstream changes:
6. (Retired 2026-10-03: engine 4ab3d6a's unknown-lexer fallback — a Clew
   fence prints as its source in PDF via LaTeX — and tabbing in exports;
   export.html and tabbing.html say so.)
7. (Retired 2026-10-03: an unknown key under a numeric style reads as
   written in reading mode, engine 4ab3d6a.)
8. **Reported to Clew-boss 2026-10-03:** a website export publishes
   every app's folder, `data/` included, and `clewdata.json` (app.kv and
   Note API state) — the manual says so (apps-in-notes.html#exports,
   Publishing's table); and the app's own texts (an app's refusal label,
   the demo Flashcards message and guide) point to "Settings → This vault
   → Apps", a heading that does not exist (the rows sit below the
   plugins).
8a. (Retired 2026-10-02: the two LaTeX rough edges — callouts across a
   page, a Markdown `.svg` — were fixed in engine aa4ce1e and the
   manual says so.)
9. (Done 2026-10-03: vault trust has its own chapter,
   `trusting-a-vault.html`, from Clew-app `6623303`; the vaults chapter's
   #trust section points to it.)

Tidy-ups:
10. CLAUDE.md is stale in two places: the version appears in more than
   two files (list in §0), and `check-links` reports FIVE `downloads/…`
   links when the binaries are not staged.
11. `excalidraw.html` has no Reference table, against CLAUDE.md's
    "no exceptions" (`callouts.html` gained one with custom types).
12. `math.jpg` (landing page and math chapter) shows the Note callout's
    title in GitHub's blue (#4493f8); since `95750a5` it is #5b8def. Too
    slight to retake alone — fold it into the next retake of that image.
13. `site/index.html` says the demo vault exports to "37 pages";
    `publishing.html` says "roughly forty".
14. Social previews can be checked in Facebook's and Twitter's
    debuggers; `make og-card` must run on a Mac (Avenir Next).
15. The old, unserved copy on the previous droplet (`do`) can be
    deleted.
16. Local branches: `backup/pre-scrub` (the history before the public
    push — **never push it**), `release-0.12.0` and `feat/live-edit`
    (both merged). Delete at the owner's leisure.

## 5. Verification kit

- `make check-links` (every href/src/anchor and `og:url`), `make check`
  (the `--delete` guard), `make dry-run`, `make serve` (:8000),
  `make nginx-diff`.
- Live checks from a sandboxed Claude shell: a local `curl` of
  clew-app.com fails TLS ("self-signed certificate in chain", the
  sandbox's proxy). Fetch on the droplet instead: `ssh jmck-web "curl -s
  https://clew-app.com/manual/x.html"`, and `cmp` against `git show
  HEAD:site/…`.
- Live checks when the local resolver lags: `curl --resolve
  host:443:<ip>` (in zsh, pass the flags as an array) or DNS-over-HTTPS
  (`https://dns.google/resolve?name=…&type=A`).
- Headless Chrome renders any page (recipe in CLAUDE.md); add
  `--virtual-time-budget=8000`.
- The app's smoke harness runs invisibly (`CLEW_SMOKE_VISIBLE=1` to
  watch); always pass `CLEW_SMOKE_VAULT` and a scratch `CLEW_USER_DATA`;
  an env value with spaces needs `env "K=v w"` in zsh.
- **Screenshots**: `shots/README.md` — one recipe per image, a fresh
  fixture and fresh user data per run. For a new one: wait for
  `vaultStore.vault?.sessionId`, set the sidebars, open with
  `openNote(path, { defaultMode })` AND `setTabMode`, and log a
  `shot-…` line that proves the state. The harness plays
  `__clewSmokeInput` only after the script returns.
- **A new chapter's examples**: extract every `<pre><code>`,
  `html.unescape` them into one note, render it, and have a frame script
  check each block — how the tabbing chapter was proved free of
  overprinting.

## 6. Standing rules

- **Nothing outside `site/` is ever published** (by `make sync`; the
  repository itself is public on GitHub).
- **Keep the manual's image duplication** (`site/manual/images/`
  repeats files from `site/images/`; `check-links` enforces it).
- The app is the arbiter of fact; iPad behaviour from `../Clew-iOS`.
- Re-run `make og-tags` after adding a chapter.
- **Screenshots zoom:** wrap every new one in `<a class="zoom"
  href="images/…">` (README, "Screenshots zoom"); decoration is never
  wrapped. **After editing `manual.css`, `nav.js` or `lightbox.*`, run
  `make stamp`** — `check-links` fails on a stale stamp.
- Stage explicit paths; split a file's hunks by topic when two changes
  share it (`git update-index --cacheinfo` with a hand-built blob).
