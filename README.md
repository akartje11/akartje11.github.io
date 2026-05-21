# amandakartje.com

Personal portfolio site, served at https://akartje11.github.io.

## Editing

The whole site is three files. No build step, no dependencies.

- `index.html` — all content (hero, essay, career, case studies, expertise, education, footer)
- `styles.css` — typography, layout, colors, responsive rules
- `assets/` — headshot, resume PDF, favicon

To change text, open `index.html` in any editor and edit directly. To change colors or spacing, edit the CSS variables at the top of `styles.css`.

## Previewing locally

```bash
cd ~/akartje11.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploying

GitHub Pages serves the `main` branch automatically. Any push to `main` ships to the live site within about a minute.

```bash
git add .
git commit -m "Update copy"
git push
```

## Replacing assets

- Headshot: replace `assets/headshot.jpg` (keep the filename, 3:4 portrait crop works best)
- Resume: replace `assets/amanda-kartje-resume.pdf` (keep the filename)
