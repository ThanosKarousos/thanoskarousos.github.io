# Thanos Karousos — CV Website

An online portfolio for me. Some notes about local development are below. Enjoy!

## Preview locally

Open `index.html` in a browser, or run a small local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Customize

Update content in `index.html`. Design tokens and responsive styles are in
`styles.css`; color-theme and print behavior are in `script.js`.

The public version intentionally excludes the CV's phone number and birth year.
Add those only if you want them publicly visible.

## Publish with GitHub Pages

1. Push this repository to GitHub as `YOUR-USERNAME.github.io`.
2. Open **Settings → Pages** in the repository.
3. Select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder.

The page will then be available at `https://YOUR-USERNAME.github.io`.
