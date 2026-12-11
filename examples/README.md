# Getting-started examples — verification harness

Each folder is a **minimal, runnable app** for one product + platform, embedding the exact
getting-started snippet shown on that product's family page (`reference.groupdocs.com/<product>/`).
They exist to **verify the snippets compile against the real GroupDocs SDKs**, so the family pages
never show code that doesn't build.

The verified snippets are mirrored into [`../data/getting_started.yaml`](../data/getting_started.yaml),
which `themes/docs/layouts/_default/family.html` renders into the family page's "Getting started" block.
Snippets are sourced from the official products content
(`products/content/<product>/<platform>/_index.en.md`), with imports added and, where the package API
had drifted, corrected to what the current SDK actually exposes.

## Layout

```
examples/getting-started/<product>/
  net/      example.csproj + Program.cs   → dotnet build
  java/     pom.xml + src/main/java/Example.java → mvn compile
  python/   example.py                     → import-resolve against the installed package
```

## Verify

- **.NET:**  `cd <product>/net && dotnet build`
- **Java:**  `cd <product>/java && mvn compile`
  (the GroupDocs.Signature jar has a >16 MB manifest, so its project carries
  `.mvn/jvm.config` with `-Djdk.jar.maxSignatureFileSize` raised for JDK 17+.)
- **Python:** install one package at a time into a clean env and import it — the `*-net` packages are
  .NET-backed and **conflict if several share one environment**, so verify each in isolation:
  `pip install groupdocs-<product>-net && python example.py` (running needs an input file; importing
  the modules/symbols is enough to verify the API names).

## Status

| Product     | .NET | Java | Python | Node.js |
|-------------|:----:|:----:|:------:|:-------:|
| conversion  |  ✓   |  ✓   |   ✓    |   ✓³    |
| annotation  |  ✓   |  ✓   |  n/a¹  |  n/a⁴   |
| viewer      |  ✓   |  ✓   |   ✓⁶   |   ✓³    |
| signature   |  ✓   |  ✓   |   ✓²   |  der⁵   |

✓ compile-verified against the real SDK.

¹ `groupdocs-annotation-net` on PyPI is a **0.0.0 stub**, so annotation/Python can't be verified yet;
the family page falls back to the `pip install` command.
² re-verified 2026-10-08 against `groupdocs-signature-net` 26.10.0, with .NET 26.9.0 and Java 26.5. The snippet
is the products page hero, which was corrected to the same API that day (`TextSignOptions` in
`groupdocs.signature.options`, `Color` in `groupdocs.pydrawing`, snake_case members).
³ Node.js compile-run via a prebuilt `node-java` binary.
⁴ no `@groupdocs/groupdocs.*` npm package → no Node.js tab.
⁵ **der** = snippet **derived from the verified Java snippet**. Of the 6 products with a Node.js tab,
conversion & viewer are compile-run via a prebuilt `node-java`; **signature, merger, metadata, and
editor** ship derived Node.js snippets because `node-java`'s native build fails on Node 22 in this
environment (no usable prebuilt), so they can't be locally compile-run. The derivation follows the
proven conversion/viewer node-java pattern (`groupdocs.<ClassName>`, camelCase methods, explicit
`.close()`). Signature's `Signature` class has no `close()`; its snippet calls `.dispose()`, which the
Java harness compiles. Merger's `Merger` class has none either: the 26.4 jar declares `dispose()` only, and
`@groupdocs/groupdocs.merger` 24.12.0 adds no `close`, so its snippet calls `.dispose()` too.
⁶ re-verified 2026-11-26 against `groupdocs-viewer-net` 26.11.0, with .NET 26.10.0 and Java 26.9. The snippet is
the products page hero of 26.11 (a `render_pdf_to_html()` function); licensed, it renders a 4-page PDF to four
HTML pages. The .NET harness builds and runs. The Node.js snippet was checked, not run: `node --check` passes,
and `@groupdocs/groupdocs.viewer` 26.9.0 exports `Viewer` and `HtmlViewOptions` from its 26.9 jar, which has
every member the snippet calls (`Viewer(String)`, `HtmlViewOptions.forEmbeddedResources()`, `view`, `close`).

The other products' .NET/Java/Python are verified the same way. No Node.js tab for: annotation,
assembly, classification, markdown, parser (no npm package); and comparison, redaction, search,
watermark (npm package exists, but the site has no Node.js API-reference content for them yet).
Redaction's were re-verified 2026-11-13: .NET 26.10.0, Java 26.10 and `groupdocs-redaction-net` 26.11.0, whose
snippet redacts "Emily Johnson" in the Docs' `sample.pdf`.
Merger's were re-verified 2026-12-04: .NET 26.11.0 (`dotnet build`), Java 26.4 (`mvn compile`) and
`groupdocs-merger-net` 26.12.0. The Python snippet is the products page hero of 26.12 (a `merge_pdf_files()`
function); licensed, it joins a 6-page and a 2-page PDF into an 8-page `merged.pdf`.
Metadata's were re-verified 2026-12-10: .NET 26.11.0 (`dotnet build`), Java 26.11 (`mvn compile`) and
`groupdocs-metadata-net` 26.12.0. The Python snippet is the products page hero of 26.12, which prints the format's
name (`file_format.name`): `FileFormat` is an `IntEnum`, and from Python 3.11 an f-string printed its number. Licensed,
it reads a 2-page XLSX as `SPREADSHEET`. The Node.js snippet's `Metadata(String)`, `sanitize()`, `save(String)` and
`close()` are all in the 26.1 jar that `@groupdocs/groupdocs.metadata` 26.7.1 downloads.
