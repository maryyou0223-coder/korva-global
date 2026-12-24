# KORVA — Global Trade & Sourcing Website

Static website for **KORVA**, a South Korea-based export sourcing desk. English and Korean are now two separate files (no client-side language toggle), so search engines, link previews, and AI crawlers read one language per URL.

- **English (default):** https://maryyou0223-coder.github.io/korva-global/ → `index.html`
- **Korean:** https://maryyou0223-coder.github.io/korva-global/ko/ → `ko/index.html`
- **Old Korean links (`?lang=ko`):** https://maryyou0223-coder.github.io/korva-global/?lang=ko redirects straight to `/ko/` (hash kept), so links already sent in Korean emails keep working.
- **Repository:** https://github.com/maryyou0223-coder/korva-global (public, GitHub Pages from `main` / root)
- **Deployed files:** `index.html` (EN), `ko/index.html` (KO), `favicon.svg`

Both pages carry `<link rel="canonical">` and the three `hreflang` alternates (`en`, `ko`, `x-default`), plus language-specific `<title>`, description, Open Graph and Twitter tags and JSON-LD. The language switch in the header is a plain link: `한국어` → `./ko/` on the English page, `EN` → `../` on the Korean page.

## Inquiry form (FormSubmit — free, no account, no card)

Both forms post with JavaScript (`fetch`) to the FormSubmit AJAX endpoint and stay on the page:

- Endpoint: `https://formsubmit.co/ajax/suinyu.korva@gmail.com`
- Fields sent: name, company, email, country, role, product interest, message; `_replyto` = the visitor's email so a reply goes straight to them; `_subject`, `_template: table`, `_captcha: false`, `_honey` (hidden honeypot field, bots that fill it are silently ignored).
- Success: inline message (`Inquiry received…` / `문의가 접수되었습니다…`), form resets.
- Failure / blocked network: inline error + panel with copy buttons for `korva.trade@outlook.com` and `suinyu.korva@gmail.com` and a `mailto:` fallback link pre-filled with the message.
- Without JavaScript the form still posts natively to `https://formsubmit.co/suinyu.korva@gmail.com` (FormSubmit page).
- **Activation:** the first submission to a new address makes FormSubmit send an "Activate Form" email to `suinyu.korva@gmail.com`. Submissions are only delivered after that link is clicked; until then the AJAX call answers `success: "false"` and the page shows the direct-email fallback. Check the inbox/spam for "Activate Form" if the form stops delivering.
- FormSubmit keeps submissions on its side for 30 days (per its documentation) and forwards them by email. The page note says the inquiry is delivered by email through FormSubmit and used only to reply.

## Changing the email / phone number

Edit the `KORVA_CONFIG` block near the top of the `<script>` at the bottom of **both** `index.html` and `ko/index.html`:

```js
var KORVA_CONFIG = {
  email: "korva.trade@outlook.com",        // representative · general inquiries
  emailDirect: "suinyu.korva@gmail.com",   // direct line for Suin Yu, Global Sourcing Lead (form destination)
  phoneDisplay: "+82-10-5234-5513",
  phoneTel: "+821052345513",
  formEndpoint: "https://formsubmit.co/ajax/suinyu.korva@gmail.com"
};
```

All `[data-korva-email]`, `[data-korva-email-direct]` and `[data-korva-phone]` displays/links follow these values. When an address changes, also update in each file:

- `<script type="application/ld+json">` in `<head>`
- the `<form … action="https://formsubmit.co/…">` attribute, the hidden `_subject` value, the copy buttons (`data-copy`) and the `_honey`/form-note text
- the `mailto:` fallback link

Searching for `korva.trade`, `suinyu.korva` or `+82` finds every spot in both files.

## Notes

- No analytics, no cookies, no external scripts other than Google Fonts, the Pretendard CDN and the FormSubmit request made only when the visitor submits the form.
- No fabricated company registration number, legal entity suffix, office address, staff count, revenue or partner numbers are used. Stated facts: KORVA export sourcing desk, South Korea; two contact emails — representative/general inquiries `korva.trade@outlook.com` and direct contact Suin Yu · Global Sourcing Lead `suinyu.korva@gmail.com`; phone +82-10-5234-5513; zero sourcing fee for buyers (manufacturer referral commission); direct contracts/payment between buyer and manufacturer.

## Verification screenshots

Not deployed (`.gitignore`d); kept locally in `screenshots/`:

| File | What it shows |
|---|---|
| `desktop-en-hero-1920.png`, `desktop-en-contact-1920.png`, `desktop-en-form-success.png` | English page in a live browser session (1920 wide): hero, contact section, and the inline success message after a real test submission |
| `desktop-ko-hero-1920.png`, `desktop-ko-contact-1920.png` | Korean page (`/ko/`) in a live browser session (1920 wide) |
| `desktop-en-hero-1440.png`, `desktop-en-contact-1440.png` | English page at 1440×900 |
| `desktop-ko-hero-1440.png`, `desktop-ko-contact-1440.png` | Korean page at 1440×900 |
| `desktop-en-form-fallback.png`, `desktop-ko-form-fallback.png` | Real error state (FormSubmit request blocked): inline error + copy buttons + mailto fallback link |
| `mobile-en-hero.png` … `mobile-en-contact-bottom.png` | English page at 390×844 (hero, pillars, verticals, process, why, contact top/form/bottom, menu open) |
| `mobile-ko-hero.png` … `mobile-ko-contact-bottom.png` | Korean page at 390×844 (same sections) |
