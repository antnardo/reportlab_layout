# Reference

## Contents

- [The two coordinate systems](#the-two-coordinate-systems)
- [Creating a document](#creating-a-document)
- [The cursor](#the-cursor)
- [The three placement modes](#the-three-placement-modes)
- [Laying down flowables](#laying-down-flowables)
- [Drawing text](#drawing-text)
- [Font metrics](#font-metrics)
- [TrueType fonts](#truetype-fonts)
- [Shapes](#shapes)
- [QR codes](#qr-codes)
- [Images](#images)
- [Images inside a line](#images-inside-a-line)
- [PDF pages, as vector drawing](#pdf-pages-as-vector-drawing)
- [Taking elements out of a page](#taking-elements-out-of-a-page)
- [Markdown with formulas](#markdown-with-formulas)
- [A tag at the end of a paragraph](#a-tag-at-the-end-of-a-paragraph)
- [Annotations a reader can move](#annotations-a-reader-can-move)
- [A flowable of your own](#a-flowable-of-your-own)
- [Styles](#styles)
- [Header and footer](#header-and-footer)
- [Pagination](#pagination)
- [Frames](#frames)
- [Columns](#columns)
- [Page "x of y" numbering](#page-x-of-y-numbering)
- [Debugging a layout](#debugging-a-layout)
- [Migrating from `pdf_maker`](#migrating-from-pdf_maker)
- [Every name the package exports](#every-name-the-package-exports)

## The two coordinate systems

Two coordinate systems live side by side, and confusing them is the first cause
of layout bugs.

| | Origin | Direction | Unit | Where |
| --- | --- | --- | --- | --- |
| **canvas** | bottom left | `y` grows up | points | `draw_string`, `draw_rect`, `absolute=True`, every `Box` |
| **depth** | top of page | `depth` grows down | points | `doc.cursor.depth` |
| **call coordinates** | left / top margin | `y` grows down | `unit` (mm) | the `x=` and `y=` of `draw_*` without `absolute` |

`PageGeometry` is the only place that converts:

```python
doc.geometry.depth_to_y(depth)   # depth -> canvas ordinate
doc.geometry.y_to_depth(y)       # canvas ordinate -> depth
```

A PostScript point is 1/72 inch. `reportlab.lib.units` provides `mm`, `cm`,
`inch`, `pica`.

## Creating a document

```python
from reportlab_layout import PDFMaker

doc = PDFMaker(
    "output.pdf",           # a path, or a binary file object: see below
    pagesize="A4",          # a reportlab name, or a (width, height) pair in points
    landscape=False,
    unit=mm,                # the unit of the x= and y= passed to draw_* methods
    left=15, right=15, top=15, bottom=15,   # margins, expressed in unit
    font_size=12,           # reference type size, used by add_space()
    stylesheet=None,        # None -> the shared STYLES sheet
    auto_page_break=False,
    show_boundaries=False,
    canvasmaker=Canvas,     # what builds the canvas: NumberedCanvas numbers the pages
    ascii85=False,          # binary streams, a quarter smaller; True for ASCII85: see below
)
```

The document is also a context manager: the output is only written if the block
finishes without an exception.

```python
with PDFMaker("output.pdf") as doc:
    doc.draw_paragraph("Hello")
```

Otherwise call `doc.save()` yourself. `save()` draws the last page's header and
footer before writing.

### Writing into memory

The first argument may also be a binary file object: an `io.BytesIO`, a file
opened in `"wb"` mode, a Django `HttpResponse` — anything with a `write` method
that takes bytes. That is how a web view returns a PDF without touching the
disk:

```python
import io

from django.http import FileResponse


def report(request):
    buffer = io.BytesIO()
    with PDFMaker(buffer) as doc:
        doc.draw_paragraph("Third-term report", "Heading1 Centered")
    buffer.seek(0)
    return FileResponse(buffer, as_attachment=True, filename="report.pdf")
```

With Flask, the same buffer goes to
`send_file(buffer, mimetype="application/pdf", download_name="report.pdf")`.

Nothing reaches the file object before `save()`, or before the `with` block
ends. The whole PDF is then written in one go, and the object is **left open**,
because you still have to read or send it. Its position is left at the end of
the PDF, hence the `seek(0)` before handing it on. `buffer.getvalue()` does not
need it.

For type annotations, the accepted types are spelled `OutputLike`, and
`Writable` is the protocol a file object has to meet.

### Smaller files: binary streams

reportlab writes every image and every page stream in ASCII85 unless told
otherwise, which keeps the PDF to 7-bit text at the cost of a quarter more bytes.
That made sense for transports that mangled binary data; none in use today does,
and a mail attachment is base64-encoded by the mail itself. So this package
writes them in binary. Measured on a page scanned as a 279 KB JPEG, the PDF is
282 KB where reportlab alone makes 352 KB: ASCII85 adds 24.8 %, and leaving it
out saves a fifth of the file. The output is a valid PDF that every reader opens.

```python
doc = PDFMaker("output.pdf", ascii85=True)   # back to reportlab's encoding
```

reportlab has no per-document setting for this, only the process-wide
`reportlab.rl_config.useA85`, read when each image is drawn and again when each
page is written. So a document holds that switch off from the moment it is built
to the end of `save()` -- or of the `with` block, even when it fails, or until it
is dropped, which frees it at once. Several documents open at once, in the
threads of a web application, keep it off until the last one is done, then give
back whatever value it had.

Two consequences. **While a document is open, any other PDF built in the same
process is written in binary too**, by `PDFMaker` or by plain reportlab: valid,
only smaller. And for the same reason, **`ascii85=True` is not a promise** when
another document is open at the same moment: it leaves the switch alone rather
than forcing it on, so it gets ASCII85 only if nothing else has turned it off.
Each image and each stream records its own filters alongside its content, so a
switch flipped part-way through a document makes it bigger or smaller, never
broken.

### Geometry attributes

Set at construction, in points, in canvas coordinates:

`width` `height` `left` `right` `top` `bottom` `content_width` `content_height`
`x_left` `x_right` `y_top` `y_bottom` `bottom_depth`

These are mutable snapshots, not properties: a subclass can adjust them as it
goes. The reference geometry stays in `doc.geometry`.

## The cursor

```python
doc.cursor.depth         # current depth, in points; writable
doc.cursor_y             # the same position as a canvas ordinate
doc.cursor_point         # (x_left, cursor_y)
doc.remaining_height     # height left before the bottom margin
doc.cursor.fits(h)       # does an element h points tall still fit?

doc.advance(30)          # move down 30 points
doc.add_space()          # move down one reference type size
doc.add_space(2)         # two of them
doc.reset_cursor()       # back to the top of the content area
```

## The three placement modes

Every `draw_*` method that lays down a flowable takes the same keywords, and
behaves according to what it is given.

**Flow** — neither `x` nor `y`. The element lands under the previous one; the
cursor moves down by its height plus the flowable's own spacing.

```python
doc.draw_paragraph("Lands wherever the cursor is.")
```

**Relative** — `x` and/or `y` given, in `unit`. `y` is a depth from the top of
the page. The cursor **does not move**.

```python
doc.draw_paragraph("40 mm down from the top.", x=20, y=40)
```

**Absolute** — `absolute=True`. `x` and `y` are canvas coordinates in
**points**. The cursor does not move. `valign` says what `y` refers to:

```python
doc.draw_paragraph("Bottom of the block on y.", x=100, y=200, width=200, absolute=True)
doc.draw_paragraph("Middle of the block on y.", x=100, y=200, width=200, absolute=True, valign="middle")
doc.draw_paragraph("Top of the block on y.",    x=100, y=200, width=200, absolute=True, valign="top")
doc.draw_paragraph("Capitals centred on y.",    x=100, y=200, width=200, absolute=True, valign="cap")
```

A paragraph's text does not sit in the middle of its block: `cap` centres the
capitals instead. See [`cap` on a paragraph](#cap-on-a-paragraph).

`halign` says what `x` refers to, as it does for `draw_string`: the element's
left edge (the default), its middle, or its right edge. The width is the one the
element wraps to — a table's columns, an image's width, a paragraph's `width`:

```python
doc.draw_table(rows, col_widths=[120, 60], x=doc.width / 2, y=700, absolute=True, halign="center")
doc.draw_image(logo, width=40 * mm, x=doc.x_right, y=doc.y_top, absolute=True, halign="right", valign="top")
```

## Laying down flowables

```python
doc.draw(flowable, **kwargs)                      # any reportlab flowable
doc.draw_paragraph(text, style=None, **kwargs)
doc.draw_table(data, col_widths=None, row_heights=None, style=None, repeat_rows=0, **kwargs)
doc.draw_image(spec, width=None, height=None, scale=None, **kwargs)
doc.draw_centered_line(y=None, wscale=1.0, stroke=None, line_width=0.5)
```

The keywords `draw` shares with all of them:

| Keyword | Effect |
| --- | --- |
| `x`, `y` | position, in `unit` (or in points with `absolute`) |
| `width`, `height` | the space offered to the flowable for its wrapping |
| `before` | space added before, in `unit` |
| `absolute` | raw canvas coordinates |
| `halign` | `"left"`, `"center"`, `"right"` — with `wscale` in flow; in absolute mode, the point of the element on `x` |
| `valign` | `"bottom"`, `"middle"`, `"top"`, and `"cap"` for a paragraph — **in absolute mode only** |
| `wscale` | fraction of the content width the block occupies |
| `angle` | turns the element about its middle, degrees counterclockwise |
| `page_break` | `None` follows `auto_page_break`; `True`/`False` force it |
| `show_boundary` | outline the element's box |

Every call returns a `Box`:

```python
box = doc.draw_paragraph("Hello")
x, y, width, height = box            # unpacks as a plain 4-tuple
box.right, box.top, box.center       # bottom-left corner plus conveniences
```

In flow, `wscale` and `halign` go together: `wscale=0.5, halign="right"` lays a
half-width block against the right margin. There `halign` places a block
`wscale` content widths wide and never looks at the element's own width, so on
its own it does nothing. To centre an image, see [Images](#images). In absolute
mode, `halign` uses the element's width and `wscale` is ignored.

### Turned elements

```python
doc.draw(qr_drawing("DS3-017", 20 * mm), x=x, y=y, absolute=True, angle=90)
doc.draw_paragraph("Corrected on 15 November", x=12, y=100, height=300, absolute=True, angle=90)
```

`angle` turns any element about its middle, in degrees counterclockwise, as
`draw_string` does: `90` reads bottom to top. The box returned, and everything
that places it — `halign`, `valign`, the cursor in flow — is the upright
rectangle around what is seen, so a code turned 30° takes the room its corners
need. A quarter turn wraps the element in `height` rather than `width` — what
the page leaves, when `height` is not given — the way text set up a margin
runs along the page's height; pass `height` to keep such a paragraph short.

A turned element does not split over pages: in flow, with page breaks on, it
moves to the next page whole. `valign="cap"` is refused for it, since its
capitals no longer stand on a horizontal line.

### Several flowables as one block

```python
from reportlab.platypus import KeepTogether

box = doc.draw(KeepTogether([heading, first_paragraph]))
```

`draw` lays a `KeepTogether` as one block: its flowables one under the other,
spaced as in a frame, in a box as tall as they make together, which is the box
returned. reportlab's own `KeepTogether` reports 16777215 pt, for a frame to
split it, and has nothing to draw: `draw` measures and draws what it holds
instead. With `auto_page_break`, the block moves to the next page whole when
what is left of this one cannot hold it, and a group that no page can hold
flows over the pages from the cursor, as a paragraph that long would. In
absolute mode, `halign` and `valign` place the box; `"cap"` is refused, as for
any flowable but a paragraph. A flowable narrower than the widest is placed by
its own `hAlign`, as in [Columns](#columns).

### Factories

To build a flowable without laying it down — useful for a header, a footer, or a
table cell:

```python
doc.make_paragraph(text, style=None)
doc.make_spacer(space=1)                 # in reference type sizes
doc.make_table(data, col_widths=None, row_heights=None, repeat_rows=0)
doc.make_image(spec, width=None, height=None, scale=None)
```

### Tables

Without `col_widths` the content width is split evenly; a scalar applies to
every column; a list sets them one by one.

`style` takes a sequence of reportlab commands, or a `TableStyle` already built:

```python
doc.draw_table(
    [["Name", "Mark"], ["HOPPER", "17"]],
    col_widths=[40 * mm, doc.content_width - 40 * mm],
    style=[
        ("VALIGN", (0, 0), (-1, -1), "MIDDLE"),
        ("GRID", (0, 0), (-1, -1), 0.4, "#999999"),
        ("BACKGROUND", (0, 0), (-1, 0), "#f2f2f2"),
    ],
)
```

For text that has to wrap inside a cell, put a `Paragraph` there rather than a
string:

```python
cells = [[doc.make_paragraph(c, "Small") for c in row] for row in data]
```

With `auto_page_break`, a table that would overflow the bottom margin moves to a
new page, in one piece, when a page can hold it. One taller than the content
area is split between two rows instead: its first part fills what is left of the
page, the rest carries on over as many pages as it takes — 80 rows of one line
make 1440 points, nearly twice the height of an A4 page. `repeat_rows` repeats
the heading rows at the top of every part:

```python
doc.draw_table([heading, *rows], repeat_rows=1)
```

The box returned is then the last part's, on the last page, and the cursor
carries on under it. See [Pagination](#pagination).

To split a table that a page could hold, rather than move it whole, hand it to
[`draw_columns`](#columns) with a single column, which fills what is left of the
page first:

```python
table = doc.make_table([heading, *rows], col_widths=[120, 60], repeat_rows=1)
doc.draw_columns([table], columns=1)
```

`draw_columns` lays a flowable as a platypus frame does, by the flowable's own
`hAlign`: reportlab centres a table or an image by default, so a table narrower
than the content area comes out centred there, where `draw_table` sets it
against the left margin.

## Drawing text

One method, in canvas coordinates and points.

```python
doc.draw_string(
    text, x, y,
    style=None,        # a style name, a ParagraphStyle, or None for Normal
    scale=1.0,         # multiplies the style's type size
    color=None,        # a tuple, "#rrggbb", a CSS name, or a reportlab Color
    halign="left",     # left | center | right
    valign="baseline", # baseline | middle | cap | top | bottom
    angle=0,           # rotation about the anchor, counterclockwise
    outline=0,         # stroke the glyphs this wide as well: a faux bold
    dx=0, dy=0,        # nudge after anchoring, for optical corrections
)
```

Vertical anchors, `y` meaning:

| `valign` | what `y` refers to |
| --- | --- |
| `baseline` | the baseline — what `canvas.drawString` does |
| `middle` | the middle of the em box, descender room included |
| `cap` | the middle of the cap box — **the anchor for labels** |
| `top` | the top of the em box |
| `bottom` | the bottom of the em box |

Rotation is clean: the canvas is saved, translated to the anchor, rotated, then
restored. `angle=90` reads bottom to top.

```python
doc.draw_string("Week 12", x, y, angle=90, halign="center", valign="cap")
```

To draw with the canvas yourself, `apply_style` arms the font and colour and
returns the metrics:

```python
metrics = doc.apply_style("Heading2", scale=0.8, color="#333333")
doc.canvas.drawString(x, y, "drawn by hand")
```

### `middle` or `cap`?

Both are exact. They simply centre different things.

`middle` centres the **em box**, which reserves room for descenders even when
the string has none. On a label like `Exam 3` the ink then sits high by about
10% of the type size.

`cap` centres the **cap box**, from the baseline to the height of the capitals.
On short labels the ink lands within a tenth of a point of the middle of its
box; and because the reference does not depend on which glyphs are present, a
row of labels shares one baseline whether or not they have descenders. That is
what a table cell, a banner or a badge wants.

Ink-centre error measured on Helvetica labels in a 16 pt row:

| Label | size | `middle` | `cap` |
| --- | --- | --- | --- |
| `Exam 3` | 9.5 pt | +0.89 pt | −0.09 pt |
| `Lab work` | 8.5 pt | +0.81 pt | −0.07 pt |
| `Test A1` | 6.5 pt | +0.61 pt | −0.05 pt |
| `Room 204` | 8 pt | +0.75 pt | −0.07 pt |
| `September` | 12 pt | +0.10 pt | −1.14 pt |

![Old formula, em box, cap box](img/centering.png)

The red rule marks the exact middle of each box. Left, the formula this package
used to get wrong; middle, `valign="middle"`; right, `valign="cap"`. The bottom
row is drawn at 0.6 scale, which is also where the old code's horizontal
centring drifts.

`September` shows the limit: its `p` descends and drags the ink box down. That
is intended — across a row of month banners you want `March` and `September` to
share a baseline, not each to centre its own ink.

A constant `dy` on a `draw_string` is almost always the symptom of a wrong
anchor: it tracks neither the type size nor the scale.

These figures can be measured again with
[`scripts/centering_proof.py`](../scripts/centering_proof.py) and
[`scripts/cap_height_probe.py`](../scripts/cap_height_probe.py).

### `cap` on a paragraph

`draw_string` does not wrap: text that has to be laid out goes through
`draw_paragraph`. Placed with `absolute=True`, a paragraph takes `cap` too, and
`y` is then the middle of its capitals, from the cap height of the first line
down to the baseline of the last. That is the anchor for a title centred on a
page or in a banner:

```python
doc.draw_paragraph(title, "Heading1 Centered", x=doc.x_left, y=doc.height / 2,
                   width=doc.content_width, absolute=True, valign="cap")
```

`middle` centres the block, but the text does not sit in the middle of its
block. reportlab hangs the first baseline one type size below the top of the
block, and leaves `leading − size` under the last one. The capitals therefore
lie `size − (leading + cap height) / 2` below the middle of the block, however
many lines there are. Set solid, as a title often is, they sit low by 14% of
the type size in Helvetica and 17% in Times; under a loose leading they sit
high instead.

Ink-centre error measured on a paragraph in capitals, centred on a page:

| Style | lines | `middle` | `cap` |
| --- | --- | --- | --- |
| Helvetica 15 on 15 | 2 | −2.11 pt | +0.02 pt |
| Helvetica 10 on 12 | 2 | −0.39 pt | +0.03 pt |
| Helvetica 12 on 18 | 2 | +1.31 pt | +0.02 pt |
| Helvetica-Bold 20 on 22 | 3 | −1.80 pt | +0.02 pt |
| Times-Roman 14 on 14 | 2 | −2.35 pt | +0.02 pt |

The `middle` column matches the formula above to 0.02 pt. In lower case,
descenders pull the ink below the last baseline: set in the first row's style,
`Please be wrapped, centered horizontally and vertically!!` lands 3.72 pt low
with `middle` and 1.59 pt low with `cap`. That is the choice made for
`September` above: the capitals are the reference. A one-line title anchored
on `cap` thus gets the baseline of a `draw_string` anchored on `cap` at the
same `y`, and the two line up.

`cap` works from the paragraph's style, its font and its size, and from the
line pitch reportlab actually used, `autoLeading` included. reportlab's
`paraFontSizeHeightOffset` setting, which drops the first line by the ascent
rather than the size, is followed as well. A size changed by markup inside the
paragraph, such as `<font size="20">`, is not taken into account.

A table or an image has no capitals: `valign="cap"` raises `ValueError` for
them, rather than quietly falling back to `middle`, which is the anchor to use.
Like the other anchors, `cap` only applies in absolute mode.

These figures can be measured again with
[`scripts/paragraph_cap_probe.py`](../scripts/paragraph_cap_probe.py). They come
from poppler on macOS, which draws Helvetica and Times with Apple's fonts. On
Linux it takes the URW clones, whose Nimbus Sans sets its capitals 11
thousandths of an em higher than Helvetica. The middle of the ink rises by half
that, 0.11 pt at 20 pt: the viewer's font, not the anchor.

## Font metrics

```python
from reportlab_layout import TextMetrics, string_width, font_height, baseline_offset

m = TextMetrics(style, scale=0.5)
m.font_name, m.font_size, m.leading
m.ascent      # > 0
m.descent     # < 0
m.height      # ascent - descent, the height of the em box
m.cap_height  # height of the capitals above the baseline
m.baseline_offset            # (ascent + descent) / 2, the em-centring offset
m.cap_offset                 # cap_height / 2, the cap-centring offset
m.width("Hello")
m.baseline(y, "middle")      # baseline for a given anchor
m.left_edge(x, "Hello", "center")
```

Every metric accounts for `scale`. That is the point: measuring at the nominal
size and then drawing at `scale=0.5` gets the centring wrong by a factor of two,
horizontally as much as vertically.

`cap_height` deserves a note: reportlab does not expose it for the fourteen
standard PostScript fonts, only the ascent — which equals the cap height for
Helvetica, but overshoots it by 3% for Times and 12% for Courier. So the package
carries the table published in Adobe's AFM files (`STANDARD_CAP_HEIGHTS`), reads
`face.capHeight` when the font declares one (TrueType), and falls back to the
ascent as a last resort.

`doc.metrics(style, scale)` returns the same object, resolving the style against
the document's stylesheet. Code that keeps a font and its size apart rather than
in a style measures with `TextMetrics.of_font("Helvetica", 9)`, which makes the
style itself, once per pair.

### The lines of a text

A box drawn around a text, before the text, needs its lines first:

```python
from reportlab_layout import TextMetrics, split_lines

metrics = TextMetrics(style)
lines = metrics.lines(comment, 160)  # or split_lines(comment, style, 160)
box_width = max(map(metrics.width, lines), default=0)
box_height = len(lines) * metrics.leading
```

A line breaks where a `Paragraph` breaks: at a space, a tab, a newline. Never at
a no-break space — the one French puts before a colon or between a number and
its unit — which stays in its line as it was; reportlab's `simpleSplit` breaks
there and gives back an ordinary space. A newline always breaks, and a blank line
stays, as `""`, where `simpleSplit` drops it. A word wider than `width` takes a
line of its own and overflows it, so measure the widest line rather than trust
`width`.

## TrueType fonts

The fourteen standard fonts stop at Latin-1: a Polish ł, a Romanian ș, a Greek
letter or an arrow come out as black boxes. A TrueType font covers them, and
embeds its glyphs, so the text still extracts. `register_font_family` registers
the faces of a family together, and tells reportlab which is which, so that
`<b>` and `<i>` switch faces inside a paragraph:

```python
from reportlab_layout import add_style, register_font_family

family = register_font_family(
    "Gentium",
    "fonts/Gentium-Regular.ttf",
    bold="fonts/Gentium-Bold.ttf",
    italic="fonts/Gentium-Italic.ttf",
    bold_italic="fonts/Gentium-BoldItalic.ttf",
)
add_style(doc.stylesheet, "Body", fontName=family, fontSize=10.5, leading=13)
doc.draw_paragraph("Łódź, <b>Brașov</b>, <i>Ελλάδα</i>", "Body")
```

The faces are registered as `Gentium`, `Gentium-Bold`, `Gentium-Italic` and
`Gentium-BoldItalic`, names a `draw_string` style can use too. A face left out
takes the closest one given: bold and italic the regular face, bold italic the
bold, else the italic, else the regular.

A single font, one file with no bold or italic of its own, is a family of one:
`register_font_family("ArialUnicode", path)`. `<b>` and `<i>` then draw in that
same face, as they do for a font registered alone with reportlab's
`registerFont` — reportlab never fakes a weight or a slant — and the file is
embedded once, whichever of the four names the text went through.

Registering the same family again with the same files does nothing, so a module
can do it when imported, or at each use instead of asking whether it is done;
with other files, or under the name of a standard font, it raises `ValueError`
rather than change documents already using the name.

Two limits come from reportlab:

- only TrueType outlines are read: an OpenType font with PostScript outlines
  (CFF, the usual `.otf`) has to be converted first;
- the cap height comes from the font's OS/2 table, and a table older than
  version 2 has none: reportlab then uses the ascent, which drops `valign="cap"`
  far too low. Such a face is reported in the log; centre its labels with
  `middle`.

## Shapes

Canvas coordinates, in points. Every call returns a `Box` and leaves no state
behind on the canvas.

```python
doc.draw_line(x1, y1, x2, y2, stroke="black", line_width=0.5, line_cap=None)
doc.draw_rect(x, y, w, h, fill=None, stroke="black", line_width=0.5)
doc.draw_round_rect(x, y, w, h, radius=5, fill=None, stroke="black", line_width=0.5)
doc.draw_ellipse(x, y, radius_x, radius_y, fill=None, stroke="black", line_width=0.5)
doc.draw_circle(x, y, radius, fill=None, stroke="black", line_width=0.5)
doc.draw_polygon(points, close=True, fill_mode=FILL_NON_ZERO, line_join=None, line_cap=None)
doc.draw_regular_polygon(x, y, radius, vertices=5, leap=1, start_angle=90)
```

Every one of them also takes `dash` and `dash_phase`.

`fill=None` leaves the inside empty; `stroke=None` drops the outline. Colours
accept a 3- or 4-tuple in `0..1`, a `"#rrggbb"` string, a CSS name, or a
reportlab `Color`. An opacity comes as the fourth number of a tuple, or as
`"#rrggbbaa"`, and makes what is painted with it transparent — a highlight over
text, for instance; `"#rgb"` and `"#rgba"` are read as in CSS. `to_color` does
the conversion, so naming a colour needs neither `HexColor` nor `Color`. Given anything but
`None` it returns a `Color`, and says so to a type checker: a colour constant
needs no `assert`.
`radius` is clamped to half the shorter side.

`draw_ellipse` and `draw_circle` take a **centre** and radii, not a bounding box:
a shape defined by a centre is nearly always placed by its centre, and
reportlab's own corner-to-corner form makes that an arithmetic chore at every
call site. `draw_circle` is `draw_ellipse` with equal radii.

`draw_regular_polygon` inscribes the shape in a circle of `radius`. `leap` is
how many vertices each edge skips — the *k* of the Schläfli symbol {n/k}, so
`leap=1` gives a convex polygon and `vertices=5, leap=2` the five-pointed star.
`start_angle` is in degrees counterclockwise from east, the default 90 putting a
vertex straight up. `leap` must be coprime with `vertices`: {6/2} would close
after three vertices and quietly draw a triangle instead of the hexagram, which
needs two separate paths, so that combination raises.

`fill_mode` only matters for a self-crossing path, and there it decides the whole
look:

```python
doc.draw_regular_polygon(x, y, 20, vertices=5, leap=2, fill="black")                 # solid star
doc.draw_regular_polygon(x, y, 20, vertices=5, leap=2, fill="black", fill_mode=0)    # hollow centre
```

`line_join` takes reportlab's codes — 0 mitre, 1 round, 2 bevel. Sharp points at
a small size usually read better rounded, a mitre spike extending well past the
vertex.

### Dashes and line ends

`dash` is reportlab's pattern, in points, and every shape takes it:

```python
doc.draw_rect(x, y, w, h, dash=(4, 3))          # 4 pt on, 3 pt off
doc.draw_line(x1, y, x2, y, dash=(1, 2), dash_phase=0.5)
```

The pattern repeats for as long as the outline runs; `dash_phase` starts it
part-way through, which is how two dashed lines are kept from lining up. An
empty pattern goes back to a solid line. Left at `None`, whatever the canvas
already carries stands.

`line_cap` finishes the ends of an **open** path — a line, or a polygon drawn
with `close=False`. A closed shape has no ends, and ignores it.

| `line_cap` | |
| --- | --- |
| 0 | butt: the stroke stops dead on the end point |
| 1 | round: a half-disc caps each end |
| 2 | square: a half-square caps each end |

Both 1 and 2 extend the stroke by half its width beyond each end point — a 10 pt
wide line comes out 10 pt longer overall — which the `Box` returned does not
count. A round cap is what a freehand stroke, a highlighter or a hand-drawn tick
wants: a butt end on a thick stroke reads as a cut.

## QR codes

```python
from reportlab_layout import mm, qr_drawing, qr_matrix

doc.draw(qr_drawing("DS3-017", 25 * mm, border=2), x=x, y=y, absolute=True)
expected = qr_matrix("DS3-017")  # rows from the top, True for a dark module
```

`qr_drawing` returns a reportlab `Drawing`, `side` points square **quiet zone
included**, which `doc.draw` lays like any flowable. The quiet zone is `border`
modules wide: the standard asks for 4, and a code printed on a white margin of
its own can make do with less. The correction level defaults to `H`, the most
redundant (`QR_LEVELS` holds the four): a code on paper gets written on, creased
and scanned grey, and `H` survives the loss of 30 % of it where reportlab's
default `L` gives up at 7 %. `color` takes any `ColorLike`; the light modules
are left out rather than painted white.

`qr_matrix` gives the modules of that same code, for a program that reads its
own codes back from a scan and compares what it sees with what it printed. Both
run reportlab's encoder with the same choices, so the matrix and the drawing
made from the same `payload`, `level` and `version` are the same code.
`version` fixes the size, 4 × version + 17 modules a side; `None`, the default,
takes the smallest that holds the payload. A payload too long for it raises
`ValueError`.

The modules are drawn as one path, filled once: reportlab's own
`QrCodeWidget` draws a rectangle per run, which a viewer's anti-aliasing can
show as hairlines between rows.

## Images

```python
from reportlab_layout import image_spec, load_image

spec = image_spec("logo.png")        # reads the pixel size once
spec.width, spec.height, spec.aspect
spec.scaled(width=50 * mm)           # -> (width, height) in points

doc.draw_image(spec, width=30 * mm)  # aspect ratio preserved
doc.draw_image("logo.png", height=20 * mm)
doc.draw_image(spec, scale=0.5)
```

An image needs no file. Raw bytes, an open binary file and a Pillow image go
everywhere a path goes — that is the `ImageLike` of the signatures:

```python
doc.draw_image(pil_image, width=40 * mm)          # a Pillow image
doc.draw_image(png_bytes, width=40 * mm)          # the bytes of an encoded image
doc.draw_image(open("scan.jpg", "rb"), width=40 * mm)
```

Transparency survives: what the alpha channel leaves clear shows the page
through, which is what a stamp tinted on a transparent ground needs. A Pillow
image is encoded to PNG on the way, since reportlab reads an encoded image
rather than a Pillow one; PNG is lossless and carries the alpha. Bytes are
passed on as they are, so a page already recompressed as JPEG is not re-encoded.
An image read from a file stays a path, which lets reportlab inline a JPEG
untouched.

`image_spec` tells the two apart: a spec built from a file has a `path` and no
`data`, one built from memory the reverse. Each `draw_image` hands reportlab a
fresh buffer, so one spec can be drawn as many times as you like.

Only [`inline_image`](#images-inside-a-line) still wants a file: a paragraph's
`<img/>` tag takes a file name, and an image held in memory raises `ValueError`
rather than being silently written to a temporary file.

Giving `width` **and** `height` forces the ratio, which is sometimes what you
want. Giving none of them raises `ValueError` rather than guessing.

In the flow, an image lands against the left margin. `halign="center"` alone
does not move it: it centres a block `wscale` content widths wide, and `wscale`
defaults to the full width. Give the image's width as a fraction too:

```python
width = 60 * mm
doc.draw_image(spec, width=width, wscale=width / doc.content_width, halign="center")
```

The same goes for a table narrower than the content width. In absolute mode,
`halign="center"` centres the image on `x` from its own width, with nothing
else to give:

```python
doc.draw_image(spec, width=60 * mm, x=doc.width / 2, y=400, absolute=True, halign="center")
```

## Images inside a line

reportlab takes an `<img/>` tag in a paragraph's markup, but stands the image
0.2 em below the baseline, wherever the image's own baseline is. That suits an
icon, not text turned into an image — a formula typeset by TeX, a word in
another script — which has to sit on the line's baseline, its depth below it.
`inline_image` writes the tag that does that:

```python
from reportlab_layout import InlineParagraph, add_style, inline_image

formula = inline_image("formula.png", width=31.2, height=12.4, depth=3.1)
add_style(doc.stylesheet, "Body", fontSize=10, leading=12, autoLeading="max")
doc.draw(InlineParagraph(f"Hence {formula}, as expected.", doc.stylesheet["Body"]))
```

`width`, `height` and `depth` are in points; given one dimension only, the file
is read for its aspect ratio.

The line has to make room for a tall image, which takes `autoLeading="max"` on
the style: without it, the image overprints the line above. With a plain
`Paragraph`, that is not enough, for two reasons that `InlineParagraph`
corrects:

- reportlab hangs the first baseline one type size below the top of the block,
  whatever the line holds, so a formula on the **first** line sticks out above
  the paragraph by its extra height, over the block before it, while the same
  amount is left empty at the bottom. `InlineParagraph` lowers the paragraph by
  that much when it draws;
- when a wrap puts an image at the **head** of a line, reportlab's
  `breakLines` gives the line the ascent and descent of its font, not of the
  image, which then overprints the block below. `InlineParagraph` measures each
  line again from its words.

An ordinary paragraph, with no image and no size change, is drawn exactly as
reportlab draws it.

`InlineParagraph.baselines()` gives the baseline of every line as drawn, above
the bottom of the block, once the paragraph is wrapped.

## PDF pages, as vector drawing

A formula typeset by TeX, or a pictogram from one of its fonts, comes out of
LaTeX as a page of PDF. Turned into an image, it becomes a grid of pixels that a
printer resamples and a zoom shows, even at 600 dpi. Laid down as it is, it
stays vector: sharp at any size, its text still text that a reader can search
and copy. reportlab cannot read a PDF, so this takes pypdf, an optional
dependency:

```bash
pip install "reportlab_layout[pdf]"
```

```python
from reportlab_layout import InlineParagraph, inline_pdf, pdf_page

page = pdf_page("formula.pdf")             # the first page; index=2 for the third
doc.draw_pdf_page(page, x, y, width=40)    # at a point, canvas coordinates
formula = inline_pdf(page, depth=3.1)      # or inside a line, as inline_image does
doc.draw(InlineParagraph(f"Hence {formula}, as expected.", doc.stylesheet["Body"]))
```

`pdf_page` reads a page from a path, the bytes of a PDF or a binary file. Its
box is the page's crop box — the media box, unless one is set — and what lies
outside is clipped. The size goes as for an image: the page's own by default,
or one of `width`, `height` and `scale` with the aspect ratio kept, or `width`
and `height` together. Every function also takes the PDF itself in place of a
`PdfPage`, and reads its first page.

`draw_pdf_page(canvas, page, x, y, …)` lays the page down on any reportlab
canvas: a flowable that draws itself has only `self.canv`, and that is enough.
`doc.draw_pdf_page` does the same on the document's canvas, and a page drawn
inside an [annotation](#annotations-a-reader-can-move) travels with it.

`inline_pdf` writes the `<img/>` tag of a page set on the baseline, with
`inline_image`'s arguments: `depth` is how far the page reaches below the
baseline, and the style needs `autoLeading="max"`. reportlab reserves the room
and breaks the lines exactly as for an image; `InlineParagraph`, and so
`TaggedParagraph`, then draws the page where the image would have gone. A plain
`Paragraph` cannot: it paints the stand-in image instead, a magenta box, so that
the slip shows. That stand-in is a one-pixel file in a temporary folder, removed
when the process ends, so a tag is good for the process that wrote it. When no
PDF is at hand, `inline_image` takes the same `width`, `height` and `depth`.

**Each object is written once per document.** A page is copied as a form
XObject, and everything it uses — fonts, images, graphics states — object by
object, the streams byte for byte. Every object is known by a digest of its
content, and one the document already holds is not written again, whichever
file it came from: a page drawn a hundred times is one form, and the fonts that
many formulas share are written once. This is what makes vector the lighter
choice. Measured on a hundred formulas typeset together by LuaLaTeX, cut into
one page each (October 2026): the hundred files weigh 1.8 MB, seven tenths of
it fonts, yet hold only six distinct font streams, 45 kB in all. Thirty-nine
sheets holding all hundred inline come to 407 kB, against 1,087 kB with the
same formulas as 600 dpi PNGs, and build in a quarter of the time.

Refused, with `ValueError`: a rotated page, an encrypted PDF, a page whose
resources refer back to themselves, and an encrypted output document, whose
copied streams reportlab would leave unencrypted. Only the page's drawing comes
across, not its links or annotations.

## Taking elements out of a page

`pdf_elements` lists what a page draws, in the order it draws it: every glyph,
image, painted path and shading, with its box on the page. `keep`, given to
`draw_pdf_page`, decides about each of them, and what it refuses is left out of
the copy. `redact_pdf` does that for every page of a PDF, into a new one:

```python
from reportlab_layout import pdf_elements, redact_pdf

def keep(element):
    if element.kind == "text" and element.font.endswith("Datamatrix"):
        return False                                   # a barcode set as text
    x1, y1, x2, y2 = element.box
    return not (x2 > 40 and x1 < 185 and y2 > 730 and y1 < 742)   # the zone of a number

removed = redact_pdf("payslip.pdf", "payslip-anonymous.pdf", keep)
assert not any(not keep(e) for e in pdf_elements("payslip-anonymous.pdf"))
```

Each element is a `PdfElement`: its `kind` (`"text"`, `"image"`, `"path"` or
`"shading"`), its `box` — `(x1, y1, x2, y2)` in the source page's coordinates,
in points, `y` upwards — and its `page`. A glyph also has its `origin` on the
baseline, its `text` as far as the font tells, its `font`, the `/BaseFont` as
written, subset prefix included, and its `size` on the page. Its box runs along
the baseline from the origin over the glyph's advance, and across from the
font's descent to its ascent; a rotated glyph gets the upright box around it.
An image's box is its placement, a path's the box of its points, widened by
half the line width when it is stroked, a shading's the clipping box it fills.
The elements inside a form are listed one by one, and filtered.

Rules written against another reader's coordinates are best moved onto the
origin, the one point every reader agrees on. pdfplumber's `x0`, `fontname` and
`size` are the element's `box[0]`, `font` and `size`, but its `top` is neither
the box's top nor a fixed distance from the baseline: in Courier-Bold, 7.25 pt
above it at 9 pt and 8.06 pt at 10 pt, in Helvetica 4.76 pt at 6 pt. Count from
the page's own height, not from that of A4 — a payslip from the French state is
864 points high.

**What goes is exactly what was refused.** A glyph goes alone: the glyphs after
it in the same string keep their place, to the hundredth of a point, so a zone
can cut a word. A path goes with its construction — a clipping path stays,
since what it clips stays — and an image with its call. The rest of the page is
drawn as it was, in the same order, in the same fonts.

**Nothing else stays behind.** That is what a redaction needs, and a box drawn
over the original does not do: the text stays under it, and the file keeps
more copies of it.

- The page is copied into a new document: the source's XMP metadata, structure
  tree, information dictionary, annotations, form fields, attachments and
  outlines are never read, let alone copied.
- Only the resources the remaining content uses are copied: an image taken
  out does not ride along in the file.
- Marked content loses its `ActualText`, `Alt` and `E` entries, which can
  repeat the text in clear.
- A font that cannot be measured is refused with `ValueError` rather than
  guessed — vertical writing, a composite font whose CMap is not
  `Identity-H`, a simple font without `/Widths` that is not one of the
  fourteen standard ones — since one wrong width shifts every glyph after it.

What stays is the font programs: a subset embedded for the page keeps the
glyphs it was made with, and its `ToUnicode` map their characters — which
characters, not where nor in what order. An image is kept or taken out whole;
its pixels are never masked. Text turned into outlines is a path. Check the
output before sharing it, with `pdf_elements` or another reader's text
extraction: checked on four hundred formulas typeset by LuaLaTeX, cut in half,
neither `pdf_elements` nor poppler's `pdftotext` finds a glyph of the half taken
out, and the glyphs kept have not moved.

## Markdown with formulas

A text written in Markdown, its formulas in LaTeX between dollars — the kind a
site shows with markdown-it and KaTeX — goes on the page with `draw_markdown`.
It flows from the cursor over as many pages as it takes, like the other
`draw_*` calls, and returns a `Box`. It takes the `markdown` extra, and the
`texformules` extra to typeset the formulas with LaTeX:

```bash
pip install "reportlab_layout[markdown,pdf,texformules]"
```

```python
from reportlab_layout import PDFMaker, make_stylesheet
from reportlab_layout.texmath import TexFormulas

formulas = TexFormulas(preamble=r"\usepackage{amsmath,siunitx}")
with PDFMaker("solution.pdf", stylesheet=make_stylesheet()) as doc:
    doc.draw_markdown(text, formulas=formulas, base="figures")
```

[`examples/markdown.py`](https://github.com/antnardo/reportlab_layout/blob/main/examples/markdown.py)
sets a worked solution that way. Its one wrong formula is written as it stands,
and the run prints why:

```text
formula $\frac{1}{2$: “$” never closed; “{” of “\frac” never closed
```

![A worked solution set from Markdown, its formulas typeset by LaTeX](img/markdown.png)

### What it reads

The text is read by markdown-it-py in CommonMark, with tables, strikethrough
and the `dollarmath` plugin of mdit-py-plugins, `$$…$$` allowed inside a line:
the reading a site built on markdown-it gives it, so that the PDF and the page
cut the text the same way — and two common extensions, fenced blocks (`:::`)
and bracketed spans (`[…]{…}`), for [classes](#classes-centred-grey-smaller).
Raw HTML is not interpreted; it is written as text.

| Markdown | On the page |
| --- | --- |
| `# …` to `###### …` | a heading, kept on the page of the block after it |
| a paragraph | a paragraph; a single line break is a space, two spaces or `\` at the end of a line break it |
| `**bold**`, `*italic*`, `~~struck~~` | `<b>`, `<i>`, `<strike>` — a TrueType family needs [`register_font_family`](#truetype-fonts) |
| `` `code` `` | the font of the code blocks, on a grey ground |
| `[text](url)` | a link, in `link_color` |
| `$…$` | a formula on the baseline, its depth below it |
| `$$…$$`, on its lines or inside a paragraph | a formula centred on a line of its own; `$$…$$ (1)` puts `(1)` flush right on its baseline |
| ```` ``` ```` blocks, indented code | preformatted, unbroken lines |
| `-`, `*`, `1.`, nested | lists, bullets changing with the depth, numbers from the first item's |
| `> …` | a quotation, indented, a rule down its left |
| a table | a table, its heading row in bold and repeated on every page, each column aligned as its `:---:` says |
| `![alt](path)` | alone in its paragraph, an image centred and no wider than the text; inside a sentence, on the baseline |
| `---` | a rule across the width |
| `::: center` … `:::` | the blocks inside, [as the class says](#classes-centred-grey-smaller) |
| `[text]{.gray}` | the words inside, as the class says |

An image path is relative to `base`, the current folder by default. A one-page
PDF is laid down as [vector drawing](#pdf-pages-as-vector-drawing), any other
file as an image, a pixel to a point unless it is too wide. An address
(`https://…`) is not fetched.

### The formula composer

This package typesets no formula: no renderer that does without LaTeX knows
the macros of a real preamble, and it depends on no TeX. `formulas=` is a
*composer*, any callable that receives the list of the text's distinct
formulas and returns one result for each, in the same order:

```python
from reportlab_layout import MathFragment

def composer(fragments: Sequence[MathFragment]) -> Sequence[TypesetMath]: ...
```

A `MathFragment` holds `latex`, the formula without its dollars as written, and
`display`, true for `$$…$$`; its `source` puts the dollars back. A result has
the attributes of the `TypesetMath` protocol, any object does:

| Attribute | What it says |
| --- | --- |
| `file` | a one-page PDF or an image, told apart by their content; `None` refuses the formula |
| `width`, `height` | the total size of its box, in PDF points |
| `depth` | how far below the baseline the box reaches |
| `size` | the type size it was typeset at: the formula is scaled to its line's, a heading's included |
| `error` | why it is refused |

The composer is called **once per text**, with every formula at once, so that
one that compiles does it in a single batch. A displayed formula wider than the
text is scaled down to fit, its label included.

**`TexFormulas`**, in `reportlab_layout.texmath`, is a composer built on
[texformules](https://pypi.org/project/texformules/), which typesets the
missing formulas with a real LaTeX and the preamble given, in one compilation,
and keeps each in a cache as a one-page PDF and a PNG with its baseline:

```python
TexFormulas()                                  # a FormulaBook on default_cache(), amsmath, amssymb, siunitx
TexFormulas(preamble=r"\input{mymacros}")      # FormulaBook's keywords: preamble, engine, size, dpi…
TexFormulas(FormulaBook(cache), vector=False)  # a book of your own; the PNG rather than the PDF
```

Each formula is first read by latexdetok, through texformules: one whose `$` or
brace is left open never reaches LaTeX, where it would swallow the rest of the
batch; it is refused with what latexdetok saw. One LaTeX rejects is refused with
LaTeX's message, preceded by what latexdetok sees wrong in it, if anything. The
lines of a displayed formula are joined, their `%` comments removed, and
`$$…$$` is set in `\displaystyle`. The `texformules` extra needs Python 3.13
and a TeX distribution on the `PATH`; without TeX, every formula is refused
with the reason.

### What could not be set

A formula the composer refuses — or every formula, without a composer — is
written as it stands, dollars included, in the font of inline code. An image
whose file is missing or unreadable, or that is an address, is written as its
alternative text in brackets. Neither stops the document: each is logged as a
warning, on the `reportlab_layout.markdown` logger, and appended to
`doc.markdown_problems`, a list of `MarkdownProblem(kind, source, message)` —
`kind` is `"formula"`, `"image"` or `"class"` (a class name the text uses and
the classes do not hold, ignored), `source` what the text says.

```python
for problem in doc.markdown_problems:
    print(f"{problem.kind} {problem.source}: {problem.message}")
```

### The style of each element

`styles=MarkdownStyles(…)` gives each element its style, a `ParagraphStyle` or a
name in the document's stylesheet:

| Field | Default | For |
| --- | --- | --- |
| `paragraph` | `"BodyText"` | the paragraphs, and the base of the fallbacks |
| `headings` | `"Heading1"` … `"Heading6"` | one per level |
| `code` | `"Code"` | the code blocks; its font is inline code's too |
| `quote` | `"Quote"` | the paragraphs of a quotation |
| `item` | `"List Item"` | the paragraphs of a list item; the bullets take its font |
| `cell`, `header` | `"Table Cell"`, `"Table Header"` | the cells of a table, and of its heading row |
| `display` | `"Display"` | displayed formulas and images: their space around, the label's font |
| `code_background` | `"#eeeeee"` | behind inline code; `None` for none |
| `link_color` | `"#1a5fb4"` | the links |
| `rule_color`, `rule_width` | `"#999999"`, `0.5` | `---`, the lines of a table, the bar of a quotation |
| `list_indent` | `18` | the indent of a list's text, in points, at every level |
| `bullets` | `("•", "–", "◦")` | the bullets of each depth, in turn |
| `quote_indent` | `14` | the indent of a quotation, in points |
| `classes` | `MARKDOWN_CLASSES` | what each class name does; see below |
| `box_padding` | `6` | between the frame of a `box` and what it holds, in points |

`make_stylesheet()` defines the five names reportlab lacks — `Quote`,
`List Item`, `Table Cell`, `Table Header`, `Display` — derived from `BodyText`.
With a sheet of your own that lacks a name, the element falls back on a style
derived from `paragraph`, so a text always sets.

### Classes: centred, grey, smaller

A class changes the look of a passage without leaving Markdown. It takes the
syntax Pandoc, markdown-it-container and markdown-it-attrs share, rather than
tags of this package's own, so that a text keeps meaning the same thing
elsewhere: a fenced block around blocks, a bracketed span inside a line.

```markdown
::: center
## Exercise 2
:::

The speed is fourteen metres per second [(rounded)]{.gray .small}.

::: {.right .gray}
Marked out of 4
:::
```

| Class | Does |
| --- | --- |
| `left`, `center`, `right`, `justify` | align the paragraphs, headings, images and formulas of a block |
| `gray`, `red`, `green`, `blue` | set the text in `#777777`, `#c62828`, `#2e7d32`, `#1565c0` |
| `small`, `large` | set it at 0.85 or 1.2 times its size, its formulas too |
| `underline` | underlines it |
| `mark` | highlights it, on `#fff176` |
| `box` | frames a block, `box_padding` inside the frame; a box taller than the page splits between its blocks, each part framed |
| `newpage` | starts a block on a new page — `::: newpage` then `:::` alone is a page break |

`{color=…}` sets a colour once, without a class: `::: {.right color=#2e7d32}`
around a block, `[a word]{color=red}` or `[a word]{color="#2e7d32"}` in a line —
there, a colour that starts with `#` takes quotes, which markdown-it-attrs
needs. A page break is the action a reportlab document template knows,
`pageBreak`: `draw_markdown` turns the page for it, unless the page is still
empty, and a `SimpleDocTemplate` given the flowables of `markdown_flowables`
turns it too.

A block takes one class or several, `::: center` or `::: {.center .gray}`, and
holds any blocks: paragraphs, lists, tables, other blocks. A block inside
another needs a longer fence outside — `::::` around `:::`. Classes given
together or nested add up: the inner alignment and colour win, the scales
multiply; a frame and a page break belong to the block that asks for them. An
alignment acts on paragraphs, headings, images and formulas, not on lists,
tables and code, which keep theirs: a centred list item would leave its bullet
behind on the left. Inside a line, an alignment, a box or a page break has
nothing to act on, and is reported. A name the classes do not hold is reported
too, and the text set as if it were not there; so is a colour that is not one,
or an attribute other than `color`.

Each class is a `MarkdownClass` — `alignment`, `color`, `scale`, `underline`,
`highlight`, `box` (the colour of a frame), `page_break` — and
`MarkdownStyles(classes=…)` says which names a text knows. Start from
`MARKDOWN_CLASSES` to add classes or names of your own:

```python
from reportlab_layout import MARKDOWN_CLASSES, MarkdownClass, MarkdownStyles

classes = {**MARKDOWN_CLASSES, "gris": MARKDOWN_CLASSES["gray"], "alert": MarkdownClass(color="#c62828")}
doc.draw_markdown(text, styles=MarkdownStyles(classes=classes))
```

### In a frame or in columns

`markdown_flowables(text, …)` returns the flowables `draw_markdown` lays down,
with the same `stylesheet`, `styles`, `formulas`, `base` and `problems` (a list
to append to), and the `width` they will be set in, which sizes images and
tables. Pass them through `keep_with_next` so that a heading stays with its
text, then to [`draw_columns`](#columns) or a [frame](#frames).

`draw_markdown` breaks pages whatever `auto_page_break` says, as `draw_columns`
does. A heading moves to the next page with the block after it; a block taller
than what is left splits — a paragraph between two lines, a list between two
items, a quotation between two of its blocks, a table between two rows. The box
returned spans the text on the page where it ends, across the content width,
and the cursor stands under it.

## A tag at the end of a paragraph

`TaggedParagraph` sets a tag flush right on the last line, as LaTeX does with
`\hfill` at the end of a paragraph: the points of an exam question, a
reference, a page number. When the last line has no room left, the tag goes on
a line of its own, still flush right.

```python
from reportlab.lib.styles import ParagraphStyle
from reportlab_layout import TaggedParagraph

points = ParagraphStyle("points", fontName="Courier-Bold", fontSize=7)
question = TaggedParagraph("Show that the energy is conserved.", doc.stylesheet["Body"], tag="(2 pts)", tag_style=points)
doc.draw(question)
```

The tag is markup, in its own style — the paragraph's by default. `gap` is the
least room kept between the text and the tag, half the type size by default.
The paragraph splits across columns and pages as any other; the tag goes with
its last part. It builds on `InlineParagraph`, so inline images are welcome, and
a bullet too: with `bulletAnchor="end"`, the bullet hangs flush right in the
indent, as a LaTeX `\item[label]` does.

The text is meant to be aligned left or justified: a centred or right-aligned
last line has no free end for the tag.

## Annotations a reader can move

What the canvas draws becomes part of the page: a reader can neither move it nor
remove it. Drawn inside `doc.annotation(...)`, the same drawing becomes a PDF
annotation instead — an object lying on top of the page, which still prints
with the page, and which a reader with an annotation editor lets its user drag
aside or delete. The stamps and notes a corrector puts on a scanned copy are the
case in point:
[`examples/annotations.py`](https://github.com/antnardo/reportlab_layout/blob/main/examples/annotations.py)
marks a copy that way, with a score, ticks, a comment, a see-through highlight
and a sketch.

```python
with doc.annotation(x, y, width, height, contents="unit?", author="corrector"):
    # A stroke straddles its path: kept half a line width inside the rectangle,
    # it is not clipped
    doc.draw_round_rect(x + 0.5, y + 0.5, width - 1, height - 1, radius=3,
                        fill="white", stroke="red", line_width=1)
    doc.draw_string("unit?", x + 4, y + 6, color="red")
```

The rectangle is in canvas coordinates, in points, and so is everything drawn
inside the block, on the same page: the drawing lands exactly where it would
have landed on the page, and what falls outside the rectangle is clipped — the
outer half of a border drawn on the rectangle's own edge too. Any `draw_*` call
works there, images and paragraphs included. `contents` is the text a reader
lists in its comments panel, `author` the name it shows beside it; both take
any Unicode text. See-through colours, shadings and spot colours work as on the
page: reportlab leaves them out of what a form declares it uses, so the block
declares them itself — in 1.9.0 a see-through colour came out opaque.

A reader shows the annotation exactly as drawn. reportlab's own annotation
classes carry only a text, and leave the look to the reader, which draws a
FreeText in its own font and a Stamp as a generic icon; here the drawing travels
with the annotation as its appearance (a form XObject in `/AP`), and only the
object moves. It is a `/Stamp`, the subtype that needs nothing but its rectangle
and that no reader redraws from a font of its own.

What the engines behind the common readers make of it, checked on the output of
`examples/annotations.py` in October 2026:

| Engine | Readers built on it | Shows it as drawn | Moved and deleted, then saved |
| --- | --- | --- | --- |
| Acrobat | Acrobat, Acrobat Reader | yes, each one listed with its text and author | moved and deleted with the mouse |
| pdf.js 6.3 | Firefox | yes | its editor takes each annotation as an image it can move and delete |
| PDFKit | Preview, Safari, iOS | yes | moved and deleted with the mouse in Preview |
| pdfium | Chrome, Edge, Android | yes | through pdfium: the drawing kept |
| poppler | Evince, Okular, `pdftoppm` | yes | not tried |
| MuPDF | SumatraPDF, `mutool` | yes | not tried |
| Ghostscript | print pipelines | yes, printing included | — |

Whether a reader lets its *user* move an annotation is up to its interface, not
its engine: of the editors, Acrobat's, Preview's and Firefox's were tried.

A block that raises adds nothing, and the page goes on as before. A block may
neither start a new page nor save the document, and blocks do not nest: all
three raise `RuntimeError`. A flowing call inside the block that runs out of
page — a `draw_paragraph` with `auto_page_break` — raises the same way.

Text extractors do not agree on annotations: `pdftotext` reads the text drawn in
one, pypdf's `extract_text` does not, nor does pdfium's text API until the page
is flattened (`FPDFPage_Flatten`). Check what an annotation holds by rendering
the page, or by reading its appearance stream.

## A flowable of your own

A row reportlab has no flowable for — a mark drawn as a bar, a legend whose
entries are drawn shapes — is a `Flowable` subclass: `wrap` says how big it is,
`draw` draws it. `PaintedFlowable` lets it draw with the painters a document
has, rather than with the bare canvas:

```python
from reportlab_layout import PaintedFlowable, TextMetrics


class MarkBar(PaintedFlowable):
    def __init__(self, label: str, fraction: float, text: str) -> None:
        super().__init__()
        self.label, self.fraction, self.text_value = label, fraction, text

    def wrap(self, available_width: float, available_height: float) -> tuple[float, float]:
        self.width, self.height = available_width, 18
        return self.width, self.height

    def paint(self) -> None:
        bar_x, bar_width = 0.3 * self.width, 0.5 * self.width
        self.text.draw(self.label, 0, 9, valign="cap")
        self.shapes.round_rect(bar_x, 5, bar_width, 8, radius=4, fill="#e0e0e0", stroke=None)
        self.shapes.round_rect(bar_x, 5, self.fraction * bar_width, 8, radius=4, fill="#1565c0", stroke=None)
        self.text.draw(self.text_value, self.width, 9, halign="right", valign="cap")


doc.draw(MarkBar("Mechanics", 0.7, "14 / 20"))
```

In `paint`, `self.text` is a `TextPainter`, `self.shapes` a `ShapePainter`, and
`self.image(source, x, y, width=…)` draws an image — a path, bytes, a Pillow
image, transparency kept — all in the flowable's own coordinates, from its
lower-left corner. `self.place(flowable, x, y, width)` wraps another flowable
in `width` — a paragraph beside a label, in a row — draws it with its lower-left
corner at `(x, y)` and returns its box. So the anchors work inside a flowable as
on a page: a label
centred on its capitals with `valign="cap"` rather than on `0.35 × size`, a
faux bold with `outline=`. Each call isolates its state: a fill colour or a
text render mode set for one stamp does not carry over to the next drawing.

`wrap` stays reportlab's, written as for any flowable, with `TextMetrics` to
measure what the flowable will hold — `TextMetrics.of_font(font, size)` when
the font and the size are kept apart. Style names given to `self.text` resolve
against `stylesheet`, a class or instance attribute, the shared sheet when it
is left to `None`.

## Styles

```python
from reportlab_layout import make_stylesheet, add_style, STYLES
```

`make_stylesheet()` returns a **fresh** sheet each call: reportlab's, plus
`Left`, `Right`, `Centered`, `Justify`, `Small`, `Footer`, `Heading1 Centered`
and `Heading1 Left`.

`STYLES` is a module-level shared sheet. Handy in a script, dangerous in a
library: two modules adding the same name to it collide. As soon as a document
has styles of its own:

```python
styles = make_stylesheet()
add_style(styles, "Banner", parent="Heading1", fontSize=24, leading=28)
add_style(styles, "Fineprint", parent="Small", textColor="#555555")

doc = PDFMaker("output.pdf", stylesheet=styles)
doc.draw_paragraph("Document title", "Banner")
```

`add_style` replaces an existing style rather than raising `KeyError` — a
re-imported module no longer breaks. `replace=False` restores reportlab's
behaviour.

Anywhere a style is expected you may give its name, a `ParagraphStyle`, or
`None` for `Normal`.

## Header and footer

Redrawn on every page, without touching the cursor.

```python
doc.set_footer(doc.make_paragraph("Revision of 25 August 2026", "Right"))
doc.set_header([logo, doc.make_paragraph("Acme Ltd", "Centered")])
```

Both live in the margins, which leaves the content area to the flow. The header
stands on the top edge of the content area, in the top margin. The footer hangs
from its bottom edge, in the bottom margin. The cursor starts right under the
header. Both are drawn by `new_page()` and by `save()`.

```text
┌──────────────────────────────┐
│ top margin       HEADER      │
├──── top of the content ──────┤ ← the cursor starts here
│ the flow                     │
├──── bottom of the content ───┤
│ bottom margin    FOOTER      │
└──────────────────────────────┘
```

So the margins are all the room they get. Give the header a `top` margin tall
enough for it, and the footer a `bottom` margin: anything that sticks out past
the edge of the page is logged as a warning, once per document. The gap between
them and the content comes from their style: the header's `spaceAfter`, the
footer's `spaceBefore`.

```python
styles = make_stylesheet()
add_style(styles, "Header", parent="Small", spaceAfter=6)

doc = PDFMaker("output.pdf", top=25, stylesheet=styles)
doc.set_header(doc.make_paragraph("Acme Ltd — quarterly report", "Header"))
```

A paragraph in the header stands on its descenders, not on the bottom of its
block. reportlab leaves only `leading − size` under a paragraph's last baseline:
2 pt in 10/12, where the descenders reach 2.07 pt down, and nothing at all when
the text is set solid. The header rises by the difference, so that its descent
line stands `spaceAfter` above the content: by 0.07 pt in 10/12, by 3.3 pt in
Helvetica 16/16. Under a loose leading the block already clears them, and
nothing moves.

The descent is the one the font declares, the one `draw_string` anchors
`bottom` on. The glyphs a viewer draws can reach a hair lower, and a rule drawn
on the top edge of the content area, such as the top border of a table laid
first, sticks out above it by half its width: a header right against it still
touches it. Give the header a `spaceAfter` of a few points there.

When a header or footer holds several flowables, they all line up on the same
edge instead of stacking. That is how a logo on the left and a centred title
share one band. Their paragraphs share a baseline — the last line's in a header,
the first line's in a footer — set as far from the content as the one that needs
it most, so that a heading and a line of small print side by side read as one
line. Anything else, an image or a table, keeps its block against the edge.

`doc.header` and `doc.footer` are plain lists; you may assign to them directly.
`new_page` and `save` call `draw_header_footer` for you; call it yourself only
to stamp a band onto a page you are closing by hand.

## Pagination

```python
doc.new_page()      # draws header and footer, turns the page, resets the cursor
doc.page            # current page number
```

Every page opened is a page of the PDF, drawn on or not: a `new_page` after the
last drawing ends the document with a blank page — the blank verso of a
two-sided print, say. reportlab's own canvas drops an empty last page;
`save` writes it.

With `auto_page_break=True`, an element that would overflow the bottom margin
starts a new page before it is laid down.

```python
doc = PDFMaker("output.pdf", auto_page_break=True)
```

It moves whole: a paragraph that a page can hold is never split, and the room
it leaves at the foot of the page stays empty. To break a long text where the
page ends, lay it with `draw_columns(story, columns=1)`, which splits it. To
move a heading to the next page with the paragraph under it, lay the two as
[one block](#several-flowables-as-one-block).

An element taller than the content area, which no page could hold, is split
instead: from the cursor, over as many pages as it takes — a paragraph between
two lines, a table between two rows, repeating its `repeat_rows`. `draw` returns
the box of the last part, and the cursor carries on under it. A block that
cannot split, such as an image or a table row taller than the page, is laid at
the top of a page anyway, overflowing it, and a warning goes to the log. Inside
a list, a Markdown quotation or a `box`, it overflows alone: what follows it goes
on the next page.

`page_break=False` on one call disables the break for that element;
`page_break=True` enables it even if the document did not ask for it.

The break only happens in flow mode: an element given an explicit position lands
where you said.

## Frames

A frame is a fixed-height box reportlab fills on its own, handling the wrapping,
and stops filling once it is full.

```python
doc.new_frame(height=60, wscale=0.5, show_boundary=True)
leftover = doc.frame_paragraph("Some text that wraps inside the box.")
doc.frame_image("logo.png", width=30 * mm)
doc.frame_space(1)
```

Whatever did not fit is **returned** by the call and reported in the logs,
rather than vanishing silently. `new_frame` moves the cursor down by the frame's
height.

`doc.draw_frame(story, space=0)` writes a list of flowables in one go.

## Columns

`draw_columns` flows a story over columns, from the cursor, onto as many pages
as it takes:

```python
story = [doc.make_paragraph(text, "Body") for text in answers]
box = doc.draw_columns(story, columns=2, gap=5)
doc.draw_paragraph("Below the columns, across the whole width.")
```

`gap` is the space between two columns, in `unit`. Every page but the last is
filled down to the bottom margin, then a new page is opened, header and footer
drawn as usual. On the last page, the columns are **balanced**, as LaTeX's
`multicols` balances them: the lowest height at which the rest of the story
still fits, so they end level rather than one full and one short. The cursor
then moves under them, and the box they cover on that page is returned.
`balance=False` fills the first column first, to the bottom of the page.

- Space before and after is kept as a frame keeps it: none at the top of a
  column, none counted at its bottom.
- A `FrameBreak` in the story ends its column; a `KeepTogether` moves its
  content to the next column when it does not fit in what is left of this one.
  One that no column can hold, met at the top of a page, lets its content
  split over the columns, as if it were not grouped.
- A flowable whose style asks `keepWithNext` — a heading — stays with the next
  one, as in a `SimpleDocTemplate`: platypus does that in its document
  template, so the columns bind such runs themselves (`keep_with_next`).
- When nothing fits in what is left of the page, the columns start on the next
  one.
- A flowable that cannot split and is taller than a whole column is laid down
  anyway, overflowing it, and reported in the log: neither lost, nor an endless
  loop. Inside a list, a Markdown quotation or a `box`, it overflows alone, and
  what follows it goes in the next column.
- A flowable narrower than its column is placed by its own `hAlign`, as in a
  platypus frame. reportlab gives a table and an image `"CENTER"`, so they come
  out centred in the column, where `draw` sets them against the left margin;
  set `table.hAlign = "LEFT"` to keep them there.
- With a single column, `draw_columns` splits a paragraph or a table where the
  page ends, heading rows repeated, rather than moving it whole to the next
  page as `draw` does.

The balanced height is found by trying heights, a dozen times or so. The trials
only wrap and split the flowables: nothing is drawn until the last, and an image
is not loaded at every trial. `pack_columns` and `balanced_height`, which do the
work, are public, for columns inside a frame of your own.

### Packing columns yourself

```python
from reportlab_layout import balanced_height, pack_columns

height = balanced_height(doc.canvas, story, width, room, columns=2)
packing = pack_columns(doc.canvas, story, width, height, columns=2)
for placement in packing.placements:
    placement.flowable.drawOn(doc.canvas, x + placement.column * pitch, y - placement.bottom)
```

`pack_columns` draws nothing: it wraps the flowables, splits them where a column
ends, and returns a `Packing`.

| `Packing` | |
| --- | --- |
| `placements` | the flowables that fit, each as a `Placement` |
| `rest` | what is left over, for the next page |
| `height` | the depth the lowest flowable reaches, its space after left out |

| `Placement` | |
| --- | --- |
| `flowable` | the flowable, already wrapped — and split, where it had to be |
| `column` | which column it landed in, counting from 0 |
| `top` | the depth of its top below the top of the columns |
| `width`, `height` | what it wrapped to |
| `bottom` | `top + height`, for convenience |

Both are frozen dataclasses. Depths grow downwards, like the cursor's, so a
canvas ordinate is `top_of_the_columns - placement.top`.

`overflow=True` lays down a flowable that cannot split and does not fit an empty
column anyway, rather than leaving it in `rest` for ever — what `draw_columns`
does for columns as tall as the page. A `KeepTogether`, which has nothing to
draw, gives way to its flowables there instead.

## Page "x of y" numbering

Since the page count is only known at the end, you need a canvas that records
the pages and replays them. `NumberedCanvas` does, and a `PDFMaker` takes it as
its `canvasmaker`, as a platypus template does:

```python
from reportlab_layout import NumberedCanvas, PDFMaker

with PDFMaker("output.pdf", auto_page_break=True, canvasmaker=NumberedCanvas) as doc:
    doc.draw_paragraph(text)
```

```python
from reportlab.platypus import SimpleDocTemplate

SimpleDocTemplate("output.pdf").build(story, canvasmaker=NumberedCanvas)
```

It also works as a standalone canvas, with no `DocTemplate` — that is the
difference from the recipe that circulates, which silently loses the last page
in that case.

The folio is set flush right, its end 15 mm from the right edge of the page and
its baseline 10 mm above the bottom, whatever the page size. To change how it
looks:

```python
class Folio(NumberedCanvas):
    folio_inset = (20 * mm, 8 * mm)      # from the bottom-right corner of any page
    folio_font = ("Helvetica-Oblique", 8)
    folio_label = staticmethod(lambda page, total: f"— {page} / {total} —")
```

`folio_position = (x, y)` pins the end of the folio to one point instead, on
every page. Or override `draw_folio(page, total)` for full control.

The canvas draws the folio outside the document's layout, and knows nothing of
its footer: leave it room in the bottom margin. "Page x" alone needs no special
canvas. `draw_header_footer` runs as each page closes, `doc.page` still that
page's number, so a subclass can rebuild its footer there:

```python
class Report(PDFMaker):
    def draw_header_footer(self):
        self.set_footer(self.make_paragraph(f"Page {self.page}", "Right"))
        super().draw_header_footer()
```

`doc.canvas` may also be replaced after construction, before anything is drawn:
`draw_string`, `draw_rect` and the other painters follow it onto the new canvas.

## Debugging a layout

`show_boundaries=True` at construction, or `show_boundary=True` on one call,
outlines the box of every element laid down.

The package logs through `logging` and never prints:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

`reportlab_layout.document` emits page changes and frame creations at `DEBUG`.
At `WARNING` it reports what a viewer would not show you:

- an element laid by `draw` — in flow, relative or absolute — that runs past an
  edge of the page, with the page and the distance:
  `Table runs off page 1: 440.0 pt past its bottom edge`;
- a header taller than the top margin, or a footer taller than the bottom one,
  once per document rather than once per page.

The shapes and strings drawn straight onto the canvas — `draw_string`,
`draw_rect` and the like — are not watched: a background may bleed off the page
on purpose. `reportlab_layout.frames` reports a frame's overflow at `WARNING`.
`reportlab_layout.columns`, which splits the blocks `draw` spreads over pages as
well as the columns, reports a flowable that cannot split and overflows the
column it is laid in: `Image is 900.0 pt tall and cannot split: it overflows a
756.9 pt column`.

## Migrating from `pdf_maker`

This package grew out of a private module called `pdf_maker`. If you are coming
from it, the API moved to `snake_case` and several signatures changed.

| Before | After |
| --- | --- |
| `from pdf_maker import …` | `from reportlab_layout import …` |
| `PDFMaker(f, fontsize=, verbose=, showboundaries=, autobreak=)` | `PDFMaker(f, font_size=, show_boundaries=, auto_page_break=)` (no more `verbose`: `logging`) |
| `self.c` | `self.canvas` |
| `self.cursor` (a float) | `self.cursor.depth` |
| `self.coord()` | `self.cursor_point`, `self.cursor_y` |
| `activewidth`, `activeheight` | `content_width`, `content_height` |
| `activebottom`, `bottomheight` | `bottom_depth`, `remaining_height` |
| `self.foot`, `self.head` | `self.footer`, `self.header` |
| `self.space` | `self.default_space` |
| `self.today` | gone — formatting a date is the caller's business |
| `savePDF()` | `save()` |
| `newPage()`, `addSpace()`, `addcursor(h)` | `new_page()`, `add_space()`, `advance(h)` |
| `setMeta()` | `set_metadata()` |
| `getParagraph/getTable/getSpace` | `make_paragraph/make_table/make_spacer` |
| `drawParagraph/drawTable/drawImage` | `draw_paragraph/draw_table/draw_image` |
| `drawCenteredLine`, `drawRect`, `drawRectRounded` | `draw_centered_line`, `draw_rect`, `draw_round_rect` |
| `set_style(n, size=, rgb=)` | `apply_style(n, scale=, color=)` |
| `drawStringCenterH(x, y, s, …)` | `draw_string(s, x, y, halign="center")` |
| `drawStringCenterHV(x, y, s, …)` | `draw_string(s, x, y, halign="center", valign="cap")` |
| `drawStringCenterHVVertical(x, y, s, …)` | `draw_string(s, x, y, halign="center", valign="cap", angle=90)` |
| `drawStringLeftCenterV(x, y, s, …)` | `draw_string(s, x, y, valign="cap")` |
| `topage=True` | `absolute=True` |
| `w=`, `h=`, `colwidth=` | `width=`, `height=`, `col_widths=` |
| `fillRGB=`, `strokeRGB=`, `lw=`, `round=` | `fill=`, `stroke=`, `line_width=`, `radius=` |
| `imspecs()`, `get_image(…, largeur=)` | `image_spec()`, `load_image(…, width=)` |
| `drawParagraph` returned `(p, (x, y, w, h))` | every method returns a `Box` |
| the shared global `styles` | `make_stylesheet()`, passed via `stylesheet=` |

Two changes will not show up when re-reading the code:

- **Vertically centred text moves up** by about 20% of the type size. That is
  the correction; any positions hand-tuned to compensate for the old offset need
  revisiting. Short labels should move to `valign="cap"` and lose their `dy`.
- **`before=` is now in `unit`** everywhere. It used to be in `unit` for
  positioning and in points for advancing the cursor, which shifted everything
  that followed.

## Every name the package exports

Everything below comes straight from `reportlab_layout`. Most of it you reach
through a `PDFMaker`, which wraps the painters and the factories; the rest is
there for the times you want a piece on its own.

```python
from reportlab_layout import PDFMaker, make_stylesheet, add_style
```

### reportlab's own names

The package hands on the reportlab names its public signatures take or return,
so that a document needs no import from reportlab for them. They are
reportlab's own objects, not copies: `reportlab_layout.ParagraphStyle is
reportlab.lib.styles.ParagraphStyle`, and the two mix freely.

| Name | Why it is here |
| --- | --- |
| `ParagraphStyle`, `StyleSheet1` | what a `StyleLike` and a stylesheet are |
| `Color` | what `to_color` returns and a `ColorLike` may be |
| `Flowable` | what `draw` lays; `PaintedFlowable` derives from it |
| `Drawing` | what `qr_drawing` returns, and what `draw` lays a vector drawing as |
| `mm`, `cm`, `inch` | values for a document's `unit`, millimetres by default |

The rule is that one, and a test holds it: no other name of reportlab comes
through. `HexColor` is not needed (`to_color("#b3261e")`), a `Spacer` comes
from `doc.make_spacer`, and what lies deeper — the shapes of
`reportlab.graphics`, `ImageReader`, the canvas itself — is imported from
reportlab where it is really used. Such an import then says something: the code
reaches past the package, and that is worth a look.

### The document

| Name | What it is | Where |
| --- | --- | --- |
| `PDFMaker` | a document built page by page, with a flow cursor | [Creating a document](#creating-a-document) |
| `OutputLike` | what `PDFMaker` takes as its output: a path or a file object | [Writing into memory](#writing-into-memory) |
| `Writable` | the protocol a file object has to meet — a `write` taking bytes | [Writing into memory](#writing-into-memory) |
| `NumberedCanvas` | a canvas that stamps "page x of y" once the count is known | [Page "x of y" numbering](#page-x-of-y-numbering) |
| `__version__` | the installed version, as a string | |

### Geometry

| Name | What it is | Where |
| --- | --- | --- |
| `PageGeometry` | page size and margins, and the content area they leave | [The two coordinate systems](#the-two-coordinate-systems) |
| `Margins` | the four margins, in points; `Margins.build` takes them in `unit` | [The two coordinate systems](#the-two-coordinate-systems) |
| `Cursor` | the writing depth, behind `doc.cursor` | [The cursor](#the-cursor) |
| `Box` | the rectangle a drawing occupied, returned by every call | [Laying down flowables](#laying-down-flowables) |
| `resolve_pagesize` | a name such as `"A4"`, or a pair, to a `(width, height)` in points | [Creating a document](#creating-a-document) |

### Text and its metrics

| Name | What it is | Where |
| --- | --- | --- |
| `TextPainter` | draws anchored strings, behind `doc.text` and `doc.draw_string` | [Drawing text](#drawing-text) |
| `PaintedFlowable` | a flowable of your own, drawn with the painters | [A flowable of your own](#a-flowable-of-your-own) |
| `TextMetrics` | a style's metrics at a given scale, and the anchor arithmetic | [Font metrics](#font-metrics) |
| `string_width` | the width of a string in a style | [Font metrics](#font-metrics) |
| `split_lines` | the lines a text breaks into at a width, no-break spaces kept | [The lines of a text](#the-lines-of-a-text) |
| `font_ascent`, `font_descent` | how far a style reaches above and below the baseline | [Font metrics](#font-metrics) |
| `font_height` | the height of its em box, `ascent - descent` | [Font metrics](#font-metrics) |
| `cap_height` | the height of its capitals | [Font metrics](#font-metrics) |
| `baseline_offset` | what to subtract from a target centre to get the baseline | [`middle` or `cap`?](#middle-or-cap) |
| `register_font_family` | registers a TrueType family so `<b>` and `<i>` switch faces | [TrueType fonts](#truetype-fonts) |

The metric functions are shortcuts onto `TextMetrics`; reach for the class
when you want several figures at once, since it computes them from one lookup.

### Styles and colours

| Name | What it is | Where |
| --- | --- | --- |
| `make_stylesheet` | a fresh stylesheet, extended with the usual alignments | [Styles](#styles) |
| `add_style` | adds or replaces a style derived from a parent | [Styles](#styles) |
| `STYLES` | the shared default stylesheet — convenient, and a trap in a library | [Styles](#styles) |
| `StyleLike` | a style, its name, or `None` for `Normal` | [Styles](#styles) |
| `resolve_style` | turns any of those three into a `ParagraphStyle` | [Styles](#styles) |
| `ColorLike` | a `Color`, a CSS name, `"#rrggbb"` or `"#rrggbbaa"`, or a tuple in `0..1` | [Shapes](#shapes) |
| `to_color` | turns any of those into a reportlab `Color` | [Shapes](#shapes) |

### Shapes, images and frames

| Name | What it is | Where |
| --- | --- | --- |
| `ShapePainter` | rules, rectangles, ellipses and polygons, behind `doc.shapes` | [Shapes](#shapes) |
| `qr_drawing` | a QR code of a given side, quiet zone included, as a `Drawing` | [QR codes](#qr-codes) |
| `qr_matrix` | the modules of that same code, row by row | [QR codes](#qr-codes) |
| `QR_LEVELS` | the four correction levels, `L` to `H` | [QR codes](#qr-codes) |
| `ImageLike` | what an image may be given as: a path, bytes, an open file, a Pillow image | [Images](#images) |
| `ImageSpec` | where an image comes from and its pixel size, read once | [Images](#images) |
| `image_spec` | reads that size from a file | [Images](#images) |
| `load_image` | an `Image` flowable sized in points, aspect ratio kept | [Images](#images) |
| `inline_image` | the `<img/>` tag of an image standing on the baseline | [Images inside a line](#images-inside-a-line) |
| `PdfPage` | one page of a PDF, read: its bytes, its box, the key that names it | [PDF pages, as vector drawing](#pdf-pages-as-vector-drawing) |
| `PdfSource` | a `PdfPage`, or a PDF to take a page from: path, bytes, binary file | [PDF pages, as vector drawing](#pdf-pages-as-vector-drawing) |
| `pdf_page` | reads a page of a PDF | [PDF pages, as vector drawing](#pdf-pages-as-vector-drawing) |
| `draw_pdf_page` | lays a PDF page down on any canvas, as vector drawing | [PDF pages, as vector drawing](#pdf-pages-as-vector-drawing) |
| `inline_pdf` | the tag of a PDF page standing on the baseline, for an `InlineParagraph` | [PDF pages, as vector drawing](#pdf-pages-as-vector-drawing) |
| `PdfElement` | one glyph, image, path or shading a page draws, and its box | [Taking elements out of a page](#taking-elements-out-of-a-page) |
| `Keep` | the predicate that decides whether an element stays | [Taking elements out of a page](#taking-elements-out-of-a-page) |
| `pdf_elements` | what a page of a PDF draws, element by element | [Taking elements out of a page](#taking-elements-out-of-a-page) |
| `redact_pdf` | a PDF written again without what a predicate refuses | [Taking elements out of a page](#taking-elements-out-of-a-page) |
| `FrameWriter` | fills a reportlab `Frame` and reports what overflowed | [Frames](#frames) |

### Paragraphs and columns

| Name | What it is | Where |
| --- | --- | --- |
| `InlineParagraph` | a paragraph whose lines make room for the images they hold, and that draws inline PDF pages | [Images inside a line](#images-inside-a-line) |
| `TaggedParagraph` | a paragraph with a tag flush right on its last line | [A tag at the end of a paragraph](#a-tag-at-the-end-of-a-paragraph) |
| `pack_columns` | lays a story into columns without drawing anything | [Packing columns yourself](#packing-columns-yourself) |
| `balanced_height` | the lowest height at which a story still fits the columns | [Packing columns yourself](#packing-columns-yourself) |
| `keep_with_next` | binds each `keepWithNext` run to the flowable after it | [Columns](#columns) |
| `Packing` | what `pack_columns` returns: placements, leftovers, height | [Packing columns yourself](#packing-columns-yourself) |
| `Placement` | where one flowable landed: column, depth, size | [Packing columns yourself](#packing-columns-yourself) |

### Markdown

| Name | What it is | Where |
| --- | --- | --- |
| `markdown_flowables` | the flowables of a Markdown text, for a frame or columns | [In a frame or in columns](#in-a-frame-or-in-columns) |
| `MarkdownStyles` | the style of each element of the text | [The style of each element](#the-style-of-each-element) |
| `MarkdownProblem` | a formula refused or an image not found, set as text | [What could not be set](#what-could-not-be-set) |
| `MarkdownClass` | what a class does: alignment, colours, scale, underline, frame, page break | [Classes: centred, grey, smaller](#classes-centred-grey-smaller) |
| `MARKDOWN_CLASSES` | the fourteen classes every text knows | [Classes: centred, grey, smaller](#classes-centred-grey-smaller) |
| `MathFragment` | a formula of the text, as a composer receives it | [The formula composer](#the-formula-composer) |
| `TypesetMath` | what a composer returns for each formula | [The formula composer](#the-formula-composer) |
| `MathComposer` | the composer's type: fragments in, results out | [The formula composer](#the-formula-composer) |

`TexFormulas` lives in `reportlab_layout.texmath`, which imports texformules,
and is not exported by the package itself.

### What `PDFMaker` offers

Its own sections describe these; the list is here so that nothing is hidden.

- **Lifecycle** — `save`, `set_metadata`, `new_page`, and the `with` block.
- **Cursor** — `cursor_y`, `cursor_point`, `remaining_height`, `advance`,
  `add_space`, `reset_cursor`.
- **Factories** — `make_paragraph`, `make_spacer`, `make_table`, `make_image`.
- **Flow and absolute placement** — `draw`, `draw_paragraph`, `draw_table`,
  `draw_image`, `draw_centered_line`, `draw_columns`, `draw_markdown`.
- **Straight onto the canvas** — `draw_string`, `apply_style`, `metrics`,
  `draw_line`, `draw_rect`, `draw_round_rect`, `draw_ellipse`, `draw_circle`,
  `draw_polygon`, `draw_regular_polygon`, `draw_pdf_page`.
- **Annotations** — `annotation`, a block whose drawing a reader can move and
  delete.
- **Header and footer** — `set_header`, `set_footer`, `draw_header_footer`.
- **Frames** — `new_frame`, `draw_frame`, `frame_paragraph`, `frame_space`,
  `frame_image`.
- **Attributes** — the parts: `canvas`, `geometry`, `cursor`, `shapes`, `text`,
  `stylesheet`, `active_frame`, `markdown_problems`. The settings, all writable after construction:
  `unit`, `font_size`, `default_space`, `auto_page_break`, `show_boundaries`,
  `header`, `footer`, `page`. And the geometry snapshots: `width`, `height`,
  `left`, `right`, `top`, `bottom`, `content_width`, `content_height`,
  `x_left`, `x_right`, `y_top`, `y_bottom`, `bottom_depth`.
