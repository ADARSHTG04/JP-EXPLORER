# Japanese Word Explorer (Installable Web App & Python Edition)

An installable Progressive Web App (PWA) for learning Japanese vocabulary across **Hiragana**, **Katakana**, and **Kanji**, powered by 7,811 JLPT N5–N1 words from [OpenJLPT](https://github.com/evanclan/OpenJLPT).

## Install as a Phone or Desktop App (GitHub Pages)

1. Upload all files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) to the root of your GitHub repository (`main` branch).
2. Enable **Settings → Pages → Deploy from a branch (`main`, `/ (root)`)**.
3. Open your live link (`https://<your-username>.github.io/<your-repo-name>/`):
   - **Android (Chrome) / Windows / Mac:** Tap the **⬇ Install App** button at the top (or Chrome's **Install app** menu option).
   - **iPhone / iPad (Safari):** Tap **Share → Add to Home Screen**.
4. Once opened once online, the service worker (`sw.js`) caches the app and dictionary so it works offline!

## Optional: Package as an Android `.apk`

1. Visit [https://www.pwabuilder.com/](https://www.pwabuilder.com/).
2. Paste your live GitHub Pages URL and click **Start**.
3. Click **Package for Stores → Android → Generate Package** to download an installable Android `.apk`.

## Optional: Run the Python Desktop Version

```bash
python3 japanese_word_explorer.py
```
