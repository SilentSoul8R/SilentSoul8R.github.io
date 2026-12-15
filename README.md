# Muhammad Abdullah, Portfolio

Personal portfolio of **Muhammad Abdullah**, Computer Engineering student at UET Lahore, Web Development Lead at ACM UET Lahore and Co-Founder of Aquarius Softworks.

**Live site:** https://silentsoul8r.github.io/

![Portfolio preview](og.jpg)

## What's inside

- About, an experience timeline, projects, skills, certificates and contact
- Live AI apps (Student Stack, AI Timetable Generator, Pro-Generator AI and more), with screenshots
- 13 certificates in a filterable gallery with a full-screen viewer
- Built mobile-first, with a full-screen menu, swipeable project cards and a sticky contact bar on phones
- No framework or build step: one `index.html` with plain HTML, CSS and JavaScript

## Structure

```
index.html      the whole site
favicon.svg     tab icon
og.jpg          link-preview image (LinkedIn, WhatsApp, etc.)
certs/          certificate images (full size + thumbnails)
shots/          app screenshots, project logo and game poster
.nojekyll       tells GitHub Pages to serve files as-is
```

## Deploy on GitHub Pages

1. Create a public repository named **`SilentSoul8R.github.io`**. That name puts the site at the root address, `https://silentsoul8r.github.io/`.
2. Push these files to the `main` branch, keeping the same folder structure.
3. In the repo, go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then pick **`main`** and **`/ (root)`**, and save.
4. The site goes live within a minute or two.

If you use a different repository name, such as `portfolio`, the site will be at `https://silentsoul8r.github.io/portfolio/`. In that case, update the `og:url`, `og:image` and `canonical` addresses near the top of `index.html` to match.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

then visit http://localhost:8000.

## Editing

All content is plain HTML in `index.html`, one section after another: hero, about, experience, projects, skills, certificates and contact. To add a certificate, put the image in `certs/` and copy one of the existing certificate buttons.
