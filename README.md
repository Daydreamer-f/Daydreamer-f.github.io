# Yusu Fang · Personal Homepage

Live at <https://daydreamer-f.github.io>.

One static page: plain HTML, CSS and JavaScript. No framework and no build step.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | All page content: bio, news, publications, education, experience |
| `assets/css/homepage.css` | Styles, including the light and dark themes |
| `assets/js/homepage.js` | Theme toggle, mobile menu, scroll reveal, news box height, preview video playback, background animation |
| `assets/img/` | Portrait, favicon, affiliation logos, publication preview images |
| `assets/video/` | Publication preview videos |

## Preview

Open `index.html` in a browser. It works offline.

## Editing

- **News:** copy an `<li>` in the News section, newest first. The box shows three entries; the rest scroll.
- **Publications:** copy an `<article class="publication-card">` block. For a video preview use
  `<video class="publication-video" src="…" poster="…" autoplay muted loop playsinline preload="metadata">`;
  for an image or GIF use `<img>`. Previews are shown in a 16:9 frame.
- After changing `homepage.css` or `homepage.js`, bump the `?v=` value where `index.html` loads them, so browsers fetch the new file.

## Deployment

GitHub Pages, *Deploy from a branch*: `main`, `/ (root)`. The empty `.nojekyll` file tells Pages to serve the files as they are.
