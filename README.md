# Quarto Profile Website

A minimal Quarto website for an academic/professional profile.

## Quick start

1. Open the folder in **RStudio**.
2. Install Quarto if needed: https://quarto.org/docs/get-started/
3. Render locally: `quarto render` (or click *Render* in RStudio).
4. Commit and push to GitHub.
5. In GitHub → *Settings* → *Pages*, choose **Deploy from a branch** → `main` branch and `/docs` folder.
6. Add your **custom domain** in Pages settings. GitHub will create a `CNAME` file in `docs/`.
7. In your domain DNS, create a CNAME for `www` pointing to `your-username.github.io`. For apex (@), use your DNS provider's ALIAS/ANAME if available, or A/AAAA per GitHub Pages docs.

## Customize
- Edit `_quarto.yml` for title, navbar, theme.
- Add entries to `references.bib` to populate Publications.
- Put your `CV.pdf` into `files/`.
