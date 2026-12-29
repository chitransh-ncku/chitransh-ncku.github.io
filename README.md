# Ankush Saxena — Personal Academic Website

A responsive, single-page academic website built with plain HTML, CSS and JavaScript. No framework, build step or paid hosting is required.

## Files
- `index.html` — page content and structure
- `styles.css` — responsive visual design
- `script.js` — mobile navigation and current-year footer
- `assets/` — place your CV PDF and optional profile photo here

## Important edits before publishing
1. In `index.html`, replace `YOUR.EMAIL@university.edu` in both the email link and visible text with your professional email address.
2. Add your real Google Scholar, ORCID and LinkedIn profile URLs. The current links point to their general homepages.
3. Add your latest CV PDF at `assets/Ankush_Saxena_CV.pdf`. The download link is already configured for that filename.
4. Add a professional portrait if desired. The hero currently uses a custom abstract CSS illustration, so no placeholder portrait is shown.
5. Complete the publication metadata (journal, year, volume, pages and DOI) only after checking the final published record. Add or remove publication entries as needed.
6. Review the biography, research descriptions and institutional affiliation for accuracy before making the site public.

## Preview locally
Open `index.html` in a modern browser. You can also run a simple local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish free with GitHub Pages
1. Sign in or create an account at https://github.com/.
2. Create a new **public** repository named `YOUR-USERNAME.github.io`.
3. Upload the contents of this folder (the files should be at the repository root, with `index.html` at the top level).
4. Open **Settings → Pages**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. After GitHub Pages deploys, your site will be available at `https://YOUR-USERNAME.github.io/`.

For a custom domain, buy a domain from a registrar, configure its DNS records as described in GitHub Pages documentation, then enter it under **Settings → Pages → Custom domain**. Enable HTTPS after DNS verification.

## Notes
- This is a static website; it does not collect or store visitor data.
- Google Fonts are loaded from Google Fonts. If you prefer a fully offline site, remove the two font-related link elements in `index.html`; the CSS includes fallback fonts.
- Keep your CV and contact details current. Do not publish private information you do not want publicly accessible.
