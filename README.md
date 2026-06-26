# Hemant — Portfolio

A single-file, dependency-free personal portfolio (modern dark theme) for an M.Sc. Data Science student & AI / Full-Stack developer based in Berlin.

## What's inside
- `index.html` — the entire site (HTML + CSS + JS in one file, no build step).
- `Main-CV.pdf` — your CV, linked from the "Download CV" button *(add this — see below)*.

## Add your photo and CV (two files to drop in)
The site already has a slot for both — just add these two files into this `portfolio` folder:

1. **`photo.jpg`** — your profile photo. The site auto-detects `photo.jpg`, `photo.jpeg`, or `photo.png`,
   so just name your file `photo` with its existing extension (e.g. `photo.jpeg`).
   Until you add it, the hero shows a clean "H" placeholder, so the site still looks finished.
2. **`Main-CV.pdf`** — your CV, for the Download CV button. Rename your `Main CV.pdf` copy, keeping the hyphen.

A square/portrait photo works best (it's shown in a circle).

## Run locally
Just open `index.html` in a browser. That's it.

## Deploy free (pick one)
**GitHub Pages**
1. Create a public repo named `Hemantss578.github.io` (or any repo) and push these files.
2. Repo → Settings → Pages → Source: `main` / root.
3. Live at `https://hemantss578.github.io`.

**Vercel** — import the repo at vercel.com, framework: "Other", deploy. Done.

**Netlify** — drag-and-drop this folder onto app.netlify.com/drop.

## Customise
- All colors live in the `:root` CSS variables at the top of `index.html`.
- Project cards: each is a `.card` block in the `#projects` section. As you finish a "Building" project, swap `badge building` → `badge live`, add a real demo link in `.card-links`, and update the GitHub URL.
- Links currently point to your GitHub (`Hemantss578`), LinkedIn (`hemant578`) and email.

## Recommended next steps
- Replace the placeholder GitHub links with each project's actual repo URL.
- Add a live-demo link + screenshot/GIF per project as you ship them.
- Pin your best 3 repos on your GitHub profile and add a profile README.
