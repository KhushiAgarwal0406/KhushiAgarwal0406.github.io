# Khushi Agarwal — Portfolio

A single-file, dependency-free personal website. Open `index.html` in a browser to preview.

## Edit content
Everything (links, ratings, contest ranks, projects, achievements, skills, open-source entries) lives in the
`SITE` object near the bottom of `index.html`. Change a value, save and refresh. An empty string hides
that link or button so nothing looks broken.

| What | Where in `SITE` |
| --- | --- |
| LinkedIn URL | `linkedin: ""` |
| Resume | put your PDF at `assets/Khushi_Agarwal_Resume.pdf` (or set `resume` to a hosted PDF link) |
| Profile photo | `photo: "assets/khushi.jpg"` (square, ~800px) |
| Moments & Milestones photos | put images in `assets/moments/`, list them in `moments` (mark the award photo `featured: true`) |
| Ratings / problem counts | `platforms` and `profiles` |
| New project | copy an object in `projects` (`image` lets you use a real screenshot) |
| Open-source PRs | add to `openSource`; use status `Exploring`, `Open` or `Merged` |
| Contact form | set `contactFormEndpoint` to a Formspree (or similar) URL |

## Deploy (free)
**GitHub Pages:** create a repo (e.g. `KhushiAgarwal0406.github.io`), upload `index.html` and the `assets/`
folder, then Settings → Pages → deploy from the `main` branch. Netlify / Vercel: drag the folder in.

Fonts (Geist) and skill icons (Devicon) load from CDNs. If they can't load, the site falls back cleanly.
