Short answers to questions developers often ask about the draw.io code, with links to the pages that cover each topic in depth. For questions about using the editor, see the [user docs](https://www.drawio.com/docs/).

## The project

### Why does the project not accept pull requests?

The [README](https://github.com/jgraph/drawio#contributions) says: "We do not accept pull requests. The project is developed entirely by the core team." Translations are the exception: fixes to `src/main/webapp/resources/dia_<code>.txt` are welcome as pull requests. Otherwise you can help with precise bug reports (a diagnosis and a proposed fix are welcome in the issue), feature requests and private security reports. See [Contributing](Contributing).

### Where do I ask a question, and where do desktop, Confluence and Jira problems go?

Questions go to [Discussions](https://github.com/jgraph/drawio/discussions), and bugs in the editor go to [Issues](https://github.com/jgraph/drawio/issues). Problems that only happen in draw.io Desktop go to [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop/issues). The Confluence and Jira apps are a separate product with their own support channel. See [Getting support](Getting-Support).

### Where are the end-user docs?

At [drawio.com/docs](https://www.drawio.com/docs/). They include the reference material this wiki links to: [URL parameters](https://www.drawio.com/docs/reference/supported-url-parameters/), the [embed mode protocol](https://www.drawio.com/docs/reference/embed-mode/), the [configuration options](https://www.drawio.com/docs/reference/configure-diagram-editor/) and the [style reference](https://www.drawio.com/docs/reference/diagram-generation/style-reference/).

### How do I report a security issue?

Privately, through the repository's [Security tab](https://github.com/jgraph/drawio/security) or [this link](https://github.com/jgraph/drawio/security/advisories/new), never in a public issue. Only the latest version is in scope, and fixes are not backported. See [Security](Security) and [SECURITY.md](https://github.com/jgraph/drawio/blob/dev/SECURITY.md).

### Why was my issue marked stale or closed?

A scheduled workflow marks issues with no activity for 100 days (label `wontfix`) and closes them 15 days later (label `declined`). The labels are automatic and do not mean the issue was rejected. Comment with new information to reset the count. See [Contributing](Contributing#stale-issues) and the [Stale bot FAQ](Stale-bot-FAQ).

### Which version am I running?

The last entry of the **Help** menu shows `vX.Y.Z`; in the console, `EditorUi.VERSION` returns the number. A checkout has the version in the `VERSION` file. In development mode (`?dev=1`) the menu shows the unreplaced token `v@DRAWIO-VERSION@`. See [Releases and versioning](Releases-and-Versioning).

## Licensing

### Can I use draw.io in a commercial product or an internal tool?

The source code is under the [Apache License 2.0](https://github.com/jgraph/drawio/blob/dev/LICENSE), which allows commercial and internal use, modification and redistribution under its terms. The README adds terms for the icon sets, stencil libraries and templates, and rules for the draw.io trademark (next two questions). Related repositories have their own licences; jgraph/drawio-desktop and jgraph/docker-drawio are GPL-3.0. This is not legal advice: read the [README](https://github.com/jgraph/drawio#license) and the licence. See [Contributing](Contributing#forks-licence-and-trademarks).

### Can I use the icons and shape libraries in my own product?

Not in Atlassian products. According to the README, the icon sets and stencil libraries, and derivatives of them (including format conversions, traced or substantially similar images, and AI-generated images that used them as reference or training input), may not be used as software assets in, distributed for use with, or incorporated into Atlassian products or products distributed through the Atlassian Marketplace or plugin ecosystem without written permission. Diagrams and images that users export are not affected. Some icon sets come from third parties whose licences, the README says, permit use in this project; check the original licence before you reuse such a set elsewhere.

### Can I call my fork "draw.io" or use the logo?

No. draw.io is a registered EU trademark (#018062448). The README asks you not to use the name or logo in a way that suggests affiliation, endorsement or sponsorship, not to use the logos for your own business, product, project, domain or social media presence, and not to modify them; any use of the trademarks needs prior written permission. Give a fork its own name and logo.

## Using the code

### Is there an npm package or an ES module build?

No. draw.io is plain browser JavaScript that defines globals, shipped as prebuilt bundles in `src/main/webapp/js/` (`app.min.js` for the editor, `viewer.min.js` and `viewer-static.min.js` for the viewer). To use the editor in your application, load it in an iframe in embed mode. To display diagrams, include the viewer script. The `mxgraph` package on npm is the old, unmaintained mxGraph library, not the code in this repository. See [Embedding](Embedding) and [Building](Building).

### Is there a JavaScript SDK or API?

There are three supported integration points:

- **Embed mode**: the editor in an iframe, controlled with `postMessage` (JSON with `proto=json`), as documented on [drawio.com](https://www.drawio.com/docs/reference/embed-mode/).
- **The viewer**: `GraphViewer.processElements()` renders every `<div class="mxgraph">` on a page from the JSON in its `data-mxgraph` attribute, and `GraphViewer.createViewerForElement(element, callback)` renders one element.
- **Plugins**: `Draw.loadPlugin(function(ui) { ... })` gets the `EditorUi` instance and access to everything inside the editor.

None of these is a versioned API, so pin the version you build on (see [Releases and versioning](Releases-and-Versioning#compatibility-and-api-stability)). See [Embedding](Embedding) and [Plugins](Plugins).

### What is the relationship between draw.io and mxGraph?

draw.io is built on mxGraph. The standalone [jgraph/mxgraph](https://github.com/jgraph/mxgraph) repository is archived; its README says development stopped in November 2020. draw.io carries its own copy, which has evolved since then: the sources are in `src/main/webapp/mxgraph/src/` and the prebuilt bundle is `mxgraph/mxClient.js`. The two have diverged, so the old mxGraph documentation and examples apply only in part. See [Architecture](Architecture) and [Graph model](Graph-Model).

### How do I generate diagrams from code?

- **Write the XML** of a `.drawio` file directly: `<mxfile>`, `<diagram>`, `<mxGraphModel>` and `mxCell` elements with style strings. See [File format](File-Format), [Graph model](Graph-Model), [Styles](Styles) and the [style reference](https://www.drawio.com/docs/reference/diagram-generation/style-reference/).
- **CSV**: **Arrange > Insert > Advanced > CSV** builds a diagram from rows plus a configuration header ([format](https://www.drawio.com/docs/manual/import/insert-from-csv/)).
- **Mermaid**: **Arrange > Insert > Mermaid** converts Mermaid text ([guide](https://www.drawio.com/docs/manual/insert/insert-mermaid/)).
- **Links**: `#R` followed by the diagram data, or `#U` followed by the URL of a file, opens a diagram in the editor ([hash properties](https://www.drawio.com/docs/reference/supported-location-hash-properties/)).
- **AI assistants**: [jgraph/drawio-mcp](https://github.com/jgraph/drawio-mcp) has MCP servers and assistant plugins that create diagrams from XML, CSV or Mermaid.

### How do I export diagrams from the command line?

Use draw.io Desktop. Its command line takes `--export` (`-x`), `--format` (`-f`, for example `pdf`, `png`, `jpg`, `svg` or `xml`), `--output` (`-o`) and options such as `--embed-diagram`, which keeps an editable copy in PNG, SVG and PDF output. Run it with `--help` for the full list in your version. See [Desktop app](Desktop-App).

## Hosting and running

### How do I run my own instance?

Serve `src/main/webapp/` with any static web server, deploy `draw.war` from the [releases page](https://github.com/jgraph/drawio/releases) to a servlet container, or run the [Docker image](https://github.com/jgraph/docker-drawio) `jgraph/drawio`. The README notes that a fork published to GitHub Pages is a fully functional editor without the integrations. See [Self-hosting](Self-Hosting).

### Do I need the Java back end?

Not for the editor itself. The servlets in `src/main/server/java`, mapped in `WEB-INF/web.xml`, provide OAuth sign-in for the storage integrations, a proxy for external images, the export proxy, the embed scripts and client logging. A static deployment works without them, minus those features. See [Self-hosting](Self-Hosting) and [Storage backends](Storage-Backends).

### Can draw.io run fully offline or in an air-gapped network?

Yes. The [draw.io Desktop README](https://github.com/jgraph/drawio-desktop#security) describes the desktop app as isolated from the Internet apart from its update check, which you can turn off with `DRAWIO_DISABLE_UPDATE=true` or `--disable-update`. For the web app, self-host it inside your network and open it with `?offline=1`. `Init.js` then turns off all cloud storage integrations and `App.main` skips plugins. The browser still loads the app from your server: the committed service worker does not install on a self-hosted instance (see [Self-hosting](Self-Hosting#offline-use-and-the-service-worker)). Check the browser's network panel for any endpoint you still need to replace. See [Self-hosting](Self-Hosting) and [Desktop app](Desktop-App).

### Does self-hosting include real-time collaboration?

No. The README says: "draw.io does not support real-time collaborative editing in this version, currently." A self-hosted instance edits files in the storage you configure, without live co-editing.

### How do I turn off the cloud storage integrations?

Each integration has a URL parameter: `gapi=0` (Google Drive), `od=0` (OneDrive), `ms365=0` (Microsoft 365), `gh=0` (GitHub) and `gl=0` (GitLab). Dropbox and Trello are off unless enabled with `db=1` or `tr=1`. `offline=1`, `local=1`, `lockdown=1`, `stealth=1` and `demo=1` turn all of them off (`js/diagramly/Init.js`). In embed mode, Google Drive, OneDrive, GitHub, GitLab and Microsoft 365 are off unless enabled with `=1`. See [Storage backends](Storage-Backends) and the [URL parameters](https://www.drawio.com/docs/reference/supported-url-parameters/).

### Where is the server-side export?

It is not in this repository. Image exports are rendered in the browser when it can (`Editor.prototype.isExportToCanvas`). PDF export, and image export as a fallback, use the export service at `EXPORT_URL`. The Java back end's `/export` endpoint (`ExportProxyServlet`) only forwards requests to the service named by the server's `EXPORT_URL` environment variable. The public `js/PreConfig.js` sets `window.EXPORT_URL = null`, so a self-hosted copy has no export service and PDF export uses the browser's print dialog (`EditorUi.prototype.isPrintPdfExport`). Replace `null` with the URL of an export service to enable it. The [docker-drawio README](https://github.com/jgraph/docker-drawio#removed-variables) notes that the separate export server image has reached end of life. See [Import and export](Import-and-Export).

### Why does my change not show up?

- **You are not in development mode.** Without `?dev=1`, `index.html` loads the prebuilt `js/app.min.js` and the other bundles, so edits to the sources do nothing until you rebuild with Ant. With `?dev=1`, `bootstrap.js` loads the sources from `js/diagramly`, `js/grapheditor` and `mxgraph/src`.
- **The file is not rebuilt by the public build.** The Ant build compiles the prebuilt `mxgraph/mxClient.js`, not `mxgraph/src`, so changes to `mxgraph/src` appear only in development mode. The same applies to the other bundles built outside this repository (see below).
- **A service worker serves cached files.** Outside `*.diagrams.net` and `*.draw.io` the service worker is only enabled with `offline=1` or `enableSW=1` (`Editor.enableServiceWorker`). If you used one of them, open `clear.html` on the same host (it unregisters the service workers of the origin), load the editor once with `?offline=0&enableSW=1`, which makes `App.main` unregister the worker, or unregister it in the browser's developer tools.
- **The browser cache.** Reload with the cache disabled in the developer tools.

See [Getting started](Getting-Started), [Building](Building) and [Debugging](Debugging).

### Why are the minified bundles committed?

So that the repository runs without a build: you can serve `src/main/webapp` as it is. Some bundles also cannot be regenerated from this repository, because they are built outside it: `js/stencils.min.js`, `mxgraph/mxClient.js`, `js/elk/drawio-elk.min.js`, `js/mermaid/drawio-mermaid.min.js`, `js/libavoid-js/libavoid.min.js` and `js/plantuml/drawio-plantuml.min.js`. The Ant build uses or keeps these files as they are. See [Building](Building).

## Files and formats

### How do I read the XML inside a .drawio.png or .drawio.svg file?

- **PNG**: the editor writes a `tEXt` chunk with the keyword `mxfile` whose text is the URI-encoded file XML (`Editor.writeGraphModelToPng`). The reader, `Editor.extractGraphModelFromPng` in `js/grapheditor/Editor.js`, also accepts `zTXt` chunks and the keyword `mxGraphModel`.
- **SVG**: the `content` attribute of the root `<svg>` element holds the file XML, escaped as an attribute value. Older files may hold base64 or URI-encoded text there; `Editor.extractGraphModel` in `js/diagramly/Editor.js` handles all three.

The `<diagram>` elements inside may be compressed (next question). The [text tools](https://jgraph.github.io/drawio-tools/tools/text-tools.html) in jgraph/drawio-tools decode and decompress by hand. See [File format](File-Format).

### Why is the XML compressed, and how do I turn compression off?

A compressed `<diagram>` contains its `<mxGraphModel>` XML URI-encoded, raw-deflated and base64-encoded (`Graph.compress` and `Graph.decompress` in `js/grapheditor/Graph.js`). It makes files smaller but unreadable in diffs. New files are uncompressed by default (`Editor.defaultCompressed` is `false`). The `compressed` attribute of `<mxfile>` sets the mode per file, and you can toggle it under **File > Properties > Compressed**. The `compressXml` configuration key changes the default for a deployment. **Extras > Edit Diagram** always shows the `<mxGraphModel>` of the current page uncompressed. See [File format](File-Format).

### Can I edit exported SVG files in other tools?

That is outside the project's scope. The README says draw.io "is not an SVG editor" and that SVG export is intended for embedding in web pages, not for editing in other tools. To keep a diagram editable, export a `.drawio.svg` with an embedded copy and edit it in draw.io.

### What about Visio files?

- **Import**: `.vsdx` and `.vssx` files are parsed in the browser by `js/diagramly/vsdx/importer.js` (bundled in `extensions.min.js`). Binary `.vsd`, `.vss` and `.vst` files are first converted in the browser by the bundled converter (`DrawioVsd`, `EditorUi.prototype.convertBinaryVisio`). Only the files it cannot read, and the XML formats `.vdx` and `.vsx`, are sent to a conversion service at `VSS_CONVERT_URL` (`js/diagramly/Init.js`), which is not part of this repository and is not used when the editor is offline.
- **Export**: the editor built from this repository does not offer VSDX export. The menu item depends on `EditorUi.prototype.vsdxExportEnabled`, which returns `true` only when `getServiceName()` returns `'atlassian'` (it returns `'draw.io'`), and the source of the `VsdxExport` class is not in this repository.

See [Import and export](Import-and-Export).

## Shapes, styles and languages

### How do I add my own shapes or a shape library?

- **Libraries**: **File > New Library**, then drag shapes or images into it. Libraries are files in the [custom library format](https://www.drawio.com/docs/reference/format-custom-shape-library/) that can be loaded by URL with `clibs=U<url>`. [jgraph/drawio-libs](https://github.com/jgraph/drawio-libs) has examples.
- **Stencils**: **Arrange > Insert > Shape** edits a shape in the stencil XML language; [jgraph/svg2xml](https://github.com/jgraph/svg2xml) converts SVG to stencil XML.
- **Code**: a plugin can register shapes with `mxCellRenderer.registerShape` and add sidebar palettes.
- **Configuration**: the `libraries`, `defaultLibraries`, `enabledLibraries` and `defaultCustomLibraries` keys control what the sidebar shows.

See [Shapes and stencils](Shapes-and-Stencils) and [Configuration](Configuration).

### Where are the stencil XML sources?

Not in this repository. The built-in stencil sets ship in `js/stencils.min.js`, a compressed bundle keyed by file name (for example `alibaba_cloud.xml`), and the Ant build keeps that file as it is. The shapes written in JavaScript are in `src/main/webapp/shapes/`, and the sidebar palettes that use the stencils are in `js/diagramly/sidebar/Sidebar-*.js`. See [Shapes and stencils](Shapes-and-Stencils).

### How do I change the default style, fonts and colours?

With the editor configuration: `defaultVertexStyle` and `defaultEdgeStyle` for new shapes and connectors, `defaultFonts` and `customFonts` for the font list, `presetColors` and `customPresetColors` for the colour palette, `defaultColorSchemes` and `customColorSchemes` for the style presets, and `styles` and `css` for more. Set them in `window.DRAWIO_CONFIG` in `js/PreConfig.js`, in **Extras > Configuration**, or through the `configure` action in embed mode. The base stylesheet is `styles/default.xml`. See [Configuration](Configuration), [Styles](Styles) and the [configuration reference](https://www.drawio.com/docs/reference/configure-diagram-editor/).

### How do I change the UI language or fix a translation?

Use `?lang=<code>` with a code from `mxLanguageMap` in `js/diagramly/Init.js`, for example `de` or `pt-br`, or **Extras > Language**. The strings are in `src/main/webapp/resources/dia_<code>.txt`. Fix a wrong translation with a pull request against that file. See [Internationalization](Internationalization) and [Contributing](Contributing#translation-corrections).

## See also

- [Contributing](Contributing)
- [Getting support](Getting-Support)
- [Releases and versioning](Releases-and-Versioning)
- [Getting started](Getting-Started)
- [Self-hosting](Self-Hosting)
- [Embedding](Embedding)
- [File format](File-Format)
- [Internationalization](Internationalization)
