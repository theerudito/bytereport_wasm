# JavaScript API

The module exports one class, `ByteReport`. Its methods are the same functions every ByteReport
frontend offers (see the README table).

## `new ByteReport()`

Creates an empty instance. Its exports throw `"report is not loaded"` until `loadReport` succeeds.

## `loadReport(bytes: Uint8Array): void`

Validates and loads a `.brp` template. On success it clears variables and data. On failure it
throws and keeps the previous template and state.

## `close(): void`

Releases the template, variables, and data sources. The instance can be loaded again.
`free()` releases the WebAssembly object itself; call it when the instance is no longer needed.

## Variables

- `setVariable(name: string, value: unknown): void` sets one variable. `value` is any JSON value
  (string, number, boolean, `null`, array, object).
- `setVariables(object: Record<string, unknown>): void` sets several variables. Names that already
  exist are replaced.
- `clearVariables(): void` removes every variable and keeps the data.

## Data

- `setDataSourceFromJSON(name: string, bytes: Uint8Array): void` validates and sets one named
  source.
- `setDataSourcesFromJSON(...args): void` sets several named sources. The arguments alternate:
  `name1, bytes1, name2, bytes2, ...`. Every name must be a string and every data a
  `Uint8Array`. The whole batch is validated first; a repeated name throws. The sources are
  added in argument order.
- Order: sources keep the order they are added in, across calls (a name set again keeps its
  place). The first source added is the default: an unqualified binding (`{@rows}`) reads a
  top-level key from the first source that holds it.
- `clearData(): void` removes every named source. Variables stay.

## Export

- `exportToPDF(): Uint8Array` (signs the components set with `setSignatureComponentFrom*`)
- `exportToExcel(): Uint8Array` (signs the components set, one OOXML package signature each)

Both throw an `Error` with the engine's message. Nothing is returned on failure.

## Page layout

- `layoutJSON(): string` lays the report out exactly as `exportToPDF()` does and returns the
  engine's layout JSON: every page's draw items, so a host can paint a preview without reading the
  PDF.
- `layout(): any` is `JSON.parse(layoutJSON())`, a plain object (the generated `.d.ts` types it
  as `any`; the shape is below).

Both throw the export's errors (`report is not loaded`, invalid data, an expired signature
certificate, ...). Signature stamps show as signed now, but nothing is signed.

```text
{"width_pt": f, "height_pt": f, "pages": [{"number": n, "total": n, "items": [
  {"clip": null | {"x": f, "y": f, "width": f, "height": f}, "op": OP}, ...]}]}
OP = {"kind": "text", "x": f, "y": f, "size": f, "face": "Helvetica-Bold", "color": [r, g, b],
      "alpha": a, "text": s, "advance": f, "skew": f}
   | {"kind": "fill", "points": [[x, y], ...], "color": [r, g, b], "alpha": a}
   | {"kind": "stroke", "points": [[x, y], ...], "closed": b, "width": f, "dash": [f, ...],
      "dash_phase": f, "color": [r, g, b], "alpha": a}
   | {"kind": "image", "rect": {"x": f, "y": f, "width": f, "height": f}, "width": n,
      "height": n, "rgba": "<standard base64 of width*height*4 bytes>", "alpha": a}
```

- Coordinates and lengths are PDF points (1/72 inch) from the page's top-left corner, `y` down;
  positions include the PDF writer's own adjustments. A text `y` is its baseline and `x` the
  origin of the first glyph; `advance` is its width; `skew` is the synthetic italic shear (0
  upright, 0.25 for engine italic).
- Items are in painting order. The first item of a page is its background fill; the page border,
  when there is one, is the last strokes. `clip` limits an item to a box.
- `face` is one of the 12 standard PDF fonts (Helvetica, Times and Courier, each regular, bold,
  italic/oblique and bold italic/oblique, with their PDF names such as `Times-BoldItalic`).
- Colours are 0-255 RGB and `alpha` 0-255. `dash` alternates dash and gap lengths (empty: solid).
- An image's `rgba` is standard base64 of the decoded pixels, row-major from the top-left, 4 bytes
  each (red, green, blue, own alpha). It is uncompressed: a `w x h` picture costs about
  `w * h * 5.3` bytes of JSON (a 1000 x 1000 picture is about 5.3 MB). Decode it with
  `Uint8ClampedArray.from(atob(op.rgba), (c) => c.charCodeAt(0))` and paint it with `ImageData`.

## Signature components and licence

- `setSignatureComponentFromByte(items)` takes an array of
  `{ componentName: string; certificate: Uint8Array | number[]; password: string }`;
  `setSignatureComponentFromString(items)` the same with `certificate: string`, standard base64 (RFC 4648 `+`/`/` alphabet, `=` padding required, line breaks allowed; URL-safe base64 is not accepted).
  `certificate` for `setSignatureComponentFromByte` may also be a plain `number[]` of
  integers 0-255, like the other byte APIs.
  `componentName` is the `name` of a Digital Signature component in the template; a
  name that no component has is skipped without error (its certificate is not read).
  A missing `password` is the empty password. A non-array, a non-object item or a
  field of the wrong type throws, for example
  `signature component 0: certificate must be a Uint8Array or an array of integers from 0 to 255`.
  The engine then validates every certificate (PKCS#12, password, certificate, validity
  dates, component name) before storing any and throws `signature certificate: ...` on
  failure (an empty `componentName` throws
  `signature certificate: Signature component name must not be empty.`). A successful call
  replaces the previous set; an array whose names are all unknown clears it. `[]` clears
  the signatures, and is accepted (a no-op) before `loadReport`.
- There is no separate signed export (`exportPdfSigned` was removed): `exportToPDF()` signs
  every listed component that is printed, one signature each, and checks the certificates'
  validity dates again (`signature certificate: <component>: The certificate has expired on
  YYYY-MM-DD.`). A listed component that is not printed gets no signature and no error; a
  component printed several times signs only its first stamp, so place Digital Signature
  components outside a Data Band.
- `exportToExcel()` follows the same rules and writes one OOXML package signature per printed
  listed component (`_xmlsignatures/sig1.xml`, `sig2.xml`, ...; XML-DSig RSA-SHA256, XAdES-BES,
  no timestamp authority). Each signed component's stamp is one picture (QR, signer CN and
  signing date) drawn with a font embedded in the module (about 410 KB).
- `setLicence(licence)` and `setLicenceFromFile(bytes)` compare the licence with the
  `licence` attribute of the template `<Key licence="..."/>` (the element text is not read) and throw `licence: ...` on failure (for example
  `licence: The licence does not match the report key.`). The `.licence` bytes must be
  UTF-8 text, not blank, with no control characters other than line breaks and tabs.
  They only validate: exports are not blocked.
- `signing` is a default feature of the crate, so the default build includes it.

## Example

```js
const report = new ByteReport();
report.loadReport(template);
report.setDataSourcesFromJSON(
  "orders", orderBytes,
  "customers", customerBytes,
);
report.setVariable("region", "North");
const pdf = report.exportToPDF();
report.close();
```
