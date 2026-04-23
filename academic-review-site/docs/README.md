# The Academic Review Architecture — Hosted Deck

A static slide-viewer for the leadership briefing deck. Publishes to GitHub Pages and embeds in Coda.

## What's in here

```
site/
├── index.html                  ← the viewer
├── slides/
│   └── slide-01.jpg … slide-13.jpg
└── downloads/
    ├── Academic-Review-Architecture.pptx
    └── Academic-Review-Architecture.pdf
```

**No build step, no dependencies.** Open `index.html` locally to preview — everything runs client-side.

## How to publish on GitHub Pages

### Option A — publish from `/docs` on the default branch (simplest)

1. Copy the contents of `site/` into a `docs/` folder at the root of the repo you want to host it from.
2. Commit and push.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` (or whichever branch you pushed to) — folder: `/docs`
5. Save. GitHub Pages will publish at:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```
   First publish usually takes ~1 minute.

### Option B — publish from a `gh-pages` branch

1. Create a `gh-pages` branch.
2. Put the contents of `site/` at the root of that branch (so `index.html` sits at the branch root, not in a subfolder).
3. Push. In **Settings → Pages**, set source = `gh-pages` branch, folder `/` (root).

### Option C — dedicated repo at `<user>.github.io`

1. Create a repo named exactly `<your-username>.github.io`.
2. Push the contents of `site/` to the `main` branch root.
3. It serves from `https://<your-username>.github.io/` automatically.

## Embedding in Coda

Once your page is live (test the URL in a browser first), in Coda:

1. Add an `/embed` block where you want the deck.
2. Paste your Pages URL:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```
3. Coda will render the viewer inline. The viewer is responsive and works inside Coda's embed frame.

### Deep-linking to a specific slide

The viewer uses hash fragments, so you can link to any slide:

```
https://<your-username>.github.io/<repo-name>/#slide-5
```

Useful if you want different Coda pages to open the deck at a relevant slide.

## Viewer features

- **Navigation** — arrow keys, click on slide (left half = back, right half = next), or the arrow buttons that fade in on hover.
- **Other keys** — Space / PageDown = next; PageUp = previous; Home / End = first / last; F = fullscreen.
- **Touch** — swipe left / right on mobile and tablets.
- **Downloads** — the Download button in the header serves the raw `.pptx` and `.pdf` from the `downloads/` folder.
- **Deep links** — URL hash updates as you navigate (`#slide-1` through `#slide-13`).
- **Responsive** — scales down cleanly for embed frames and mobile.

## Re-publishing updates

If you rebuild the deck, replace files in place:

- New `.pptx` → copy to `docs/downloads/Academic-Review-Architecture.pptx`
- New slide images → re-run `pdftoppm -jpeg -jpegopt quality=85 -r 150 <new>.pdf slide` and replace `docs/slides/slide-*.jpg`
- Commit and push — Pages redeploys in a minute or two.

If you change the slide count or titles, edit the `SLIDES` manifest at the top of the `<script>` block in `index.html`.

## A note on the Office Online alternative

If you'd prefer to skip the HTML viewer entirely and just host the `.pptx`, you can embed it via Microsoft's Office Online viewer:

```
https://view.officeapps.live.com/op/embed.aspx?src=<URL-ENCODED-PPTX-URL>
```

The catch: the `.pptx` URL has to be publicly fetchable, and Office Online's rendering fidelity varies with font availability. The bundled HTML viewer here avoids that entirely — fonts, layout, and colors render exactly as designed because they're baked into the slide images.
