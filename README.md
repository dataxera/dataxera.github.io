# Dataxera — Corporate Website (`dataxera.github.io`)

Official website for **Dataxera** and the **Dataxera Product Suite** (operated under **KOSLAB PLT**), hosted on GitHub Pages.

## Site Structure

- **`index.html`** — Corporate Home & Product Suite Hub for **Dataxera**, featuring the product suite directory, corporate value pillars, strategic roadmap, and **Community Edition / Enterprise Edition** (`8x5` & `16x5` SLA).
- **`solutions/index.html`** — Dedicated **Enterprise Entity 360 Solutions** page (**Monitoring & Alert 360**, **Customer 360**, **HR 360**, **Asset & Vendor 360**).
- **`products/citadel/index.html`** — Dedicated product page for **[Dataxera Citadel](https://github.com/dataxera/citadel)**, detailing the 8 integrated open-source engines, quick install command, deployment flexibility, and Enterprise Edition support.
- **`index.css`** & **`app.js`** — Shared design system (`#141c29` Slate-Navy & `#108d87` Teal) and interactive logic shared across the corporate hub and all product pages.
- **`assets/`** — Official Dataxera and Dataxera Citadel logo assets.

## Adding a New Product Page

1. Create a new directory under `products/<product-slug>/index.html` using `products/citadel/index.html` as a template (referencing `../../index.css`, `../../app.js`, and `../../assets/`).
2. Add a `.product-suite-card` entry in the `#products` `.suite-grid` section of `index.html` linking to `products/<product-slug>/index.html`.
