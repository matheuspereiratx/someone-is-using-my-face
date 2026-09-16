# Creator Impersonation Help

**Version 0.1.0** | Work in progress; see the roadmap.

Find places your own photos appear so you can report fake accounts quickly.

### In this version

- static HTML page with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

### Run

1. Open `index.html` in a browser, or serve the folder with `python -m http.server`.
2. Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Hosted face search from FaceOnLive: https://faceonlive.com/face-search-online/. This repo is the roll-your-own approach.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
