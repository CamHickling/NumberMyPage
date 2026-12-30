# Page Against the Machine

A static, single-page app that adds page numbers to a PDF. Everything runs in the browser: files are never uploaded, and the page works offline.

## Use it locally

Open `index.html` in a browser. There is nothing to install or build.

## Deploy on GitHub Pages

1. Push `index.html` and `README.md` to the root of a repository's `main` branch.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute or so the app is live at `https://<username>.github.io/<repository>/`.

## Limits

- Password-protected or locked PDFs can't be edited.
- Adding numbers changes the file, so existing digital signatures will no longer validate.

## Credits

PDF editing by [pdf-lib](https://pdf-lib.js.org) 1.17.1 (MIT licence), included in `index.html`.
