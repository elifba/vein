# Goya

Goya contains PDF, image, SVG, and print libraries for [Blood](https://github.com/anomalyco/blood).

## Read PDF page sizes

The [`goya.pdf` package](pdf/) reads page geometry from an owned byte buffer. It checks the page tree at open and
resolves geometry on demand. A size query leaves page content streams encoded.

```blood
pub fn last_size(move bytes: std.bytes.Bytes) -> goya.pdf.Size fails { goya.pdf.Error } {
    let doc = goya.pdf.open(move bytes)?
    defer doc.close()
    doc.pages().last()?.visible_size()
}
```

`pages.len()` counts physical pages. Use `get(0)` or `first()` for the first page and `get(-1)` or `last()` for the
last. A bad index and a malformed page produce different errors. Display sizes are in points and account for cropping,
rotation and the page's unit scale.

`doc.bytes()` borrows the original bytes. To take ownership of them, consume the document with `doc.into_bytes()`. Use
`errdefer doc.close()` if an earlier operation can fail on that path.

## Edit a PDF

Start an independent draft with `doc.draft()?` or select pages in output order. This example colors the last stroked
path on the second copy of page B in a two-page input. It requires the last painted path to have a stroke.

```blood
pub fn mark_copy(move input: std.bytes.Bytes) -> std.bytes.Bytes fails { goya.pdf.Error } {
    let doc = goya.pdf.open(move input)?
    defer doc.close()
    let draft = doc.select([1, 0, 1])?
    let pages = draft.pages()
    let page = pages.last()?
    let target = page.paths()?.last()?
    let red = goya.pdf.RGB { red: 255, green: 0, blue: 0 }
    let change = goya.pdf.Paint.stroke_color(target, red)?
    page.apply([move change])?
    let result = draft.finish()?
    result.into_bytes()
}
```

Batch stroke color, fill color and line width changes in one `apply`. A width change requires a stroked path. Get fresh
targets after applying a batch or rotating the page. A draft can rotate unannotated pages, remove or reorder pages and
edit embedded files. To replace a payload, bind `let files = draft.attachments()` and call
`files.replace("notes.txt", move bytes)?`. The caller updates any application metadata that depends on the edit.

`finish` consumes the draft, reopens the result and checks the geometry of each output page. A no-op keeps the exact
input. An edit rewrites the reachable objects with a classic cross-reference table. It preserves untouched streams and
the original coordinate tokens in edited paths. The current reader does not expose trailer IDs, so the writer omits them
on changes.

## Combine pages and create a drawing

`goya.pdf.new()` starts an empty PDF 1.7 draft. This example imports two pages, adds a divider and bookmarks it. Both
inputs can close after the import. The output owns the bytes that it needs.

```blood
pub fn combine(left: goya.pdf.Document, right: goya.pdf.Document) -> goya.pdf.Document fails { goya.pdf.Error } {
    let draft = goya.pdf.new()
    let ink = std.bytes.Bytes.new()
    ink.push_str("0 0 1 rg 0 0 80 4 re f")
    let box = goya.pdf.Rect { x0: 0.0, y0: 0.0, x1: 80.0, y1: 4.0 }
    let bar = draft.add_form(goya.pdf.Drawing { bounds: box, commands: move ink })?
    let pages = draft.pages()
    let _ = pages.append(left, -1)?
    let _ = pages.append(right, 0)?
    let divider = pages.add_blank(goya.pdf.Size { width: 595.0, height: 842.0 })?
    divider.place(bar, goya.pdf.Matrix { e: 48.0, f: 720.0 })?
    draft.set_title("Practice sheets")?
    draft.set_outline([goya.pdf.Heading { title: "Divider", page: .Some(-1) }])?
    draft.finish()?
}
```

Use `pages.extend(doc, [1, 0, 1])?` to keep links between imported pages. Each call returns a distinct source ID.
`pages.insert(i, doc, j)?` inserts page `j` before occurrence `i`. Check `draft.placements()` after reordering to find
the original index and source ID of each occurrence. A blank page has neither. A new catalog does not inherit titles,
outlines or attachments from imported documents.

`doc.version()` accounts for a higher catalog version. `draft.require_version(version)?` can raise the output version.
Use `doc.title()?` and `doc.author()?` for the optional document information fields. `doc.xmp(max_bytes)?` returns the
UTF-8 catalog metadata packet (stripping a UTF-8 BOM or decoding UTF-16 with BOM) within the byte limit. The caller
interprets the XML.

Use `doc.outline()?` for headings in preorder. Top-level headings have depth zero. A heading with no local page has
`page: .None`. For display, `doc.outline(true)?` keeps the children of malformed titles or targets, skips branches
deeper than 64 levels, and accepts zero-based local page indexes. Pass an optional third argument such as `.Some(100)`
to read only the first 100 headings. Cycles and visit limits within the requested range still fail. A new bookmark
follows the selected occurrence through a reorder. Removing that occurrence requires a new outline before finishing.

Use `draft.labels(max_bytes, max_label)?` to read printed labels in draft order. Each entry is optional. Use
`page.content()?` to inspect marked content in execution order. Each mark gives half-open ranges of nested marks, Form
calls and paths. Frame zero is the page. A mark records the transform and compositing flags at its start. For a single
path with explicit width, colors and constant alpha inside a save and restore pair, use `page.isolated(mark)?`. Its
`paint` method accepts exact PDF number strings and a paint operator. Pass the result to `page.apply` with the other
changes. The writer can share identical edits to repeated calls of one untagged Form.

### Current limits

- Draft creation imports the object graph and checks for signatures. A draft owns its own data. Budget memory for each
  live draft. Duplicate dictionary keys fail import. Encrypted files, signature fields and document permissions are
  unsupported.
- The signature scan visits the reader's cross-reference table, including gaps. On sparse files, the reader can cache
  one null per missing slot. The trailer's declared size alone does not determine the scan length.
- Page selection supports links and flat page labels. A selection without repeated pages retains form widgets, their
  field hierarchy and calculation order. Duplicating fields, selecting tagged pages and reordering XFA pages fail. Links
  to surviving pages target their first copy. Other references to removed pages resolve to null.
- Each import checks and retains a source graph until the draft finishes. Group pages from one source in one call. The
  writer omits unreachable objects. New Forms accept numeric path, clipping, color and transform commands without
  external resources. Reuse a Form only in the draft that created it.
- Title edits reject documents with XMP metadata. Outline reads resolve explicit destinations, local GoTo actions and
  named destinations in the catalog dictionary or name tree. Replacing an outline creates fit-page destinations.
- Paint edits support page content streams and nested Form XObjects with plain or Flate-compressed content. The
  interpreter skips unfiltered inline images with known sample sizes. Filtered inline images, incomplete paths and
  changes that need an unsupported filter fail. The interpreter does not compute the full graphics state.
- Embedded files use sorted ASCII keys in flat or nested name trees. `doc.attachments()?` checks the tree once.
  `files.names()` lists keys. Inspect the Filespec names with `files.file_names(key)?` and the payload metadata with
  `files.info(key)?`. Only `files.get(key, max_bytes)?` decodes the payload. Adding or removing a key writes a flat
  tree. Replacement fails if several keys share one file specification. Use `files.prune(names, max_references)?` to
  retain entries with other references to the key, file specification or payload. External stream data is unsupported.
