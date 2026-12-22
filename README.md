# Able C+M website

Static site for Able Construction and Maintenance. No build step.

## Run it

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

## GitHub Pages deployment

The included [Pages workflow](.github/workflows/pages.yml) deploys the repository
root whenever `main` is pushed or the workflow is started manually.

In the repository on GitHub:

1. Open **Settings > Pages**.
2. Set **Source** to **GitHub Actions**.
3. Push the repository's `main` branch (or run **Deploy static site to GitHub Pages**
   from **Actions**).

The deployed URL is shown in the workflow run and in **Settings > Pages**.

## Layout

- `index.html`: all pages, styles and JavaScript
- `images/`: logo and photos

## Not done yet

- Links marked `data-todo` (contact, social and inquiry links) show a placeholder message.
- There are no contact or application forms.
- The Space Grotesk font loads from Google Fonts.
