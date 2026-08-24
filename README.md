# Maaditech — Website Project

## Folder structure

```
maaditech-project/
├── index.html          ← THE site. Deploy this. Single-file, fully
│                          responsive, no build step.
├── README.md            ← this file
├── .gitignore
├── assets/
│   └── maaditech-logo.png   ← source logo, for future pages/edits
│                               (index.html embeds its own base64
│                               copy, so this isn't required at
│                               runtime — it's here for you to reuse
│                               when building the next pages)
└── archive/              ← earlier iterations, kept for reference only.
    │                        Not needed to run or deploy the site.
    ├── 01-desktop-only.html       (first pass, no mobile pattern)
    ├── 02-mobile-only.html        (mobile-specific build, standalone)
    └── 03-unified-responsive.html (same content as index.html —
                                      duplicate kept for history)
```

Only `index.html` needs to go live. Everything else in this folder
is working history / source material for whoever builds the next
nine pages.

## About index.html

Single-file, fully responsive homepage. No build step, no external
assets besides Google Fonts (loaded via CDN link tags) — the logo is
embedded as base64 inside the HTML, so this file works standalone if
you just double-click it locally, and nothing breaks from a bad
relative path once it's hosted.

**Live breakpoints (resize the browser — no reload needed):**
- Phone `<760px` — drawer nav + bottom CTA bar, tap-through "how it
  works" stepper, swipeable carousels, accordion footer
- Tablet `760–1023px` — floating pill nav, 2-column grids, sticky-scroll
  "how it works," alternating channel-visual blocks, 4-column footer
- Laptop `1024–1919px` — same structural set as tablet, 3-column grids
- Projector `≥1920px` — wider container, larger fluid type

## Publish on GitHub Pages

1. Create a new repo on GitHub (or use an existing one).
2. Add this `index.html` to the **repo root**.
3. Commit and push:
   ```
   git init
   git add index.html
   git commit -m "Add Maaditech homepage"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
4. On GitHub: **Settings → Pages → Source → Deploy from a branch**,
   select `main` and `/ (root)`, then Save.
5. GitHub gives you a live URL, typically:
   `https://<your-username>.github.io/<repo-name>/`
   (First deploy can take a minute or two.)

To use a **custom domain**, add a `CNAME` file to the repo root
containing just your domain (e.g. `maaditech.com`), then point your
domain's DNS at GitHub Pages per
[GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Known placeholders / follow-ups

- Footer links to `privacy.html` and `terms.html`, which don't exist
  yet — those are two of the pages still to build. Until then those
  links will 404 on the live site; either build them next or point
  the links elsewhere temporarily.
- Nav links to `#capabilities`, `#work`, `#insights` etc. are in-page
  anchors for sections that exist on this homepage, except `#work`
  and `#insights`, which are placeholders for the future Case
  Studies and Insights pages — update those hrefs once those pages
  exist.
- Dashboard section is intentionally illustrative (no invented
  metrics) — wire it to real data once you have it.
