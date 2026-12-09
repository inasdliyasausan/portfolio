# Inas Dliya Sausan: Portfolio

Static personal portfolio (HTML + CSS + JavaScript, no build step), ready for GitHub Pages.

## Structure

```
index.html            main page
assets/css/style.css  styles (white + midnight navy theme)
assets/js/main.js     menu, credential filters, scroll animation
assets/img/           favicon
certificates/         certificate PDFs linked from the site
documents/            thesis abstract
```

## Publish on GitHub Pages

1. Create a new public repository on GitHub. For the address `https://<username>.github.io`, name it exactly `<username>.github.io`. Any other name gives `https://<username>.github.io/<repo-name>`.
2. Upload every file and folder in this folder (keep the structure) using **Add file → Upload files**, then **Commit changes**.
3. Open **Settings → Pages**, under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. Wait 1–2 minutes and open the address shown on that page.

## Editing

- Text lives in `index.html`; each section is marked with a comment such as `<!-- EXPERIENCE -->`.
- Colours are CSS variables at the top of `assets/css/style.css` (`--navy-900` is the main navy).
- To add a certificate, put the PDF in `certificates/` and copy one `<a class="cred" ...>` block. `data-cat` sets its filter: `green`, `realestate`, `awards` or `language`.
- To add a CV download, put `cv.pdf` in `documents/` and add a button such as
  `<a class="btn btn-light" href="documents/cv.pdf" target="_blank">Download CV</a>` in the hero.
- To add a profile photo, save it as `assets/img/profile.jpg` and add an `<img>` in the hero card.

## Privacy note

Score reports (IELTS, TOPIK), offer letters and certificates that show date of birth or ID numbers are deliberately **not** included. The site says they are available on request.
