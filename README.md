# gtharp.github.io

George Tharp's personal site: plain HTML and CSS, no build step. GitHub Pages serves it from `main`.

- `index.html`: the home page with every project
- `mowmania/`: the app page, plus `support/` and `privacy/` for its App Store listing
- `stepframe/`: the app page, plus `support/` and `privacy/` for its App Store listing. The app links to these addresses, so don't move them.
- `mac-apps/`: the free Mac and iOS apps, with the Mac poster colours in `assets/mac-apps.css`
- `tip-jar/`: the Venmo link and QR code, linked from the home and apps pages
- `assets/icon.svg`: the GT icon. `favicon.ico` and `apple-touch-icon.png` are copies for older browsers and the iPhone Home Screen, so update all three together, and raise the `?v=` number in each page's head.
- `assets/site.css`: all styles. The day and night colours are the variables at the top; night follows the device setting.

Preview locally with `python3 -m http.server`, then open http://localhost:8000.

Text with `class="todo"` is a placeholder. Replace the words and remove the class. A page with `noindex` in its head stays out of search results; remove that line once the page is finished.
