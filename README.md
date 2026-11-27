# raiyanchoudhury.com

A one-page personal site in plain HTML and CSS. There is no framework, no build step and no JavaScript:
`public/` is exactly what gets deployed.

- `public/index.html` holds all the content: header, links, about, and one card per project. To add a project,
  copy a card and put its screenshot in `public/thumbs/` (about 960×600, JPEG).
- `public/style.css` holds the styles.
- `public/_redirects` holds short links (for example `/atlas`), which Cloudflare Pages serves as redirects.
- `public/icon.svg` is the browser-tab icon.

## Running locally

Open `public/index.html` in a browser, or serve it:

    python3 -m http.server -d public

## Deploying on Cloudflare Pages

In the Cloudflare dashboard, Workers & Pages → Create → Pages → Connect to Git, pick this repository, leave the
build command empty, set the build output directory to `public`, leave the root directory blank, and use `main`
as the production branch. Every push to `main` then redeploys the site; pushes to other branches get preview
links. The custom domain `raiyanchoudhury.com` (and `www`) is attached under the project's Custom domains tab.
