# UTC — Unicode Text Cleaner

A single-page web tool that removes invisible and non-standard Unicode characters from text:
zero-width spaces, BOM, bidi controls, variation selectors, tag characters, non-breaking spaces,
smart quotes, em dashes and similar characters that show up in AI-generated text.

Live: [dbrgmnn.github.io/utc](https://dbrgmnn.github.io/utc/)

## How it works

Everything is in one static `index.html`: styles, the replacement rules and the cleaning logic.
No build step, no dependencies, no network requests. Text never leaves the browser.

- Characters with a printable ASCII equivalent are replaced (`—` → `-`, `“` → `"`, `…` → `...`).
- Invisible characters are removed.
- A zero-width character between two words becomes a single space so words do not fuse.
- Replaced and removed characters are highlighted in the result; the report groups them by code.

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml`, which publishes `index.html` to GitHub Pages.

## License

MIT — see [LICENSE](LICENSE).
