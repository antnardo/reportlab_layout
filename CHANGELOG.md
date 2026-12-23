# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/).

## [1.16.3] — 2026-12-23

### Fixed

- **A list whose first item is taller than the page no longer loses its text.**
  The list was laid down whole, off the page: the end of that item, were it a
  mere paragraph longer than a page, and all the items after it were lost, in
  `draw`, `draw_markdown` and `draw_columns`. The list now gives way to its
  items, and each splits or overflows on its own.
- A quotation or a `box` inside a list item keeps what follows a block taller
  than the page, as it does elsewhere since 1.16.2.

## [1.16.2] — 2026-12-23

### Fixed

- **Nothing is lost after a block taller than the page in a Markdown quotation
  or `box`.** An image or a formula no page could hold took the whole block off
  the page with it, all the text after it included. It now overflows alone, at
  the top of a page, as it does outside a quotation, and the text after it
  carries on, on the next page or in the next column. The warning names the
  image rather than the quotation around it.

## [1.16.1] — 2026-12-23

### Fixed

- **A long Markdown quotation or `box` no longer takes a time that grows as the
  square of its length.** Each new page measured again all that was left of the
  block; a block is now measured once, and what a split leaves for the next page
  keeps its measures. 50,000 characters of one-letter quoted paragraphs, 199
  pages, go from 13 s to 1 s. The pages come out the same.

## [1.16.0] — 2026-11-28

### Changed

- **An empty last page is written.** `save` used to hand reportlab a last page
  with nothing drawn on it, and reportlab drops such a page: a `new_page` after
  the last drawing silently counted for nothing, and a document of `n` blank
  pages came out with `n - 1`. Every page opened is now in the PDF. Code that
  called `new_page` after its last sheet to finish it gets a blank page more:
  leave that call out, `save` draws the header and footer of the last page.

## [1.15.0] — 2026-11-15

### Added

- `PaintedFlowable.place(flowable, x, y, width)`: a flowable inside a painted
  one — a paragraph beside a label — wrapped, drawn, its box returned, without
  reaching for the canvas.

### Changed

- `to_color` is typed by overloads: given anything but `None`, a type checker
  knows it returns a `Color`, and a colour constant needs no `assert`.

## [1.14.0] — 2026-11-15

### Added

- **`angle=` on `draw`** — and so on `draw_paragraph`, `draw_image` and every
  method laying a flowable: the element turns about its middle, degrees
  counterclockwise. The box and the anchors are the upright rectangle around
  what is seen; a quarter turn wraps the element in the height. A turned
  element moves to a new page whole rather than split.
- **`PaintedFlowable`**: a flowable of your own, drawn in `paint` with
  `self.text`, `self.shapes` and `self.image` — the painters of a page, in the
  flowable's coordinates — rather than with the bare canvas.
- **reportlab's names the package's signatures use**: `ParagraphStyle`,
  `StyleSheet1`, `Color`, `Flowable`, `Drawing`, and `mm`, `cm`, `inch` for
  `unit=`. They are reportlab's own objects; no other name comes through.

## [1.13.0] — 2026-11-15

### Added

- **The lines of a text**: `split_lines(text, style, width, scale)` and
  `TextMetrics.lines(text, width)`, for the box drawn around a text before the
  text. A line breaks where a `Paragraph` breaks, never at a no-break space,
  which stays as it was; a blank line stays too. reportlab's `simpleSplit` breaks
  at both and gives back ordinary spaces.
- `TextMetrics.of_font(name, size)`, for code that keeps a font apart from its
  size: measuring no longer needs a style made for the purpose.
- **QR codes**: `qr_drawing(payload, side, level=, border=, version=, color=)`
  returns a `Drawing` `side` points square, quiet zone included, at level `H` by
  default; `qr_matrix` gives the modules of the same code, for a program that
  compares a scan with what it printed. The modules are one path, filled once.
  `QR_LEVELS` holds the four levels.

### Fixed

- `to_color` reads `"#rrggbbaa"` with its opacity and spells out `"#rgb"` and
  `"#rgba"`, as CSS does; reportlab's `HexColor` read all three as some other
  colour, silently. A malformed one raises `ValueError`.
- A font file without a cap height of its own is reported once, not once per
  face of its family.

## [1.12.0] — 2026-10-31

### Added

- **Classes in Markdown**: `::: center` … `:::` around blocks, `[a word]{.red}`
  inside a line — the fenced blocks and bracketed spans Pandoc,
  markdown-it-container and markdown-it-attrs share. Fourteen come defined, in
  `MARKDOWN_CLASSES`: `left`, `center`, `right`, `justify`; `gray`, `red`,
  `green`, `blue`; `small`, `large`; `underline`, `mark`; `box`, a frame that
  splits with its block across pages; `newpage`. `{color=…}` sets a colour once.
  `MarkdownStyles(classes=…)` maps names of your own to a `MarkdownClass`, and
  `box_padding` sets the inside of a frame. Classes nest and add up; an
  alignment acts on paragraphs, headings, images and formulas, not on lists,
  tables and code; a name the classes do not hold is reported and ignored.

### Changed

- A displayed image or formula follows the alignment of its style — centred
  still with the `Display` style of `make_stylesheet`, and with the fallback.

## [1.11.1] — 2026-10-22

### Fixed

- **The `texformules` extra brings pypdf.** `TexFormulas` hands over its
  formulas as one-page PDFs, which only pypdf reads; with
  `reportlab_layout[markdown,texformules]` alone, the first formula raised
  `ImportError`, asking for the `pdf` extra.

## [1.11.0] — 2026-10-21

### Added

- **`PDFMaker.draw_markdown(text, formulas=…)`**, with markdown-it-py and
  mdit-py-plugins as the optional `markdown` extra: a Markdown text set from
  the cursor over as many pages as it takes — headings kept with what follows,
  paragraphs, bold, italic, strikethrough, links, inline code and code blocks,
  nested lists, quotations, tables with their heading repeated, images, rules —
  read in CommonMark with tables and `dollarmath`, as a site built on
  markdown-it reads it. Each element takes a style of the sheet, set by
  `MarkdownStyles`; `make_stylesheet` adds `Quote`, `List Item`, `Table Cell`,
  `Table Header` and `Display`. `markdown_flowables` gives the flowables, for
  a frame or columns.
- **Formulas by a composer**: the package typesets none, and depends on no
  TeX. `formulas=` takes any callable that receives the text's distinct
  formulas at once, as `MathFragment`, and returns for each a file — a
  one-page PDF, laid down as vector drawing, or an image — and its box
  (`TypesetMath`). `$…$` sits on the baseline, `$$…$$` is centred on its own
  line, `$$…$$ (1)` with its label flush right; each is scaled to its line's
  type size. A formula refused, or an image not found, is written as text,
  logged and kept in `doc.markdown_problems`.
- `reportlab_layout.texmath.TexFormulas`, a composer built on texformules,
  with latexdetok to explain a refusal: the optional `texformules` extra,
  Python 3.13 and later. A formula left open is refused before it reaches
  LaTeX, where it would swallow the rest of the batch.
- `examples/markdown.py`: a worked solution in Markdown, typeset by LaTeX.
- **Taking elements out of a page**, with the `pdf` extra. `pdf_elements`
  lists what a page draws, glyph by glyph — each with its box, origin,
  Unicode text, font and size — and every image, painted path and shading.
  `draw_pdf_page(..., keep=…)` leaves out what the predicate refuses, and
  `redact_pdf(source, output, keep)` does it for a whole PDF, into a new one.
  A glyph goes alone, the others keeping their place; the page is otherwise
  drawn as it was. Only the resources still used are copied, marked content
  loses its `ActualText` and `Alt`, and nothing of the source's catalogue
  comes along; a font that cannot be measured is refused rather than guessed.
  Asked for by bpaye, to anonymise payslips.

## [1.10.0] — 2026-10-09

### Added

- **PDF pages as vector drawing**, with pypdf as the optional `pdf` extra:
  `pdf_page` reads a page, `draw_pdf_page` lays it down on any canvas (and
  `PDFMaker.draw_pdf_page` on the document's), `inline_pdf` writes the tag that
  sets it on the baseline inside an `InlineParagraph`, with `inline_image`'s
  semantics. The page becomes a form XObject; its fonts and other resources
  are copied object by object, and an object whose content the document
  already holds is not written again — the fonts many formulas share are
  written once. Thirty-nine sheets of a hundred real formulas weigh 407 kB,
  against 1,087 kB with the formulas as 600 dpi PNGs.

- `examples/annotations.py`: a marked copy whose score, ticks, comment,
  highlight and sketch are annotations.

### Changed

- The documentation no longer says that every reader lets its user move an
  annotation: that takes a reader with an annotation editor. DOC.md lists what
  the readers make of one — Acrobat, pdf.js, PDFKit, pdfium, poppler, MuPDF
  and Ghostscript all show it as drawn; Acrobat, Preview and Firefox let their
  user move and delete it.

### Fixed

- **A see-through colour drawn inside `PDFMaker.annotation` came out opaque**,
  and hid what lay beneath — in poppler, Ghostscript, MuPDF, pdfium and PDFKit
  alike. reportlab declares only the fonts, images and nested forms a form
  uses, and leaves out its graphics states, shadings and spot colour spaces;
  the block now declares them all.

## [1.9.0] — 2026-10-09

### Added

- **`PDFMaker.annotation(x, y, width, height, contents=..., author=...)`**, a
  block whose drawing becomes a PDF annotation: every reader shows it exactly
  as drawn, prints it with the page, and lets its user drag it aside or delete
  it. The drawing travels as the annotation's appearance stream, a form
  XObject, so no reader redraws it from a font of its own; it is clipped to the
  annotation's rectangle. `contents` is the text a reader lists in its comments
  panel, `author` the name beside it. reportlab drops the annotations of a page
  still blank when a form ends, and never writes a page left with nothing but
  annotations; an empty `q`/`Q` pair is drawn first so that neither happens. A
  page break or a `save()` inside the block, or a nested block, raises
  `RuntimeError`: reportlab would otherwise lose what the page held.

## [1.8.0] — 2026-10-04

### Changed

- **Images and page streams are written in binary, no longer in ASCII85.**
  reportlab encodes them in ASCII85 by default, which keeps a PDF to 7-bit text
  at the cost of a quarter more bytes — and no transport in use today needs
  that; a mail attachment is base64-encoded by the mail itself. Measured on a
  page scanned as a JPEG, ASCII85 adds 24.8 %: every PDF built by `PDFMaker` now
  comes out about a fifth smaller, and stays valid. `ascii85=True` gives
  reportlab's encoding back.

  reportlab has no per-document setting, only the process-wide
  `rl_config.useA85`, read when each image is drawn and when each page is
  written. So a document holds it off from construction to the end of `save()`,
  or of a `with` block even when it fails, or until it is dropped. Several
  documents open at once keep it off until the last is done, then give back the
  value it had. Two consequences: while a document is open, any other PDF built
  in the same process comes out binary too, valid and smaller; and
  `ascii85=True` leaves the switch alone rather than forcing it on, so it gets
  ASCII85 only when no other document is open.

  The output bytes change for every document. Anything that compares PDFs byte
  for byte needs new references, or `ascii85=True`.

## [1.7.0] — 2026-09-30

### Added

- **`dash` on every shape**, with `dash_phase`: `draw_rect(..., dash=(4, 3))`
  dashes an outline 4 pt on, 3 pt off. The pattern repeats for as long as the
  outline runs, the phase starts it part-way through so that two dashed lines
  need not line up, and an empty pattern goes back to solid. Left at `None` the
  canvas setting stands.
- **`line_cap` on `draw_line` and `draw_polygon`**, beside the `line_join` that
  was already there: 0 butt, 1 round, 2 square. It finishes the ends of an open
  path, which a closed shape has none of. A round cap is what a freehand stroke,
  a highlighter or a hand-drawn tick wants. Rounding or squaring extends the
  stroke half its width past each end, which the `Box` returned does not count.
- **`outline` on `draw_string`**, a faux bold for a family with no bold face:
  `outline=0.4` strokes the glyphs as well as filling them, 0.4 pt wide. The
  stroke takes the text's own colour, so the glyphs thicken rather than gain an
  outline of another colour. Measured on the rendered ink, 0.6 pt lays 38 % more
  of it. A real bold face beats this whenever there is one: a drawn bold
  thickens every stroke equally, where a designed one does not.
- **An image needs no file.** Raw bytes, an open binary file and a Pillow image
  go everywhere a path goes — the new `ImageLike`. Transparency survives, which
  is what a stamp tinted on a transparent ground needs. A Pillow image is
  encoded to PNG on the way, lossless and carrying the alpha; bytes are passed
  on untouched, so a page already recompressed as JPEG is not re-encoded; a file
  stays a path, which lets reportlab inline a JPEG as it stands. `ImageSpec`
  gained a `data` field and its `path` may now be `None`. Each draw hands
  reportlab a fresh buffer, so one spec draws many times.

### Changed

- `inline_image` raises `ValueError` for an image held in memory, naming the
  reason: a paragraph's `<img/>` tag takes a file name. It is the one place a
  file is still required.

## [1.6.0] — 2026-09-27

### Added

- **`canvasmaker` for `PDFMaker`**, as `SimpleDocTemplate.build` takes one:
  `PDFMaker(path, canvasmaker=NumberedCanvas)` numbers the pages "x of y". The
  document used to build its own canvas, so that `NumberedCanvas` only served
  platypus templates.
- `NumberedCanvas.folio_inset`, the distance of the folio from the bottom-right
  corner of the page, whatever its size.
- `repeat_rows` on `make_table` and `draw_table`: the heading rows, repeated at
  the top of every part of a table split across pages.
- **A warning for an element laid off the page.** reportlab draws past the edge
  of the page without a word, and a viewer shows nothing of it: a table of 30
  rows hung from `y=100` lost 25 of them under the page, found only by counting.
  An element laid by `draw`, in any mode, that runs past an edge of the page is
  now logged, with the page and the distance: `Table runs off page 1: 440.0 pt
  past its bottom edge`. The shapes and strings drawn straight onto the canvas
  are not watched, since a background may bleed on purpose.

### Changed

- The README no longer counts split tables and `KeepTogether` among what
  platypus does and this package does not: both work here now. It names what
  platypus still has alone, and the one policy that differs — platypus splits a
  flowable the moment it does not fit, this package moves it whole and splits
  only what no page could hold.

- A header or footer taller than its margin is reported once per document, no
  longer once per page with the same figures.
- **`NumberedCanvas` sets its folio from the page's size**: its end 15 mm from
  the right edge, its baseline 10 mm above the bottom. It used to end at 195 mm
  whatever the page, which only suited A4 portrait, where it does not move: on
  letter it now ends at 569.5 pt instead of 552.8, on A4 landscape at 799.4.
  `folio_position` still pins it to a point, and is `None` unless set.

### Fixed

- **Replacing `doc.canvas` no longer loses drawings.** `draw_string`,
  `draw_rect` and the other canvas-level calls went on drawing on the canvas the
  document was built with, which was never saved: their output vanished without
  an error, while the flowables reached the new canvas. They now follow it.
- **A block taller than the page is split, no longer lost.** With
  `auto_page_break`, `draw` sent a block that would cross the bottom margin to a
  new page even from the top of an empty one, where a new page could not help.
  That page stayed blank, and the block ran off the bottom of the next one
  without a word: 9 rows of a 50-row table, 197 of the 1,500 words of a long
  paragraph, which covered the footer on its way. A block that no page can hold
  is now split, from the cursor, over as many pages as it takes: a paragraph
  between two lines, a table between two rows. What cannot split, such as an
  image, is laid at the top of a page and logged. A block that a page can hold
  still moves to the next one whole, as before.
- **The header's descenders stay out of the content area.** Since 1.3.0 the
  header's block stood on the top edge of the content area, but reportlab
  leaves only `leading − size` under a paragraph's last baseline — 2 pt in 10/12
  for a descent of 2.07 pt, nothing when set solid. The descenders hung below
  the block, over a line of text or a table laid first: 3.4 pt deep in
  Helvetica-Bold 16/16. A paragraph in the header now stands on its descent
  line: it rises by 0.07 pt in 10/12, by 3.3 pt in 16/16, and not at all under a
  loose leading. The top rule of a table, drawn on the edge, still sticks out
  above it by half its width: a header right against one wants a `spaceAfter`.
- **The paragraphs of a header or footer share a baseline.** Several flowables
  in a band stood on the edge block by block, so that a 14/18 heading beside a
  10/12 line sat 2 pt higher, and 4 pt lower in a footer. The last lines of the
  header's paragraphs now share a baseline, and the first lines of the
  footer's. A band whose paragraphs are set alike does not move for it.
- **`halign` in absolute mode.** `draw_table(..., x=306, absolute=True,
  halign="center")` left the table's left edge on 306 whatever `halign` said,
  and `halign="sideways"` went through without a word: `halign` was only read
  in flow. It now says what `x` refers to, as it does for `draw_string` — the
  element's left edge, its middle or its right edge, from the width it wraps
  to — and an unknown value raises `ValueError` in every mode, as the 1.4.0
  entry said it already did. A call that passed `"center"` or `"right"` with
  `absolute=True` moves; one that passed `"left"`, or nothing, does not.
- **A `KeepTogether` around a single flowable no longer fails in columns.**
  `draw_columns([KeepTogether([paragraph])])` raised `AttributeError:
  'KeepTogether' object has no attribute 'draw'`. `pack_columns` only took a
  split into two parts or more, a `KeepTogether` hands its only flowable back
  alone, and the packing ended up laying the `KeepTogether` itself, which has
  nothing to draw. A split is now taken whatever its number of parts, provided
  the first one fits, and an empty `KeepTogether` is dropped.
- **A `KeepTogether` taller than the page flows over the columns.** At the top
  of a page, one whose first flowable no column could hold failed in the same
  way, or, with more flowables after it, had that one laid whole: 3,000 words
  set as a single paragraph 6,780 pt tall, most of it below the page. It now
  gives way to its flowables there, which split over the columns and pages as
  if they were not grouped; a platypus frame does the same. Anywhere else, it
  still waits for a column that holds it whole.
- **`draw` lays a `KeepTogether` as one block.** It raised the same
  `AttributeError` in every mode, a `KeepTogether` reporting 16777215 pt, for a
  frame to split it, with nothing to draw. `draw` now stacks its flowables one
  under the other, spaced as in a frame, in a box as tall as they make
  together, and returns that box. With `auto_page_break`, the group moves to
  the next page whole when what is left of this one cannot hold it, and one
  that no page can hold flows over the pages from the cursor, as a paragraph
  that long would. In absolute mode, `halign` and `valign` place the box;
  `valign="cap"` is refused, as for any flowable but a paragraph. A flowable
  narrower than the widest is placed by its own `hAlign`, as in `draw_columns`.

## [1.5.0] — 2026-09-26

### Added

- **TrueType font families.** `register_font_family(name, regular, bold=…,
  italic=…, bold_italic=…)` registers the faces of a family together and tells
  reportlab which is which, so that `<b>` and `<i>` switch faces inside a
  paragraph instead of failing with "Can't map determine family/bold/italic".
  The standard fonts stop at Latin-1; a TrueType font draws ł, ș, Greek or
  arrows, and embeds them so the text extracts. A face left out falls back on
  the closest one given. Registering again with the same files does nothing,
  with others raises `ValueError`, as does the name of a standard font. A face
  whose OS/2 table has no cap height, for which reportlab uses the ascent and
  `valign="cap"` sits too low, is reported in the log.
- **Images inside a line.** `inline_image(path, width, height, depth=…)` writes
  the `<img/>` tag of an image standing on the baseline, its depth below: a
  formula typeset by TeX lines up with the text around it, where reportlab's
  default puts every image 0.2 em below the baseline.
- **`InlineParagraph`**, a `Paragraph` whose lines make room for the images
  they hold. With `autoLeading`, reportlab still hangs the first baseline one
  type size below the top of the block, so a tall image on the first line stuck
  out above the paragraph and overprinted the block before it. And when a wrap
  puts an image at the head of a line, reportlab's `breakLines` gives that line
  the extent of its font, not of the image, which then overprinted the block
  below. Both are corrected; an ordinary paragraph is drawn exactly as before.
  `baselines()` gives the baseline of every line as drawn.
- **`TaggedParagraph`**, a paragraph with a tag set flush right on its last
  line, like LaTeX's `\hfill` — the points of a question, a reference. The tag
  takes a line of its own when the last one is full, and goes with the last
  part when the paragraph splits.
- **Columns.** `PDFMaker.draw_columns(story, columns=2, gap=4)` flows a story
  over columns from the cursor, fills page after page, and balances the columns
  on the last one, as LaTeX's `multicols` does, before the cursor moves under
  them. `FrameBreak` ends a column, `KeepTogether` is honoured, and a block too
  tall for a column overflows it with a warning instead of looping. A heading
  whose style asks `keepWithNext` stays with what follows it, as in a
  `SimpleDocTemplate` (`keep_with_next`). The packing behind it,
  `pack_columns` and `balanced_height`, only wraps and splits: the balancing
  trials draw nothing.

## [1.4.0] — 2026-09-26

### Added

- **`valign="cap"` for a paragraph placed with `absolute=True`.** `y` is then
  the middle of its capitals, from the cap height of the first line down to the
  baseline of the last, where `middle` centres its block. The two are not the
  same: reportlab hangs the first baseline one type size below the top of the
  block, so the capitals lie `size − (leading + cap height) / 2` below its
  middle, whatever the number of lines. Measured on the rendered ink, a
  Helvetica 15 paragraph set solid lands 2.11 pt low with `middle` and within
  0.03 pt of the target with `cap`. The line pitch is the one reportlab used,
  `autoLeading` included.

  A table or an image has no capitals, and refuses `cap` with a `ValueError`
  rather than falling back to `middle`.
- `scripts/paragraph_cap_probe.py`, which measures these figures again.

### Changed

- An unknown `valign` in absolute mode raises `ValueError`, as an unknown
  `halign` does, instead of a bare `KeyError`.

## [1.3.0] — 2026-09-26

### Fixed

- **`PDFMaker` writes into a file object.** `PDFMaker(io.BytesIO())` left the
  buffer empty, and wrote a file literally named `<_io.BytesIO object at 0x…>`
  into the working directory: the output went through `str()` before reaching
  reportlab. A binary file object — `io.BytesIO`, a file opened in `"wb"` mode,
  a Django `HttpResponse` — now goes to reportlab as it is, which is what a web
  view returning a PDF needs. It receives the whole PDF at `save()`, or at the
  end of the `with` block, and is left open, positioned after the PDF: call
  `seek(0)` before reading it back. Anything that is neither a path nor a file
  object raises `TypeError` at construction, instead of becoming a file name.
- **The header no longer overprints the first block.** `set_header` hung the
  header from the top edge of the content area. That is the line the cursor
  starts from, so the first element laid down in flow landed on top of it. The
  header now stands on that edge, in the top margin. This mirrors the footer,
  which hangs from the bottom edge into the bottom margin, and leaves the
  content area to the flow.

  Every document with a header will see it move up by its own height. Make sure
  the `top` margin is tall enough for it, and remove any offset you added to
  push the flow clear of it. The header style's `spaceAfter` sets the gap above
  the content, as the footer's `spaceBefore` already did below it.

### Added

- `OutputLike`, the type of `PDFMaker`'s first argument, and `Writable`, the
  protocol a file object has to meet: a `write` method that takes bytes.
- A warning in the log when the header is taller than the top margin, or the
  footer taller than the bottom margin, since the edge of the page cuts it off.
- The reference now documents two behaviours: `draw_table` never splits a table
  across pages, and centring an image in the flow takes `wscale` as well as
  `halign`.

## [1.2.0] — 2026-09-01

### Added

- `ShapePainter.ellipse` and `ShapePainter.circle`, with the matching
  `PDFMaker.draw_ellipse` and `PDFMaker.draw_circle`.

  Both take a **centre** and radii rather than a bounding box, to match
  `regular_polygon`: a shape defined by a centre is nearly always placed by its
  centre, and reportlab's own corner-to-corner form makes that an arithmetic
  chore at every call site. `circle` is `ellipse` with equal radii.

## [1.1.0] — 2026-09-01

### Added

- `ShapePainter.polygon` and `ShapePainter.regular_polygon`, with the matching
  `PDFMaker.draw_polygon` and `PDFMaker.draw_regular_polygon`. Arbitrary vertex
  lists, and regular polygons or star polygons inscribed in a circle.

  `regular_polygon` takes the *k* of the Schläfli symbol {n/k} as `leap`, so
  `vertices=5, leap=2` draws the five-pointed star. A `leap` sharing a divisor
  with `vertices` raises rather than silently drawing a smaller shape: {6/2}
  closes after three vertices and would trace a triangle, the hexagram needing
  two separate paths.

  `polygon` exposes `fill_mode`, which decides how a self-crossing path is
  filled — solid with the default `FILL_NON_ZERO`, hollow-centred with
  `FILL_EVEN_ODD` — and `line_join`, mitre spikes on small sharp points being
  a common surprise.

## [1.0.2] — 2026-08-25

### Fixed

- **Text no longer inherits the canvas fill colour.** `draw_string` and
  `apply_style` only set the fill when given an explicit colour, so a string
  drawn right after a filled shape came out in that shape's colour — white on
  white where the shape was a white background, which made the text vanish
  entirely. Both now default to black; pass `color=None` to deliberately keep
  the current colour.

  This is a regression against the module this package grew out of, whose
  `set_style` reset the fill to black on every call. It is worth checking any
  document produced with 1.0.0 or 1.0.1 that draws text over filled shapes.

## [1.0.1] — 2026-08-25

A documentation release. Nothing executable changed: same behaviour, same API,
same output. What changed is everything you read around it.

### Changed

- Documentation, docstrings and comments are now in English throughout — the
  reference, the changelog, the examples, the scripts and everything `help()`
  and an IDE will show you.
- `examples/attestation.py` is now `examples/certificate.py`.
- The two centring figures are replaced by a single
  `docs/img/centering.png`, reproducible from `scripts/centering_proof.py`
  alone. The one it replaced was generated from a private module and could not
  be rebuilt from this repository.

### Fixed

- Links and the figure on the package page. The 1.0.0 README used repository
  paths relative to itself, which PyPI does not resolve, so they rendered dead.
  They are absolute now.
- The version is declared in one place only, `reportlab_layout.__version__`, and
  read from there by the build. It used to be repeated in `pyproject.toml`,
  where it could drift from the tag the publish workflow checks against.

## [1.0.0] — 2026-08-25

First published release. `pdf_maker`, until now a private local module, is split
up, corrected and renamed `reportlab_layout`. The API moves to `snake_case`: a
deliberate break, with the full mapping in
[`docs/DOC.md`](docs/DOC.md#migrating-from-pdf_maker).

### Fixed

- **Vertical text centring.** The anchor was worked out as `y - height/2` with
  `height = ascent - descent`. Since the descent is negative, text dropped by
  `|descent|` too much, roughly 20% of the type size. The correct offset is
  `(ascent + descent)/2`.
- **Metrics ignoring the drawing scale.** `drawStringCenterHV` and
  `drawStringLeftCenterV` read the height at the style's nominal size while the
  text was drawn at `fontSize × size`; `drawStringCenterH` measured the width
  the same way. At `size=0.5` the centring was wrong by a factor of two, both
  horizontally and vertically. `TextMetrics` now carries the scale and every
  metric accounts for it.
- **`before` read in two different units.** It was converted to `unit` to place
  the element, but added to the cursor in points, shifting everything after it.
- **`drawParagraph`'s `valign="top"`.** The height, in points, was added to an
  ordinate expressed in `unit`. Replaced by `valign` on `draw()`, applied in
  absolute mode.
- **`drawTable`'s `addstyle`.** `TableStyle.add(list)` pushed the list on as a
  single command, which made rendering the table fail with
  `ValueError: not enough values to unpack`. Extra commands now go through
  `style=`.
- **`frameParagraph` raised `TypeError`.** It forwarded `fontsize=` to
  `getParagraph`, which took no such parameter.
- **`get_image` raised `TypeError` without a width.** The `hauteur` and `scale`
  parameters were declared but ignored. `ImageSpec.scaled` handles them and
  refuses an unconstrained request outright.
- **`drawParagraph` returned `(paragraph, box)`**, out of step with the other
  drawing methods, which broke callers unpacking four values. Every method now
  returns a `Box`.
- **`NumberedCanvas` lost the last page** when used as a standalone canvas,
  without a `DocTemplate`.
- **Canvas state leaking.** Colours, line width and rotation were not restored
  after a drawing and contaminated the next one.
- **Style collisions.** The `styles` sheet was a shared module-level object: two
  modules defining the same style name raised `KeyError` at import time.
- **Printing to standard output.** `newFrame` and `drawFrame` always wrote to
  `stdout`; the package now goes through `logging`.

### Added

- `Box`, the named 4-tuple every drawing call returns.
- `TextMetrics`, a style's metrics at a given scale, with the anchors.
- `PageGeometry` and `Cursor`, the sole owners of coordinate conversion.
- `draw_string`, one method replacing the four string-drawing variants, with
  `halign`, `valign`, `angle`, `dx`, `dy`.
- The `valign="cap"` anchor, centring on the cap box: on a short label the ink
  lands within a tenth of a point of the middle of its box, and a row of labels
  shares one baseline whatever their descenders. `TextMetrics.cap_height` rests
  on `STANDARD_CAP_HEIGHTS`, a table taken from Adobe's AFM files that reportlab
  does not expose; `scripts/cap_height_probe.py` checks it by rasterisation.
- `ImageSpec`, replacing the dictionary with French keys.
- `make_stylesheet()` and `add_style()`, for isolated stylesheets.
- Context-manager support: the output is only written if the block succeeds.
- `cursor_y`, `cursor_point`, `remaining_height`, `Cursor.fits`.
- Support for page-size names (`"A4"`, `"letter"`) and for colours given as hex
  or CSS names.
- Type annotations across the public API, with `py.typed`.
- 131 tests, run on Python 3.11 to 3.14 and reportlab 4.x and 5.x.
