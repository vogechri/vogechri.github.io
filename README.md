# Personal homepage

Static, single-file homepage (`index.html`), no build step.

## Publish with GitHub Pages
1. Sign in to your **personal** GitHub account (`vogechri`), not the Microsoft-managed account.
2. Create a public repository named `vogechri.github.io`.
3. Push this folder:
   ```bash
   git init -b main
   git add index.html README.md images/ launch_video_r21_phone.mp4
   git commit -m "Add homepage"
   git remote add origin https://github.com/vogechri/vogechri.github.io.git
   git push -u origin main
   ```
4. In the repository, open **Settings → Pages** and select **Deploy from a branch**, `main`, `/ (root)`.
5. The site appears at https://vogechri.github.io after about a minute.

## Editing
- News items are in the list below the introduction; link them to the corresponding publication's `id`.
- Publications are plain HTML blocks inside `index.html`; copy an existing `<div class="pub">` block to add one.
- Paper thumbnails live in `images/` (cropped from each paper's first figure); reference them with
  `<img class="thumb" src="images/<name>.jpg" alt="...">` in place of a `venue-tag` div.
- Profile photo: `images/photo.jpg` is shown by default; `images/photo_hover.jpg` fades in on mouse-over.
  Replace either file (square images work best) to change them.
- The DMap demo uses `launch_video_r21_phone.mp4` with `images/dmap.jpg` as its poster and publication thumbnail.
  The image is the reconstruction teaser from Figure 1 of the [DMap paper](https://arxiv.org/abs/2612.35478).
  The player loads the video only when requested. Include both files when publishing.
