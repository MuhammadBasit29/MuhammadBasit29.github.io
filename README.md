# muhammadbasit29.github.io

Personal portfolio: plain HTML, CSS and JavaScript, hosted free on GitHub Pages.

## Deploy (5 minutes)

1. On GitHub, create a **public** repo named exactly `MuhammadBasit29.github.io`.
2. Upload `index.html`, `style.css`, `script.js`, `README.md` and an `assets/` folder.
   Or from a terminal:
   ```bash
   cd portfolio
   git init && git add . && git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/MuhammadBasit29/MuhammadBasit29.github.io.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `root` → Save.
4. In about a minute the site is live at **https://muhammadbasit29.github.io**

## Things to fill in

| What | Where |
|---|---|
| Profile photo | add `assets/profile.jpg` (portrait, ~800×1000). Initials show until you add it |
| Resume | add `assets/resume.pdf` |
| LinkedIn URL | search `YOUR-LINKEDIN` in `index.html` (2 places) |
| Email | search `your.email@example.com` in `index.html` |
| Work history | the second entry in the Experience section |
| Project screenshots (optional) | `assets/project-agents.png`, or add an `<img>` inside any `.project-shot` |

## Editing

- Add a project: copy an `<article class="project">` block and change the number, text and tags.
- Colors: change `--accent` / `--accent-2` at the top of `style.css`.
- Dark/light toggle and scroll animations are in `script.js`.
