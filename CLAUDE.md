# toei-business-flows

東栄運輸 観光バス部の主要6業務フローを Mermaid/Tailwind で見せる静的 HTML repo。

## Stack

- Single-file static HTML
- Mermaid 10 via CDN/ESM
- Tailwind CSS Play CDN
- Noto Sans JP / Noto Serif JP
- GitHub Pages from the repository root

## Key commands

- `open index.html` - open locally
- `python3 -m http.server 8000` - serve locally at `http://localhost:8000/`

## Structure

- `index.html` - six flows, side navigation, process/sequence views
- `originals/` - source PNG/DOCX/PPTX materials
- `.nojekyll` - disables Jekyll on GitHub Pages
- `README.md` - flow list, source data, deployment notes

## Notes

- Published URL in README: `https://illhhd.github.io/toei-business-flows/`.
- Original materials are client/project source files; keep them within this repo boundary.
