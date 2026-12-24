# gtharp.github.io

George Tharp's personal site: plain HTML and CSS, no build step. GitHub Pages serves it from `main`.

- `index.html`: the home page with every project
- `mowmania/`: the app page, plus `support/` and `privacy/` for its App Store listing
- `mac-apps/`: the free Mac apps, with poster colours in `assets/mac-apps.css`
- `assets/site.css`: all styles. The day and night colours are the variables at the top; night follows the device setting.

Preview locally with `python3 -m http.server`, then open http://localhost:8000.

Text with `class="todo"` is a placeholder. Replace the words and remove the class. When a Mowmania page is finished, also remove its `noindex` line.
