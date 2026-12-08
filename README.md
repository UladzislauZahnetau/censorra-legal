# Censorra legal site

Generated static pages for GitHub Pages. Edit the wording in Censorra, then rebuild. Do not edit the HTML in this repo by hand.

Source: `store/site/content.json` in [Censorra](https://github.com/UladzislauZahnetau/censorra).

```bash
node scripts/prepare-legal-site.mjs
```

The script writes this checkout (`../censorra-legal` by default, or `CENSORRA_LEGAL_DIR`).

## Pages

- https://uladzislauzahnetau.github.io/censorra-legal/
- https://uladzislauzahnetau.github.io/censorra-legal/privacy.html
- https://uladzislauzahnetau.github.io/censorra-legal/terms.html
- https://uladzislauzahnetau.github.io/censorra-legal/notices.html
- https://uladzislauzahnetau.github.io/censorra-legal/support.html
- Russian: the same paths under `https://uladzislauzahnetau.github.io/censorra-legal/ru/`

Contact: uladzislau.zahnetau@gmail.com

GitHub Pages serves this repo from the `main` branch, folder `/`.
