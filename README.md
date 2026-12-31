# Sunni website (Quarto)

Preview locally:  quarto preview
Build:            quarto render

## Publish on GitHub Pages
1. Create a public repo named USERNAME.github.io on github.com
2. In this folder run:
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
   git push -u origin main
3. On GitHub: Settings > Pages > Source = "GitHub Actions"
4. Replace USERNAME in _quarto.yml (site-url), then push again.

## Edit content
Each page is a .qmd file. The home page is index.qmd. Colours and fonts are in custom.scss.
Before publishing, read the private checklist at the end of Sunni_Academic_Website_Content_Master.md.
