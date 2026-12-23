# KORVA — Global Sourcing Website

Single-page bilingual (EN / KO) website for **KORVA**, an independent Korean export sourcing desk based in Daegu, South Korea.

- **Live (EN default):** https://maryyou0223-coder.github.io/korva-global/
- **Korean link:** https://maryyou0223-coder.github.io/korva-global/?lang=ko
- **Repository:** https://github.com/maryyou0223-coder/korva-global (public, GitHub Pages from `main` / root)
- **Files deployed:** `index.html` (all markup, styles and script in one file), `favicon.svg`

## Changing the email / phone number

Open `index.html` and edit the `KORVA_CONFIG` block near the top of the `<script>` at the bottom of the file:

```js
var KORVA_CONFIG = {
  email: "suinyu.korva@gmail.com",
  phoneDisplay: "+82-10-5234-5513",
  phoneTel: "+821052345513"
};
```

All email/phone displays and links on the page (contact card, form note, submit handler) follow these three values automatically.

Also replace the same values in:
- the `<script type="application/ld+json">` block in `<head>` (`email`, `telephone`)
- the `<form id="inquiry-form" action="mailto:...">` attribute
- the default text/`href` of the contact links and form note (fallback if JavaScript is off)

Searching for `suinyu.korva` or `+82` in `index.html` finds every spot.

## Notes

- Default language is **English**; the EN / KO switch is in the top-right corner. The choice is remembered in the browser, and `?lang=ko` / `?lang=en` in the URL forces a language. The page title, form placeholders and option labels also switch.
- The inquiry form does not send or store data anywhere: it opens the visitor's email app with the message pre-filled (`mailto:suinyu.korva@gmail.com`), and says so on the page.
- No analytics, no cookies, no external scripts other than Google Fonts and the Pretendard CDN.
- No fabricated company registration number, legal entity suffix, staff count, revenue or partner numbers are used. Stated facts: independent export sourcing desk, Daegu, South Korea; founder Suin Yu · Global Sourcing Lead; zero sourcing fee for buyers (manufacturer referral commission); direct contracts/payment between buyer and manufacturer.

## Verification screenshots

Not deployed (`.gitignore`d); kept locally in `screenshots/`:

| File | What it shows |
|---|---|
| `desktop-en-hero.png` | EN hero, header, desk profile card (1920×945 viewport) |
| `desktop-en-pillars.png` | EN 01 Core Pillars |
| `desktop-en-verticals.png` | EN 02 Product Verticals |
| `desktop-en-process.png` | EN 03 How It Works |
| `desktop-en-why.png` | EN 04 Why KORVA |
| `desktop-en-contact-top.png` | EN 05 Contact Desk heading + form top |
| `desktop-en-contact-email.png` | EN contact card with `suinyu.korva@gmail.com` |
| `desktop-en-footer.png` | EN form note, footer, disclaimer |
| `desktop-ko-hero.png` | KO hero (toggle active) |
| `desktop-ko-contact-email.png` | KO contact card with `suinyu.korva@gmail.com` |
| `mobile-*.png` | 390×844 mobile frames (EN/KO hero, contact, process, why, menu open) |
| `mobile-row1-hero-contact.png`, `mobile-row2-process-why-menu.png` | 390px preview sheets (4 frames each) |
