# NumberMyPage

A static, single-page app that adds page numbers to a PDF. Everything runs in the browser: files are never uploaded, and the page works offline.

## What it can do

- Put numbers in any of six positions, with a live preview of your pages.
- Skip pages at the start, or leave out specific pages such as `1-3, 45`.
- Add text before or after the number, and leading zeros.
- Match the number size to each page's size, for reports with mixed page sizes.
- Put a white box behind each number. This covers what is underneath but does not delete it, so don't use it to hide private information.

Position, style and size choices are remembered in your browser. Your PDFs, page choices and custom text are not.

## Use it locally

Download the whole folder and open `index.html` in a browser. The `vendor` folder is needed for the preview. There is nothing to install or build.

## Deploy on GitHub Pages

1. Push `index.html`, `README.md` and the `vendor` folder to the root of a repository's `main` branch.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute or so the app is live at `https://<username>.github.io/<repository>/`.

## Limits

- Password-protected or locked PDFs can't be edited.
- Adding numbers changes the file, so existing digital signatures will no longer validate.

## Credits

PDF editing by [pdf-lib](https://pdf-lib.js.org) 1.17.1 (MIT licence), included in `index.html`.

Page preview by [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 (Apache 2.0 licence), in `vendor`.
