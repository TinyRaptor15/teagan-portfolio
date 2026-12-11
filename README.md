# Teagan J. Smith — Quarto portfolio

Minimalist Forest & Sage data science portfolio built with Quarto.

## Preview in Positron

1. Install Quarto from https://quarto.org/docs/get-started/
2. Open this folder in Positron.
3. Open a terminal and run `quarto preview`.
4. Edit `.qmd` files and `styles.css`; save to refresh the preview.

## Customize

- Replace the editable biography in `about.qmd`.
- Replace `assets/profile-placeholder.svg` with your own image and update the image path in `index.qmd`.
- Add project `.qmd` files to the appropriate folder, then link them in that category's `index.qmd`.
- When your résumé is ready, put `resume.pdf` under `assets/` and uncomment the PDF link in `resume.qmd`.
- Set your GitHub Pages URL in `_quarto.yml` by replacing `YOUR-USERNAME`.

## Publish on GitHub Pages

1. Create a public GitHub repository named `teagan-portfolio`.
2. In the Positron terminal:

```powershell
git init
git branch -M main
git add .
git commit -m "Create Quarto portfolio"
git remote add origin https://github.com/YOUR-USERNAME/teagan-portfolio.git
git push -u origin main
quarto publish gh-pages
```

3. In repository Settings > Pages, confirm the `gh-pages` branch is the publishing source.
4. Site URL: `https://YOUR-USERNAME.github.io/teagan-portfolio/`.

The project has no published research assistant material. The three project categories are empty until you add your own work.
