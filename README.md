# Offer Card Maker

A tiny, no-install tool for making clean **A5 landscape price / offer cards** for a shop shelf, counter, or window — then printing them, one product per sheet. It runs entirely in your browser from a single HTML file. No server, no build step, no sign-up, no tracking.

![Sample printed offer card](docs/sample-card.png)

> The image above is an example of the printed output (product name, item code, big price, VAT note).

---

## Why this exists

Retail and wholesale shops constantly need printed price cards: a new arrival, a promotion, a shelf re-label. Doing that in a design tool is slow and fiddly, especially for dozens of items at once. **Offer Card Maker** turns a simple list of items into print-ready cards in seconds, with consistent, readable typography and prices that auto-size so they never clip.

It was built for a sanitary/electrical/lighting shop, but nothing in it is specific to that trade — set your own currency, footer note, badge wording, and shop name and it fits any retail business.

## Features

- **One product per A5 sheet**, landscape, in true print units (210 × 148 mm).
- **Auto-fitting type** — long product names and long prices scale to fit the card automatically.
- **Item codes / SKUs** — optional per item, shown as a neat tag on the card.
- **Configurable badge** — the red flag wording is your choice: *Offer, Hot Sale, Best Deal, Sale, Special Price, New Price, Clearance, Limited Stock, Custom…* or **None**. A global **Default badge** applies to bulk and "Auto" cards, so wording stays consistent (useful for advertising-compliance rules).
- **"Was" price** — show a struck-out old price for genuine discounts.
- **Bulk add** — paste a whole list, one item per line: `Name, Code, Price, Was` (code and was optional; numeric codes are handled correctly).
- **Currency & decimals** — OMR (3-decimal baisa), AED/USD (2), or whole numbers.
- **Footer note** — e.g. `Price + VAT 5%` (fully editable).
- **Autosave** in your browser, plus **Export / Import** to a JSON file for backup or moving between devices.
- **Works offline.** Nothing leaves your computer.

## Use cases

- Shelf-edge and counter price cards.
- Promotion / clearance signage with a compliant badge.
- Window price displays for featured products.
- Quick reprints when prices change — edit and print again.

## Quick start

**Option A — just open it**
1. Download `index.html`.
2. Double-click to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Add items on the left, then click **Print cards**. In the print dialog choose **A5**, **Landscape**, margins **None**, and enable **Background graphics** so the colors print.

**Option B — publish it for your team (GitHub Pages)**
1. Create a new GitHub repository and upload these files.
2. Go to **Settings → Pages**, set the source to your default branch (root).
3. Your tool is live at `https://<your-username>.github.io/<repo>/` — because the file is named `index.html`, it serves automatically.

## Printing tips

- Set paper to **A5** and orientation to **Landscape**.
- Set margins to **None** (or "Minimum").
- Turn on **Background graphics** / "Print backgrounds" so the red price and navy elements appear.
- To save as PDF, choose **Save as PDF** as the printer.

## Bulk format

One item per line, columns in this order:

```
Name, Code, Price, Was
```

- `Code` and `Was` are optional.
- Numeric codes are fine — columns are read in order, so `Toilet, 3766, 20.900` maps code `3766` and price `20.900` correctly.
- No code? Leave it blank: `Toilet, , 20.900`.
- Shorthand `Name, Price` also works.

Example:

```
BX Ceramic One Piece Toilet, 3766, 20.900
Max LED Spot Light 7W White, A160, 0.290
Shattaf Head, 0082, 0.190
Basin Mixer HD R&B Chrome, 7225, 2.800, 3.200
```

## Data & privacy

- 100% client-side. Your data is stored only in your own browser (localStorage) and in any JSON file you export.
- No analytics, no external requests, no accounts.

## Tech

- A single self-contained `index.html` — HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies, no build.
- Print layout uses real millimetre units and CSS `@page { size: A5 landscape }`.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide, and use the issue/PR templates in `.github/`.

1. Fork the repo and create a branch: `git checkout -b my-improvement`.
2. Make your change in `index.html` (keep it dependency-free and single-file).
3. Test by opening the file and printing to PDF; check a few short and long names/prices.
4. Open a pull request describing the change and, where useful, a before/after screenshot.

Good first issues / ideas:
- A logo upload slot for the card.
- More paper sizes (A4, A6) and portrait option.
- QR/barcode from the item code.
- Multi-language / RTL labels.
- Per-card "apply this badge to all" action.

Please keep the project **single-file and build-free** — that simplicity is the point.

## Roadmap ideas

- Optional product image per card.
- Theme presets (color schemes) selectable from the toolbar.
- CSV import/export in addition to JSON.

## License

Released under the [MIT License](LICENSE.md). You're free to use it commercially, modify it, and redistribute it. Please keep the copyright notice.

Update the copyright holder line in `LICENSE.md` to your own name/company before publishing if you wish.
