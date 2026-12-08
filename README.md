# Aman Singh — Web Developer Portfolio

Responsive static portfolio for an independent freelance developer serving small businesses and individual professionals, showcasing website and web application development services.

## Contact links configured
- Email: `query.buildwithaman@gmail.com`
- WhatsApp: `+91 87503 73394` (the link uses international digits: `918750373394`).

## Before publishing
- Replace concept projects with genuine work: screenshots, project summaries, live demo links and GitHub links where appropriate.
- The four project tiles are design concepts, not claims of delivered client projects. Keep this disclosure or replace the content with verified work.
- Review your professional background and service descriptions for accuracy.
- Do not publish client-confidential code, internal screenshots, customer data, credentials or proprietary architecture.

## Run locally
Open `index.html` in a modern browser. No build step or dependencies are required. Google Fonts are loaded online; system fonts will be used if unavailable.

## Free deployment with GitHub Pages
1. Create a GitHub account.
2. Create a **public** repository named `YOUR-USERNAME.github.io`.
3. Upload `index.html`, `style.css` and `script.js` to the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. After publishing, visit `https://YOUR-USERNAME.github.io`.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

GitHub Pages on GitHub Free is suitable for public repositories. Your source files and published website will be public.


## Ownership and license

This portfolio's original source code, design, layout, and written content are
proprietary and reserved by Aman Singh. See [`LICENSE`](LICENSE) for the
proprietary notice. Third-party assets and dependencies, if included, remain
subject to their own licenses.

## SHA-256 verification

The `SHA256SUMS.txt` file in this folder contains SHA-256 checksums for the
website source files and license. To verify them on Windows PowerShell, run:

```powershell
Get-FileHash .\index.html -Algorithm SHA256
Get-FileHash .\style.css -Algorithm SHA256
Get-FileHash .\script.js -Algorithm SHA256
Get-FileHash .\README.md -Algorithm SHA256
Get-FileHash .\LICENSE -Algorithm SHA256
```

The separately supplied `SHA256SUMS.txt` beside the ZIP also includes the
checksum of the final ZIP archive. A ZIP cannot contain its own final checksum
without changing that checksum, so the archive hash is supplied externally.
