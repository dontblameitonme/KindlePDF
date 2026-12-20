# KindlePDF

Android app that reflows documents (`txt`, `md`, `docx`, `epub`, `mobi`, `azw`, `azw3`, `prc`, `html`, `pdf`) into PDFs sized for 6-inch E-Ink readers such as Kindle. Built with Kotlin, Jetpack Compose (Material 3), and PdfBox-Android. All processing runs locally on device.

## Input and Export

- **Documents**: Supports TXT (UTF-8 / UTF-16 / GBK), Markdown (GFM tables, nested lists, callouts, horizontal rules, ASCII/Unicode box diagrams, LaTeX math), DOCX (headings, lists, tables, embedded images), EPUB (NCX/Nav TOC, tables, images), MOBI/AZW/AZW3/PRC (PalmDOC LZ77 and HUFF/CDIC), HTML, and PDF reflow with outline inheritance.
- **Web Clipper**: Shares the `ACTION_SEND` intent and supports batch URL input. Uses desktop User-Agent, an injected userscript (derived from `AirBashX/UserScript`), and a serialized WebView fallback to handle mobile app-prompts and collapsed content. Exports either to Kindle-sized PDF or EPUB 3 (NCX + Nav).
- **Built-in Browser**: Lightweight foreground WebView for manual login or verification, live DOM capture, and dark-mode toggle.

## Layout and Options

- **Chinese Typesetting**: Line-start/line-end kinsoku rules, optical hanging punctuation, justification with Latin word-wrap rollback, CJK-Latin spacing, orphan/widow control, and `FILL_STROKE` synthetic bold for single-weight CJK fonts.
- **Tables and Diagrams**: Switches between card flow (default for 6-inch screens) and compact grid with cross-page row splitting. Wide ASCII/Unicode box diagrams are reflowed to 44 columns with grid alignment.
- **Long Documents and TOC**: Splits oversized documents along chapter boundaries into volumes with remapped outline bookmarks. Optionally strips printed front TOC pages.
- **Fonts and Presets**: Scans `/system/fonts` for a default CJK fallback font and supports custom TTF/OTF imports. Layout presets, web settings, and the userscript can be exported/imported as JSON via SAF.
- **Images**: Auto-detects format and dimensions, downsamples large bitmaps with `RGB_565`, and constrains height to the printable page area.

## Build

Requires JDK 17 or 21 and Android SDK (`compileSdk 34`, `minSdk 24`, Gradle 8.11.1 / AGP 8.5.0, Kotlin 2.0.0, `arm64-v8a`):

```powershell
./gradlew.bat assembleRelease
```

Output: `app/build/outputs/apk/release/app-arm64-v8a-release.apk`.

Release signing reads `keystore.properties` (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`) from the project root; it is gitignored.

## License

Personal learning and use. Previous detailed module notes remain available in git history.
