# bytereport

Generates PDF and Excel files from `.brp` templates in JavaScript and TypeScript, on Node.js and in
the browser. It uses the same engine as the ByteReport CLI and the Go package.

## Install

```text
npm install bytereport
```

## Quick start

```js
const report = new ByteReport();
report.loadReport(templateBytes);                       // the .brp file
report.setDataSourceFromJSON("Data", jsonBytes);         // the JSON data
report.setVariables({ region: "Norte", year: 2026 });    // optional variables
const pdf = report.exportToPDF();                        // Uint8Array
const xlsx = report.exportToExcel();                     // Uint8Array
report.close();
report.free();
```

Use the name your template uses for the data source (the `DataSource` name in the `.brp`, for
example `Data`). Bindings like `{@countries}` read the key `countries` from any source you load.
Variables are read as `{region}` (without `@`).

## API

| Function | Purpose |
| --- | --- |
| `new ByteReport()` | Creates an instance. |
| `loadReport(bytes)` | Loads a `.brp` template (`Uint8Array`). |
| `setVariable(name, value)` | Sets one variable. |
| `setVariables(object)` | Sets several variables. |
| `clearVariables()` | Removes all variables. |
| `setDataSourceFromJSON(name, bytes)` | Sets one named data source (JSON bytes). |
| `setDataSourcesFromJSON(name1, bytes1, name2, bytes2, ...)` | Sets several named data sources, in argument order. Sources keep the order they are added in (a name set again keeps its place): the first source added is the default, so an unqualified binding (`{@rows}`) reads a top-level key from the first source that holds it. |
| `clearData()` | Removes all data sources. |
| `setSignatureComponentFromByte(items)` | Signs named Digital Signature components with PKCS#12 bytes. |
| `setSignatureComponentFromString(items)` | The same, with base64 certificates. |
| `setLicence(licence)` | Checks a licence against the template `<Key licence="..."/>`. |
| `setLicenceFromFile(bytes)` | The same, with the bytes of a `.licence` file. |
| `exportToPDF()` | Returns the PDF as `Uint8Array` (signed when signature components are set). |
| `exportToExcel()` | Returns the `.xlsx` workbook as `Uint8Array` (signed when signature components are set). |
| `layout()` | Returns the page layout (what `exportToPDF` draws, page by page) as a plain object, for painting a preview. |
| `layoutJSON()` | The same layout as JSON text. |
| `close()` | Releases the template and data. You can load a template again. |
| `free()` | Frees the instance. Call it when you are done. |

Errors are thrown as `Error` with the engine's message.

The engine's `validate` (report diagnostics) and `set_progress` (export progress) are engine-only for now: this module does not expose them (exports still leave invalid bands and controls out).

## Page layout

`layout()` lays the report out exactly as `exportToPDF()` does and returns a plain object a host can
paint (for example on a `<canvas>`); `layoutJSON()` returns the same as JSON text. Coordinates are
PDF points from the page's top-left corner (`y` down, a text `y` is its baseline); image pixels are
base64 RGBA, so a `w x h` picture costs about `w * h * 5.3` bytes. The shape is in
[docs/api.md](docs/api.md#page-layout).

```js
const { width_pt, height_pt, pages } = report.layout();
for (const item of pages[0].items) {
  if (item.op.kind === "text") console.log(item.op.text, item.op.x, item.op.y, item.op.face);
}
```

## Signature components and licence

```js
report.setSignatureComponentFromByte([
  { componentName: "Signature 1", certificate: certBytes, password },   // Uint8Array or number[]
]);
report.setSignatureComponentFromString([
  { componentName: "Signature 2", certificate: certBase64, password },  // standard base64 text
]);
report.setLicence("ABC-123");                 // throws "licence: The licence does not match the report key."
report.setLicenceFromFile(licenceFileBytes);  // Uint8Array of a .licence file
const signedPdf = report.exportToPDF();       // one signature per printed component
const signedXlsx = report.exportToExcel();    // one OOXML package signature per printed component
```

- `componentName` is the `name` of a Digital Signature component in the template. A name that
  no component has is skipped without error (its certificate is not read). All items are
  validated (PKCS#12, password, certificate, validity dates, component name) before any is
  stored; a successful call replaces the previous set, and `[]` (or an array whose names are all
  unknown) clears it. Base64 is standard (RFC 4648 `+` `/` alphabet, `=` padding required, line
  breaks allowed; URL-safe base64 is not accepted).
- There is no separate signed export: `exportToPDF()` signs the components set, checks the
  certificates' validity dates again and throws
  `signature certificate: <component>: The certificate has expired on YYYY-MM-DD.` if one
  expired since it was set. A listed component that is not printed is not signed (no error); a
  component printed several times signs only its first stamp, so place Digital Signature
  components outside a Data Band.
- `exportToExcel()` signs the same components with the same rules: one OOXML package signature
  per printed listed component (`_xmlsignatures/sig1.xml`, `sig2.xml`, ...; XML-DSig RSA-SHA256
  with XAdES-BES, no timestamp authority). Each signed component's stamp is one picture (QR,
  signer CN and signing date) drawn with a font embedded in the module (about 410 KB).
- `setLicence` and `setLicenceFromFile` compare the licence (trimmed) with the `licence`
  attribute of the template `<Key licence="..."/>`. They only validate: exports are not blocked.

## Node.js

### ES modules (`.mjs` or `"type": "module"`)

```js
// report.mjs
import { readFile, writeFile } from "node:fs/promises";
import { initSync, ByteReport } from "bytereport";

const wasm = await readFile(new URL("./node_modules/bytereport/bytereport_wasm_bg.wasm", import.meta.url));
initSync({ module: wasm });

const report = new ByteReport();
report.loadReport(await readFile("Informe.brp"));
report.setDataSourceFromJSON("Data", await readFile("countries.json"));
report.setVariables({ region: "Norte", year: 2026 });
await writeFile("report.pdf", report.exportToPDF());
await writeFile("report.xlsx", report.exportToExcel());
report.close();
report.free();
```

```text
node report.mjs
```

### CommonJS (`require`)

The package is ESM, so load it with `import()`:

```js
// report.cjs
const { readFile, writeFile } = require("node:fs/promises");

async function main() {
  const { initSync, ByteReport } = await import("bytereport");
  const wasm = await readFile(require.resolve("bytereport/bytereport_wasm_bg.wasm"));
  initSync({ module: wasm });

  const report = new ByteReport();
  report.loadReport(await readFile("Informe.brp"));
  report.setDataSourceFromJSON("Data", await readFile("countries.json"));
  await writeFile("report.pdf", report.exportToPDF());
  report.close();
  report.free();
}

main().catch(console.error);
```

### TypeScript

```ts
// report.mts
import { readFile, writeFile } from "node:fs/promises";
import { initSync, ByteReport } from "bytereport";

const wasm = await readFile(new URL("./node_modules/bytereport/bytereport_wasm_bg.wasm", import.meta.url));
initSync({ module: wasm });

const report = new ByteReport();
report.loadReport(await readFile("Informe.brp"));
report.setDataSourceFromJSON("Data", await readFile("countries.json"));
await writeFile("report.pdf", report.exportToPDF());
report.close();
report.free();
```

Run it with `tsx report.mts`, or with Node 22.6+ using `node --experimental-strip-types report.mts`.

If `tsc` reports an error about `Symbol.dispose`, add `ESNext.Disposable` to `lib` in `tsconfig.json`:

```json
{ "compilerOptions": { "lib": ["ES2022", "ESNext.Disposable"] } }
```

## Browser

### Plain JavaScript

```html
<!doctype html>
<button id="export">Export PDF</button>

<script type="module">
  import init, { ByteReport } from "https://cdn.jsdelivr.net/npm/bytereport/bytereport_wasm.js";

  document.getElementById("export").addEventListener("click", async () => {
    await init();

    const template = await (await fetch("Informe.brp")).arrayBuffer();
    const data = await (await fetch("countries.json")).arrayBuffer();

    const report = new ByteReport();
    report.loadReport(new Uint8Array(template));
    report.setDataSourceFromJSON("Data", new Uint8Array(data));
    const pdf = report.exportToPDF();
    report.free();

    window.open(URL.createObjectURL(new Blob([pdf], { type: "application/pdf" })));
  });
</script>
```

Put `Informe.brp` and `countries.json` next to the page, and serve the folder with any static server
(for example `npx serve .`). Opening the file directly (`file://`) does not load WebAssembly.

### With a bundler (Vite, webpack)

Install the package and import it like any other module:

```js
import init, { ByteReport } from "bytereport";
```

## React (Vite + TypeScript)

Put `Informe.brp` and `countries.json` in the `public/` folder.

```tsx
// src/ReportButton.tsx
import init, { ByteReport } from "bytereport";

export function ReportButton() {
  async function handleClick() {
    await init();

    const template = await (await fetch("/Informe.brp")).arrayBuffer();
    const data = await (await fetch("/countries.json")).arrayBuffer();

    const report = new ByteReport();
    report.loadReport(new Uint8Array(template));
    report.setDataSourceFromJSON("Data", new Uint8Array(data));
    const pdf = report.exportToPDF();
    report.free();

    window.open(URL.createObjectURL(new Blob([pdf as BlobPart], { type: "application/pdf" })));
  }

  return <button onClick={handleClick}>Export PDF</button>;
}
```

Show it from `App.tsx`:

```tsx
import { ReportButton } from "./ReportButton";

export default function App() {
  return <ReportButton />;
}
```

## React (Vite + JavaScript)

The same component without types:

```jsx
// src/ReportButton.jsx
import init, { ByteReport } from "bytereport";

export function ReportButton() {
  async function handleClick() {
    await init();

    const template = await (await fetch("/Informe.brp")).arrayBuffer();
    const data = await (await fetch("/countries.json")).arrayBuffer();

    const report = new ByteReport();
    report.loadReport(new Uint8Array(template));
    report.setDataSourceFromJSON("Data", new Uint8Array(data));
    const pdf = report.exportToPDF();
    report.free();

    window.open(URL.createObjectURL(new Blob([pdf], { type: "application/pdf" })));
  }

  return <button onClick={handleClick}>Export PDF</button>;
}
```

## Build (from the source repository)

```text
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
wasm-bindgen --target web --out-dir pkg target/wasm32-unknown-unknown/release/bytereport_wasm.wasm
```

`pkg/` is generated and not committed (it is in `.gitignore`). PDF and Excel signing (the `signing`
feature) is on by default; `--no-default-features` builds without it.

Checks from the source repository:

```text
cargo test --quiet
cargo test --quiet --no-default-features
node examples/node/report.mjs   # after generating pkg/ as above
```

## Documentation

- [docs/api.md](docs/api.md): full JavaScript contract.
- [docs/architecture.md](docs/architecture.md): layers of the crate.

## License

MIT License. See [LICENSE](LICENSE). The WebAssembly module it loads (`bytereport_wasm_bg.wasm`,
the ByteReport engine) is covered by its own license; see [LICENSE-ENGINE.txt](LICENSE-ENGINE.txt).

Third-party notice: the module embeds the Liberation Sans font (SIL Open Font License 1.1, `bytereport_engine/src/export/fonts/OFL.txt`).
