# Mermaid Studio

Paste [Mermaid](https://mermaid.js.org) syntax — or a plain `->` step list — and get a clean, exportable diagram. One HTML file, no build step, hosts anywhere that serves static files (GitHub Pages included). Everything renders locally in your browser; nothing is uploaded anywhere.

![Mermaid Studio, light theme](docs/screenshot-light.png)

## Features

- **Live preview** with graceful errors — while you type, the last good diagram stays on screen and the parse error is shown beneath the editor.
- **Auto-detected input.** Real Mermaid renders as-is. Headerless flowchart lines (`A --> B`) get wrapped in `flowchart` automatically. Plain step lists using `->` arrows are converted into a flowchart.
- **Step-list shorthand** with a TD / LR direction toggle and a *Copy as Mermaid* button, so you can graduate a quick sketch into real Mermaid source.
- **Save PNG** (1×–3× resolution) and **Save SVG**, both with theme background and comfortable padding baked in.
- **Share links** — the diagram is gzip-compressed into the URL hash. No server, no database; the link *is* the document.
- **Light & dark themes.** The Mermaid theme is tuned from a colorblind-validated palette; categorical colors (pie, git graphs, xy charts) pass CVD-separation checks in both modes.
- **Six built-in examples**, and your work persists in `localStorage` between visits.
- **Keyboard:** `Ctrl/Cmd+S` saves a PNG, `Ctrl/Cmd+Enter` re-renders immediately, `Tab` indents.

## The step-list shorthand

Not valid Mermaid — just a quick way to sketch a pipeline:

```text
untrusted HTTP bytes
    -> bounded, observable middleware
    -> typed extractors (path/query/auth/state/body)
    -> wire DTO
    -> fallible conversion and validation
    -> invariant-preserving domain command
    -> application service
    -> explicit response DTO / typed API error
    -> HTTP response
```

Rules:

- A line that doesn't start with `->` begins a new chain; each `->` line continues it.
- Inline chains work too: `a -> b -> c`.
- A blank line ends the current chain.
- **Repeating a label reuses the node**, which is how you branch and merge:

  ```text
  request -> authorized?
  authorized? -> load profile -> render page
  authorized? -> redirect to login
  ```

- Long labels wrap automatically; `"`, `#`, `<`, `>` are escaped for you.

Use the **Auto / Mermaid / Steps** switch above the editor to override detection either way.

## Deploy to GitHub Pages

1. Create a repository and push these files.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then pick `main` and `/ (root)`.
3. Your editor is live at `https://<user>.github.io/<repo>/`.

To run locally, just open `index.html` in a browser — no server needed.

## Notes

- Mermaid **11.12.0** is loaded from cdnjs, with jsDelivr and unpkg as automatic fallbacks. To upgrade, bump the version in the three `MERMAID_CDNS` URLs in `index.html`.
- Point the GitHub icon in the header at your repo (search for `TODO` in `index.html`).
- Dark theme:

  ![Mermaid Studio, dark theme](docs/screenshot-dark.png)

## License

[MIT](LICENSE). [Mermaid](https://github.com/mermaid-js/mermaid) is MIT-licensed by its authors.
