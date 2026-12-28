# KORVA — Global Trade & Sourcing Website

Static website for **KORVA**, a South Korea-based export sourcing desk. English and Korean are now two separate files (no client-side language toggle), so search engines, link previews, and AI crawlers read one language per URL.

- **English (default):** https://korvaglobal.com/ → `index.html`
- **Korean:** https://korvaglobal.com/ko/ → `ko/index.html`
- **Old Korean links (`?lang=ko`):** https://korvaglobal.com/?lang=ko redirects straight to `/ko/` (hash kept), so links already sent in Korean emails keep working.
- **Custom domain:** https://korvaglobal.com (GitHub Pages custom domain via the repo-root `CNAME` file; the previous `github.io` address redirects to this domain)
- **Repository:** https://github.com/maryyou0223-coder/korva-global (public, GitHub Pages from `main` / root)
- **Deployed files:** `index.html` (EN), `ko/index.html` (KO), `favicon.svg`, `assets/og-korva-en.png`, `assets/og-korva-ko.png` (1200×630 share cards), `robots.txt`, `sitemap.xml`, `googlef6361864f726b448.html` (Google Search Console HTML verification), `ac778d7598c7e9ac921aa50b75d554af.txt` (IndexNow key file)

Both pages carry `<link rel="canonical">` and the three `hreflang` alternates (`en`, `ko`, `x-default`), plus language-specific `<title>`, description, keywords, Open Graph and Twitter (`summary_large_image`) tags with a 1200×630 share image, a `google-site-verification` meta tag, and JSON-LD (`@graph`: `Organization` + `WebSite` + `WebPage` + `BreadcrumbList` + `Service` + `FAQPage`). The language switch in the header is a plain link: `한국어` → `./ko/` on the English page, `EN` → `../` on the Korean page; when the page is opened with a query string (e.g. `?utm_source=linkedin`), the switch keeps it.

## Page structure (both languages)

01 Pillars → 02 High-Margin Non-Food Categories (beauty & aesthetic devices (non-medical), cosmetic packaging & containers, water/shower/outdoor filters, auto aftermarket parts & industrial films (PPF/window/protective), industrial machinery/automation/precision tooling & dental supplies, processed copper (tubes, wires, busbars — no raw cathodes or scrap)) → 03 Product Verticals (K-Beauty & Derma, K-Food & Snacks, K-Outdoor & Lifestyle) → 04 How It Works → 05 Why KORVA → 06 FAQ (7 buyer questions + 4 manufacturer questions, matching the `FAQPage` JSON-LD) → 07 Contact Desk.

The page states that KORVA is open to **all legal B2B categories — two-way export & import sourcing** (including overseas suppliers entering Korea); the six non-food cards are **featured examples**. The inquiry form's **Product interest** dropdown lists the six non-food categories first, then the three original verticals and "Other / Any Legal B2B Category" (KO: "기타 · 전 품목 · 복수 품목").

## Fixed terms shown on the site

- Global buyers: **$0 sourcing fee · Direct factory contracts**.
- Korean manufacturers: **초기 비용 0원 · 성사 시 FOB 3% (재주문 포함, 거래 종료 시까지)** — English: no upfront cost, 3% of FOB on successful orders, repeat orders included, until the trade relationship ends. No other rates or "negotiable" wording appear on either page.

## Crawl files

- `robots.txt`: `Allow: /` + `Sitemap: https://korvaglobal.com/sitemap.xml`
- `ac778d7598c7e9ac921aa50b75d554af.txt`: IndexNow key file (root); key `ac778d7598c7e9ac921aa50b75d554af`
- `googlef6361864f726b448.html`: Google Search Console HTML verification file (root); keep it in place
- `sitemap.xml`: `/` and `/ko/` with `lastmod`, `changefreq`, and `xhtml:link` hreflang alternates (`en`, `ko`, `x-default`).

## Inbound attribution (UTM / referrer) on the inquiry form

Hidden fields `utm_source`, `utm_medium`, `utm_campaign`, `referrer`, `landing_page` sit next to `_honey` inside `#inquiry-form`. On page load the inline script reads `utm_*` from the URL query (first-touch values are kept in `sessionStorage` under `korva_track` so moving from `/` to `/ko/` keeps them), falls back to `document.referrer` (host name + `referral`), records `direct` / `none` when there is neither, and fills the hidden inputs. The AJAX payload and the `mailto:` fallback include them as `UTM source`, `UTM medium`, `UTM campaign`, `Referrer`, `Landing page` (Korean labels on `/ko/`). Without JavaScript the native FormSubmit post still works; those hidden fields are simply empty.

## Public email on the site

Every email address shown on either page — contact card, copy button, form note, footer, `mailto:` links and JSON-LD (Organization + ContactPoint) — is the single public address **`korva.trade@outlook.com`**. No other address appears in visible text or schema.

## Inquiry form (FormSubmit — free, no account, no card)

Both forms post with JavaScript (`fetch`) to the FormSubmit AJAX endpoint and stay on the page. The delivery mailbox behind FormSubmit is the internal KORVA inbox and is intentionally kept separate from the public address above:

- Endpoint: `https://formsubmit.co/ajax/edf76fd9930272260be7ec1d860d8d78`
- Fields sent: name, company, email, country, role, product interest, message; `_replyto` = the visitor's email so a reply goes straight to them; `_subject`, `_template: table`, `_captcha: false`, `_honey` (hidden honeypot field, bots that fill it are silently ignored).
- Success: inline message (`Inquiry received…` / `문의가 접수되었습니다…`), form resets.
- Failure / blocked network: inline error + panel with a copy button for `korva.trade@outlook.com` and a `mailto:` fallback link pre-filled with the message.
- Without JavaScript the form still posts natively to `https://formsubmit.co/edf76fd9930272260be7ec1d860d8d78` (FormSubmit page).
- **Activation:** the first submission to a new address makes FormSubmit send an "Activate Form" email to `suinyu.korva@gmail.com`. Submissions are only delivered after that link is clicked; until then the AJAX call answers `success: "false"` and the page shows the direct-email fallback. Check the inbox/spam for "Activate Form" if the form stops delivering.
- FormSubmit keeps submissions on its side for 30 days (per its documentation) and forwards them by email. The page note says the inquiry is delivered by email to the KORVA trade desk and used only to reply.

## Changing the email / phone number

Edit the `KORVA_CONFIG` block near the top of the `<script>` at the bottom of **both** `index.html` and `ko/index.html`:

```js
var KORVA_CONFIG = {
  email: "korva.trade@outlook.com",        // single public email · all inquiries (form destination unchanged)
  phoneDisplay: "+82-10-5234-5513",
  phoneTel: "+821052345513",
  formEndpoint: "https://formsubmit.co/ajax/edf76fd9930272260be7ec1d860d8d78"   // delivery mailbox — keep as is
};
```

All `[data-korva-email]` and `[data-korva-phone]` displays/links follow these values. When an address changes, also update in each file:

- `<script type="application/ld+json">` in `<head>`
- the `<form … action="https://formsubmit.co/…">` attribute, the hidden `_subject` value, the copy buttons (`data-copy`) and the `_honey`/form-note text
- the `mailto:` fallback link

Searching for `korva.trade`, `suinyu.korva` or `+82` finds every spot in both files.

## Notes

- No analytics, no cookies, no external scripts other than Google Fonts, the Pretendard CDN and the FormSubmit request made only when the visitor submits the form.
- No fabricated company registration number, legal entity suffix, office address, staff count, revenue or partner numbers are used. Stated facts: KORVA export sourcing desk, South Korea; one public contact email `korva.trade@outlook.com` (the FormSubmit delivery mailbox is internal and not shown on the page); phone +82-10-5234-5513; $0 sourcing fee and direct factory contracts for buyers; manufacturer terms — no upfront cost, 3% of FOB on successful orders (repeat orders included, until the trade relationship ends); direct contracts/payment between buyer and manufacturer.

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
