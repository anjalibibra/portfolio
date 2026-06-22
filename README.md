# Anjali Bibra — Portfolio

A personal portfolio site styled as live API documentation for "anjali/api v1.0.0" — projects
are endpoints, skills are a schema, and the achievement log reads like a request history.

## Files

```
portfolio/
├── index.html
├── style.css
├── script.js
├── assets/
│   └── Anjali_Bibra_Resume.pdf   ← powers the "Download résumé" button
└── README.md
```

No build step, no dependencies. It's plain HTML/CSS/JS.

## Before you push: one thing to fix

Every "View repository →" link on a project card currently points to your GitHub profile
(`github.com/anjalibibra`) as a placeholder, since I didn't have individual repo URLs for each
project. In `index.html`, search for `View repository` and swap each `href` for the real repo
link, e.g.:

```html
<a href="https://github.com/anjalibibra/document-intelligence" ...>View repository →</a>
```

If a project isn't public yet, you can also just point it at your profile or remove the link.

## Run it locally

Just open `index.html` in a browser — everything's static. Or, for a local server:

```bash
cd portfolio
python3 -m http.server 8000
# visit http://localhost:8000
```

## Push to GitHub

```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/anjalibibra/YOUR-REPO-NAME.git
git push -u origin main
```

## Deploy with GitHub Pages (free hosting)

1. Push the repo as above.
2. On GitHub: **Settings → Pages**.
3. Under "Build and deployment", set **Source** to "Deploy from a branch".
4. Pick branch `main`, folder `/ (root)`, then **Save**.
5. Your site goes live at `https://anjalibibra.github.io/YOUR-REPO-NAME/` within a minute or two.

If you name the repo `anjalibibra.github.io` exactly, it'll be served at the root of that URL
instead (`https://anjalibibra.github.io/`), which reads cleaner on a resume.

## Customizing

- **Colors / fonts**: all defined as CSS variables at the top of `style.css` under `:root`.
- **Copy**: all section text lives directly in `index.html`, organized by section id
  (`about`, `skills`, `projects`, `achievements`, `education`, `contact`).
- **Resume file**: replace `assets/Anjali_Bibra_Resume.pdf` with an updated version any time —
  same filename, the download button picks it up automatically.
