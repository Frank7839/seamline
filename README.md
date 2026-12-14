# Seamline

A seamless Instagram carousel maker that runs in the browser. You lay photos, video clips, text and stickers across one long canvas, and Seamline cuts it into slides. When people swipe the post, it reads as one continuous picture.

**Live:** https://seamline.franklin160371.workers.dev (Cloudflare Workers, main) · https://frank7839.github.io/seamline/ (GitHub Pages)

## What it does

- **One wide canvas, 2–20 slides** in 4:5 (1080×1350), 1:1 or 3:4 (1080×1440), with dashed cut lines and snapping to the cuts and slide centres.
- **Photos and video:** move, pinch, rotate, flip. **Crop** moves and zooms a photo inside its frame. Video clips trim to Instagram's 3–60 s per slide.
- **Frames:** classic, rounded, circle, arch, heart, Polaroid, stamp and film, with shadow and inner line. **Photo stickers** turn a photo into a bordered, shadowed shape.
- **Text:** a large font catalogue, including Hindi and Telugu faces.
- **Draw:** pen, marker and eraser, organised in groups of individual strokes.
- **Elements:** tapes, paper note, arrows, line, rectangle, circle, heart, star, burst.
- **Backgrounds:** colour, gradients that run across every slide, and paper, kraft, grid, dot, linen and film-black textures.
- **Looks:** one film look and grain applied to every photo and clip, so all the slides match.
- **Templates:** photo dump, before/after, photo essay, film-roll story and travel panorama, plus your own saved layouts with empty photo boxes.
- **Checks:** a warning when text or video sits on a cut, and an overlay showing the profile-grid crop of slide 1.
- **Preview:** a swipe preview of the post with the videos playing.
- **Export:**
  - full-size JPG or PNG per slide, and silent H.264 MP4 for video slides (made in the browser with WebCodecs)
  - a ZIP of everything, or a single panorama image
  - on Android, **Share to Instagram…** sends the slides straight to the share sheet
- **Caption box:** caption and hashtags with a 2,200-character and 30-hashtag counter, and a copy button.

## Saving

Carousels save automatically.

- **Opened from this site:** they're saved on your device, in this browser's storage (IndexedDB). They don't sync between devices, and clearing the site's data deletes them.
- **Opened inside Claude as an artifact:** they're saved to your private Claude storage and can be opened from any device.

## Install on your phone

Open the live link in Chrome, tap the ⋮ menu, then **Add to Home screen** (or **Install app**). After the first visit it opens like an app and works offline, apart from fonts that haven't loaded yet.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script in one file |
| `manifest.json`, `icon-*.png` | Lets the app install to the home screen |
| `sw.js` | Offline cache |
| `wrangler.jsonc`, `.assetsignore` | Cloudflare Workers config: serves the folder as static files, leaving out repo-only files |

There's no build step: edit `index.html` and push. GitHub Pages and the Cloudflare Worker both redeploy from `main` by themselves.

## Libraries

Loaded from CDNs at runtime:

- [JSZip](https://stuk.github.io/jszip/) 3.10.1 (MIT), for ZIP export
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) 5.2.1 (MIT), for MP4 files
- [Google Fonts](https://fonts.google.com/), under the SIL Open Font License

## Browser support

The latest Chrome is best, on Android and desktop.

- **Film looks** need canvas filters. They're missing in some Safari versions.
- **MP4 export** needs WebCodecs. If the browser doesn't have it, Seamline says so, and the photo slides still export.
