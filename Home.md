This is the developer wiki for the [draw.io source code](https://github.com/jgraph/drawio): how to run, build, host, embed, extend and understand it. It is written for people working with the code. If you want to learn how to *use* draw.io, the user manual and reference live at **[drawio.com/docs](https://www.drawio.com/docs/)**.

draw.io is a diagramming and whiteboarding application written in plain browser JavaScript. The editor runs entirely in the browser; there is no build step for development and no npm package. The same code powers [app.diagrams.net](https://app.diagrams.net), the [desktop app](Desktop-App), the embeddable editor and the viewer.

> **Code pull requests are not accepted.** draw.io is developed by the core team. You can help with precise bug reports, feature requests, security reports and translation fixes (the one kind of pull request that is welcome) — see [Contributing](Contributing).

## Start here

| I want to… | Read |
|---|---|
| Run the editor from source in five minutes | [Getting started](Getting-Started) |
| Understand how the code is organised | [Architecture](Architecture), then [Code map](Code-Map) |
| Build the minified bundles or the .war | [Building](Building) |
| Run my own instance | [Self-hosting](Self-Hosting), [Configuration](Configuration), [Storage backends](Storage-Backends) |
| Put the editor or the viewer inside my application | [Embedding](Embedding) |
| Add a feature without forking | [Plugins](Plugins), [Extending the editor](Extending-the-Editor) |
| Add my own shapes or shape libraries | [Shapes and stencils](Shapes-and-Stencils) |
| Read or generate .drawio files from my own code | [File format](File-Format), [Graph model](Graph-Model), [Styles](Styles) |
| Import from or export to other formats | [Import and export](Import-and-Export) |
| Find out why something does not work | [Debugging](Debugging), [FAQ](FAQ) |
| Report a bug or a vulnerability | [Contributing](Contributing), [Security](Security) |

## All pages

**Get started**
- [Getting started](Getting-Started) — clone, serve, development mode, first change
- [Building](Building) — the Ant build, bundles, the .war
- [Debugging](Debugging) — development mode, browser tools, common problems

**Concepts**
- [Architecture](Architecture) — layers, startup, data flow, invariants
- [Code map](Code-Map) — where the code for each feature lives
- [Graph model](Graph-Model) — cells, geometry, transactions, events, undo
- [Glossary](Glossary) — the vocabulary used in the code

**Guides**
- [Self-hosting](Self-Hosting) — static hosting, Docker, .war, server endpoints
- [Configuration](Configuration) — URL parameters, global variables, `Editor.configure`
- [Storage backends](Storage-Backends) — Google Drive, OneDrive, GitHub and others; your own OAuth apps
- [OneDrive app registration](Setting-up-a-OneDrive-project-to-use-with-diagrams.net)
- [Embedding](Embedding) — embed mode, the viewer, lightbox URLs
- [Diagrams in GitHub](Embed-Diagrams) — editable diagrams in READMEs and wikis
- [Plugins](Plugins) — writing and loading plugins, recipes
- [Extending the editor](Extending-the-Editor) — actions, menus, toolbar, format panel, sidebar, dialogs
- [Shapes and stencils](Shapes-and-Stencils) — JS shapes, the stencil XML language, libraries
- [Import and export](Import-and-Export) — every format and where it is converted
- [Desktop app](Desktop-App) — the Electron build and its command line
- [Internationalization](Internationalization) — UI strings and languages

**Reference**
- [File format](File-Format) — `.drawio` XML, compression, editable PNG and SVG
- [Styles](Styles) — style strings, the stylesheet, changing styles in code
- [Coding conventions](Coding-Conventions) — the house style of the code base
- [Security](Security) — the threat model and the rules for code that renders diagrams
- [Related repositories](Related-Repositories) — desktop, Docker, libraries, tools

**Project**
- [Contributing](Contributing) — bug reports, feature requests, translations, forks and trademarks
- [Releases and versioning](Releases-and-Versioning) — version numbers, releases, compatibility
- [FAQ](FAQ) — short answers to common developer questions
- [Getting support](Getting-Support) — where to ask about which product
- [Stale bot FAQ](Stale-bot-FAQ) — why old issues get closed

## Key facts

| | |
|---|---|
| Language | Plain browser JavaScript, no ES modules, no npm in the app |
| Layers | `mxgraph/` (graph library) → `js/grapheditor/` (generic editor) → `js/diagramly/` (the draw.io app) |
| Run from source | Serve `src/main/webapp/` with any static web server, open `index.html?dev=1` |
| Build | Apache Ant + Google Closure Compiler in `etc/build/`; minified bundles are committed |
| File format | XML (`<mxfile>`), optionally compressed per page |
| Licence | Apache 2.0 for the code; see the [README](https://github.com/jgraph/drawio#license) for the terms on icons and stencils, and for trademark use |
| User docs | [drawio.com/docs](https://www.drawio.com/docs/) |
