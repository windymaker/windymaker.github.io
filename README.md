# windymaker.github.io

Source for my portfolio at **https://windymaker.github.io/**.

The site is plain HTML and CSS with no build step, no dependencies, no trackers and no external requests. GitHub Pages serves it from the `main` branch, repository root.

## What is here

| Path | Purpose |
|---|---|
| `index.html` | Home page: short introduction, a Projects section with two entries, and an about section. |
| `lanekeeper/index.html` | Team project walkthrough for TeamWork LaneKeeper (NULL 5 / G09). |
| `assets/site.css` | Shared styles for the home page and the case study. |
| `assets/favicon.svg`, `favicon.ico` | Site icons. |
| `assets/xiaozhuang-preview.png` | Screenshot of the personal project, captured from the live build. |
| `assets/lanekeeper-*.png` | Screenshots of the team project's final build. |

## Linked projects

- **小状 · Six Moods** — source: <https://github.com/windymaker/xiaozhuang> · live demo: <https://windymaker.github.io/xiaozhuang/>
- **TeamWork LaneKeeper** — shared release: <https://github.com/windymaker/TeamWork-LaneKeeper/releases/tag/v1.0> · walkthrough: <https://windymaker.github.io/lanekeeper/> · source: <https://github.com/windymaker/TeamWork-LaneKeeper>

## Preview locally

```powershell
cd github_homepage
python -m http.server 8000
# open http://127.0.0.1:8000/
```

No install step is required. The page uses system fonts; the project screenshots are stored in `assets/`.

## Checks before publishing

- Browser checks at 360, 390, 500, 768, 1280 and 1440 px: no horizontal overflow, no console/page errors, no failed local requests, no external requests.
- Images load and all internal links resolve.
- Live GitHub Pages URLs, source links, the team release and the personal demo were checked while signed out.
- Screenshots are from my own projects. The team project screenshots were captured from the team's final build; the personal project screenshot is from the live demo.

## Credits and AI use

- The page structure, CSS and copy were prepared for Week 12 of GEC019F with help from **DeepSeek Harness (DSH)** for the AI-allowed parts (publishing, page implementation, editing and packaging). The NO AI sections of the assignment (signed-out verification record and learning summary) are left for the student to complete separately.
- **小状 · Six Moods** is my own project; its font credit and licence are in the [project repository](https://github.com/windymaker/xiaozhuang).
- **TeamWork LaneKeeper** was built with Team NULL 5 (G09); the shared release and full team credits are in the [team repository](https://github.com/windymaker/TeamWork-LaneKeeper).
- No third-party CSS, JavaScript, images, icon sets or analytics are used by this site.
