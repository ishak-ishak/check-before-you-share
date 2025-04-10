# check-before-you-share

![license](https://img.shields.io/badge/license-MIT-green)

A page for checking political images that may be fake or recycled. This repo is a static HTML page for voters and volunteers, with the face search widget on the page.

> Small and still changing.

## Setup

- [ ] Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- [ ] Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Good to know

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

Check with official sources for election information.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

## See also

This repo is the local, do-it-yourself version. The hosted demo lives at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## License

MIT
