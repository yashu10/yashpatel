# Portfolio Website

A fast, responsive, static portfolio site (plain HTML, CSS and a little JavaScript). No build step, no dependencies, so it deploys anywhere.

```
index.html      home page
resume.html     online resume viewer (no download needed)
projects/       12 detail pages (8 case studies + web, branding, social, Darshan, Projexel)
styles.css      all styles
script.js       mobile menu, scroll animations, image zoom
favicon.svg     browser tab icon
assets/img/     covers, hero image and project screens
```

## 1. Customise it (do this first)

Search the project for `TODO` and replace:

| What | Where |
|---|---|
| Your name, hero text, about text | `index.html` |
| Behance links | project pages and the contact section link to your Behance profile (`behance.net/yashp11`). For a link to one specific Behance project, edit the `View more on Behance` button in that file in `projects/` |
| Email, phone and social links | contact section in `index.html` (and `resume.html` for the email) |
| Resume | replace `assets/resume.pdf` with a new PDF (same name) |
| Your photo | replace `assets/img/photo.webp` (4:5 ratio, e.g. 880 x 1080) |
| Site URL for link previews | `og:` meta tags in `index.html` (optional) |

To change text on a detail page, edit the matching file in `projects/`. To change a cover image, replace the PNG in `assets/img/` with a new one (same file name, 808 x 632 or larger).

## 2. Run it locally

Just open `index.html` in your browser. Or, for a local server:

```bash
npx serve .
```

## 3. Deploy

### Option A: Vercel (recommended)

1. Push this folder to a GitHub repository.
2. Go to vercel.com → **Add New → Project** → import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty.
4. Click **Deploy**. You get a `your-project.vercel.app` link. Add your own domain under **Settings → Domains**.

### Option B: GitHub Pages

1. Push this folder to a GitHub repository (files at the repository root).
2. Repository **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

All links in the project are relative, so both options work without changes.

## Git commands (first time)

```bash
git init
git add .
git commit -m "Add portfolio website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```

## Notes

- The font (Plus Jakarta Sans) is hosted in assets/fonts, so no external requests are needed.
- Images are compressed WebP files (about 3 MB for the whole site). To change an image, convert your new image to `.webp` (for example at squoosh.app) and keep the same file name.
- `assets/img/og-image.jpg` is the picture used in WhatsApp/LinkedIn link previews.
- The design source is in Figma (page "Portfolio Website").
