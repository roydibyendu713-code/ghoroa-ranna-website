GHOROA RANNA WEBSITE - FIRST DRAFT

Files:
- index.html: responsive landing page
- assets/: four supplied app screenshots

APK download is linked to the public GitHub Release:
https://github.com/roydibyendu713-code/ghoroa-ranna-downloads/releases/download/v1.0.0/Ghoroa.Ranna.apk

Deploy free with Cloudflare Pages:
1. Create a GitHub repository named ghoroa-ranna-website.
2. Upload index.html, README.txt, and the complete assets folder (keep paths unchanged).
3. In Cloudflare, open Workers & Pages > Create > Pages > Connect to Git.
4. Select ghoroa-ranna-website.
5. Framework preset: None. Build command: leave blank. Build output directory: / (or the repository root, as prompted).
6. Deploy. Cloudflare will provide a pages.dev URL.

To update the site later, edit index.html or replace/add images in assets, then commit changes to GitHub. Cloudflare Pages redeploys automatically when connected to Git.

Notes:
- Temporary text logo is used; replace later with the official card logo.
- Menu preview is transcribed from the three supplied weekday screenshots; verify current menu before public launch.
- The site is static; an admin dashboard / live menu database is a future separate phase.
