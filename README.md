# Tejal Patwari, PhD: portfolio

A static portfolio for science communication and marketing, published with GitHub Pages at https://tpatwari.github.io.

## Pages
- `index.html`: Home. Navy hero, "What I do" row of three picture cards, About me teaser.
- `about.html`: About me (full text, headshot, links).
- `writing-samples.html`: Newsletters and social media. A gallery of picture cards at the top, the full write-ups below (HSSPA newsletter and LinkedIn page, WEST newsletter, LinkedIn posts and conference slides).
- `publications.html`: Research articles, as cards.
- `hsspa-newsletter.html`, `west-communications.html`, `scientific-writing.html`: old addresses that forward to the pages above. They rely on the ids `hsspa` and `west` in `writing-samples.html`, so keep those ids.
- `site.css`: all styling. No web fonts, no scripts and no tracking. The narrow-screen menu is a plain `<details>` element.
- `images/`: pictures of real work used on cards (for now the HSSPA LinkedIn followers chart).

Every page has the same top bar (site name, Home, About, Portfolio dropdown, Contact, email/LinkedIn/CV icons) and the same footer with `id="contact"`. The top bar exists twice in each page: `.nav-wide` for wide screens and `.nav-narrow` (the Menu button) for phones. Change both.

When `site.css` changes, bump the `?v=` value on every page so browsers load the new file.

## Adding a gallery page
For a future page such as "Science for everyone", "Scientific figures" or "Case study: dataset dashboard":

1. Copy `writing-samples.html` to a new file (for example `science-for-everyone.html`). Change the `<title>`, meta description, canonical URL, og tags, the `<h1>` and the intro line.
2. Keep the `.page-top` band. Inside `<ul class="cards">`, add one `<li class="card">` per piece:
   - `.card-media` holds a real image of the work (`<img>` with a meaningful `alt`), or, when there is no image, a typographic tile: `<div class="tile" aria-hidden="true"><p class="tile-word">WORD</p></div>` (add `tile-media` to the `.card-media` class so it stays short on phones; tones: `tile`, `tile tile--navy`, `tile tile--olive`).
   - `.card-body` holds an optional `<p class="format">` label and `<p class="card-title"><a class="card-link" href="#piece-id">Title</a></p>`. The link covers the whole card.
3. Below the band, put the full write-up of each piece in a `.section` with the matching `id`.
4. Add the page to the Portfolio dropdown in BOTH menus on EVERY page (`.nav-wide .sub` and `.nav-panel .sub-m`). On the new page, put `aria-current="page"` on its own link and add `is-current` to the Portfolio `<li class="has-sub">`.
5. To show it on the home page, add a card to the "What I do" list in `index.html` (`<ul class="cards cards--three">`); a fourth card wraps to a new row, or change the grid to four columns in `site.css`.

Only real work and the headshot go on cards: no stock photos, drawings or icons as pictures.

No build step is needed. The empty `.nojekyll` file tells GitHub Pages to serve the files exactly as they are.
