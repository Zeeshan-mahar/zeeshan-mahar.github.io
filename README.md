# Personal portfolio — Zeeshan Ahmed

Solution Architect · AWS serverless, microservices and event-driven backend systems.

**Live site:** https://zeeshan-mahar.github.io/

A single-file static site. No build step, no dependencies, no framework — `index.html`
contains the markup, styles and scripts, with the hero portrait embedded inline.

## Structure

| File | Purpose |
|---|---|
| `index.html` | The entire site |
| `Zeeshan_Ahmed_Resume.pdf` | Linked from the hero download button |

## Notes

- The hero diagram is hand-authored SVG, animated with CSS `stroke-dashoffset`.
- Typography: Bricolage Grotesque (display), Public Sans (body), IBM Plex Mono (data).
- Responsive to mobile, keyboard-focus visible, and `prefers-reduced-motion` respected.

## Local preview

Open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
```

## Deployment

Hosted on GitHub Pages from the `main` branch, root directory.
Any push to `main` republishes the site within a minute.

---

Karachi, Pakistan · [LinkedIn](https://www.linkedin.com/in/zeeshan-ahmed-17466b150/) · zeeshanmahar@outlook.com
