Common Ground — Frontend Starter

This repository contains a minimal static frontend for the Common Ground site.
It uses Bootstrap 5.3.8 (via CDN) and a few local styles and scripts.

Files

- index.html — main static page with hero and about sections
- styles.css — local stylesheet (custom nav, hero, about styles)
- assets/ — images used by the site (logo, hero, etc.)

Quickstart

1. Open `index.html` in your browser (no server required) or serve the folder with a small static server for correct CORS/paths:

=

Bootstrap

- The project links Bootstrap 5.3.8 from jsDelivr CDN in `index.html`.
- SRI integrity attributes were added for the CSS and JS. If you replace the CDN files, update the SRI hashes accordingly.

Customizations

- Change the hero background by editing the `--hero-image` CSS variable on the hero section in `index.html`:

```html
<section
  class="hero"
  style="--hero-image: url('./assets/your-image.jpg')"
></section>
```

- Colors are primarily defined in `styles.css`. The nav color is `#003239` and the green accent is `#10b981`.

Notes

- This is a static, client-side skeleton intended as a starting point.
