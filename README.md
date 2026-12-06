# Andrés Vargas · Portfolio

Static website (one `index.html`, no build step). Hosted free on GitHub Pages.

## Deploy on GitHub Pages (about 5 minutes)

1. Sign in to GitHub as **Ranarcoiris** and create a new **public** repository named exactly `ranarcoiris.github.io`.
2. Click **Add file → Upload files** and upload `index.html` (and the `assets/` folder when you have photos).
3. Go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at **https://ranarcoiris.github.io** and stays online for free.

Optional: buy a domain (e.g. `andresvargas.dev`, about 10–15 USD/year) and add it under **Settings → Pages → Custom domain**.

## Adding photos and videos

Put files in `assets/` (JPG/PNG/WebP, ideally under 500 KB each; for videos, prefer a YouTube link) and add, inside the project's `<article>`:

```html
<div class="media">
  <img src="assets/haptic-1.jpg" alt="Haptic wristband prototype">
  <img src="assets/haptic-2.jpg" alt="Testing with medical students">
</div>
```

## Adding a CV download

Export a public version of the CV **without the references' phone numbers and emails**, save it as `assets/CV_Andres_Vargas.pdf`, and add this button in the hero:

```html
<a class="btn" href="assets/CV_Andres_Vargas.pdf">Download CV</a>
```
