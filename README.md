# KORVA — Global Trade & Sourcing Website

Static website for **KORVA**, a South Korea-based export sourcing desk. English and Korean are two separate files (no client-side language toggle), so search engines, link previews, and AI crawlers read one language per URL.

- **English (default):** https://korvaglobal.com/ → `index.html`
- **Korean:** https://korvaglobal.com/ko/ → `ko/index.html`
- **Old Korean links (`?lang=ko`):** https://korvaglobal.com/?lang=ko redirects straight to `/ko/` (hash kept), so links already sent in Korean emails keep working.
- **Custom domain:** https://korvaglobal.com (GitHub Pages custom domain via the repo-root `CNAME` file)
- **Repository:** `korva-global` on GitHub (public; GitHub Pages from `main` / root)
- **Deployed files:** `index.html` (EN), `ko/index.html` (KO), `favicon.svg`, `assets/og-korva-en.png`, `assets/og-korva-ko.png` (1200×630 share cards), `robots.txt`, `sitemap.xml`, `googlef6361864f726b448.html` (Google Search Console HTML verification), `ac778d7598c7e9ac921aa50b75d554af.txt` (IndexNow key file)

## SEO landing pages (added 2026-12-31)

Four keyword landing pages share the site's design system through `assets/korva-landing.css` (base CSS copied from the home page + landing components) and link back to the home contact form:

- `/k-beauty-sourcing/` — `k-beauty-sourcing/index.html` — K-Beauty OEM, ODM & wholesale sourcing (EN)
- `/k-food-export/` — `k-food-export/index.html` — K-Food wholesale & export sourcing (EN)
- `/packaging-devices-sourcing/` — `packaging-devices-sourcing/index.html` — cosmetic packaging, beauty devices & industrial sourcing (EN; anchors `#packaging`, `#devices`, `#industrial` are linked from the home category cards)
- `/ko/export-matching/` — `ko/export-matching/index.html` — 국내 제조사 해외 바이어 연결·수출 판로 지원 (KO)

Each landing page has its own `<title>`, meta description, `<h1>`, canonical, Open Graph/Twitter tags and JSON-LD (`Organization` + `WebPage` + `BreadcrumbList` + `Service` + `FAQPage`). `llms.txt` at the root summarises KORVA and links all six pages for AI search engines. `/` and `/ko/` category cards and footer menus link to the landing pages.

Both pages carry `<link rel="canonical">` and the three `hreflang` alternates (`en`, `ko`, `x-default`), plus language-specific `<title>`, description, keywords, Open Graph and Twitter (`summary_large_image`) tags with a 1200×630 share image, a `google-site-verification` meta tag, a `msvalidate.01` (Bing) meta tag, a `naver-site-verification` meta tag, and JSON-LD (`@graph`: `Organization` + `WebSite` + `WebPage` + `BreadcrumbList` + `Service` + `FAQPage`). The language switch in the header is a plain link: `한국어` → `./ko/` on the English page, `EN` → `../` on the Korean page; when the page is opened with a query string (e.g. `?utm_source=linkedin`), the switch keeps it.

## Page structure (both languages)

01 Operating Principles (zero upfront cost · non-exclusive · blind until approval) → 02 Categories (K-Beauty & Skincare, K-Food & Beverage, Packaging & Materials, Beauty & Medical Devices, Lifestyle & Industrial) → 03 How It Works (Inquiry & Brief → Direct Matching (Blind) → Sample & Quote (EXW/FOB) → Shipment & Settlement) → 04 Trade Terms (buyer vs. manufacturer comparison) → 05 Why KORVA → 06 FAQ (7 practical questions, matching the `FAQPage` JSON-LD) → 07 Contact Desk (smart Buyer/Supplier inquiry form).

The page states that KORVA is open to **all legal B2B categories — two-way export & import sourcing** (including overseas suppliers entering Korea); the five category cards are **featured axes**.

## Fixed terms shown on the site

- Global buyers: **$0 sourcing fee · Direct manufacturer contracts**.
- Korean manufacturers: **초기 비용 0원 · 성사 시 FOB 3% (재주문 포함, 거래 종료 시까지)** — English: no upfront cost, 3% of FOB on successful orders, repeat orders included, until the trade relationship ends. No other rates or "negotiable" wording appear on either page.
- Non-exclusive by default; supplier/buyer names are kept blind until the match is approved; contracts, payments and shipping always stay between the buyer and the manufacturer.

## Crawl files

- `robots.txt`: `Allow: /` + `Sitemap: https://korvaglobal.com/sitemap.xml`
- `ac778d7598c7e9ac921aa50b75d554af.txt`: IndexNow key file (root); key `ac778d7598c7e9ac921aa50b75d554af`
- `googlef6361864f726b448.html`: Google Search Console HTML verification file (root); keep it in place
- `sitemap.xml`: six URLs (`/`, `/ko/`, `/k-beauty-sourcing/`, `/k-food-export/`, `/packaging-devices-sourcing/`, `/ko/export-matching/`) with `lastmod`, `changefreq`, and `xhtml:link` hreflang alternates.
- `llms.txt`: plain-Markdown summary for AI search engines (ChatGPT, Perplexity, Claude) with the six page URLs, categories, terms and the public email.

## Inbound attribution (UTM / referrer) on the inquiry form

Hidden fields `utm_source`, `utm_medium`, `utm_campaign`, `referrer`, `landing_page` sit next to `_honey` inside `#inquiry-form`. On page load the inline script reads `utm_*` from the URL query (first-touch values are kept in `sessionStorage` under `korva_track` so moving from `/` to `/ko/` keeps them), falls back to `document.referrer` (host name + `referral`), records `direct` / `none` when there is neither, and fills the hidden inputs. The AJAX payload and the `mailto:` fallback include them as `UTM source`, `UTM medium`, `UTM campaign`, `Referrer`, `Landing page` (Korean labels on `/ko/`). Without JavaScript the native FormSubmit post still works; those hidden fields are simply empty.

## Public email on the site

Every email address shown on either page — contact card, copy button, form note, footer, `mailto:` links and JSON-LD (Organization + ContactPoint) — is the single public address **`trade@korvaglobal.com`**. No other address appears in visible text or schema. The contact card has a one-click copy button (with a toast confirmation). No phone number is published on the site.

## Inquiry form (FormSubmit — free, no account, no card)

The form has two modes switched by the tab buttons at the top of the form (or by the hero CTAs):

- **I'm a Buyer (Sourcing)** / **해외 바이어 (소싱 문의)** — fields: name, company (optional), email, destination country, product category, target quantity / MOQ, preferred Incoterms (`EXW / FOB / CIF / DDP / Not sure`), certification requirements, target price (optional), message.
- **I'm a Supplier (Export / Overseas Buyers)** / **국내 제조사 (수출 판로)** — fields: name, company (required), email, country, main products, export-ready regions, certifications held, direct-manufacturer confirmation checkbox (required), message.

Switching the tab updates the intro note, field labels/placeholders, required fields, the submit button label, and the hidden `_subject`/`role` values. Fields in the inactive panel are disabled so they are not submitted. Without JavaScript the Buyer panel is shown by default and the native form post still works.

Both forms post with JavaScript (`fetch`) to the FormSubmit AJAX endpoint and stay on the page:

- Endpoint: `https://formsubmit.co/ajax/edf76fd9930272260be7ec1d860d8d78`
- `_replyto` = the visitor's email so a reply goes straight to them; `_subject` = "KORVA Buyer Sourcing Inquiry — …" or "KORVA Supplier Export Inquiry — …" (Korean equivalents on `/ko/`); `_template: table`, `_captcha: false`, `_honey` (hidden honeypot field, bots that fill it are silently ignored).
- Success: inline message (`Inquiry received…` / `문의가 접수되었습니다…`), form resets.
- Failure / blocked network: inline error + panel with a copy button for `trade@korvaglobal.com` and a `mailto:` fallback link pre-filled with the message.
- Without JavaScript the form still posts natively to `https://formsubmit.co/edf76fd9930272260be7ec1d860d8d78` (FormSubmit page).
- **Activation:** the first submission to a new address makes FormSubmit send an "Activate Form" email to the internal KORVA delivery mailbox. Submissions are only delivered after that link is clicked; until then the AJAX call answers `success: "false"` and the page shows the direct-email fallback. Check the inbox/spam for "Activate Form" if the form stops delivering.
- FormSubmit keeps submissions on its side for 30 days (per its documentation) and forwards them by email. The page note says the inquiry is delivered by email to the KORVA trade desk and used only to reply.

## Changing the email

Edit the `KORVA_CONFIG` block near the top of the `<script>` at the bottom of **both** `index.html` and `ko/index.html`:

```js
var KORVA_CONFIG = {
  email: "trade@korvaglobal.com",        // single public email · all inquiries (form destination unchanged)
  formEndpoint: "https://formsubmit.co/ajax/edf76fd9930272260be7ec1d860d8d78"   // delivery mailbox — keep as is
};
```

All `[data-korva-email]` displays/links follow this value. When an address changes, also update in each file:

- `<script type="application/ld+json">` in `<head>`
- the `<form … action="https://formsubmit.co/…">` attribute, the hidden `_subject` value, the copy buttons (`data-copy`) and the `_honey`/form-note text
- the `mailto:` fallback link

Searching for `trade@korvaglobal.com` finds every spot across the pages and `llms.txt`.

## Notes

- No analytics, no cookies, no external scripts other than Google Fonts, the Pretendard CDN and the FormSubmit request made only when the visitor submits the form.
- No fabricated company registration number, legal entity suffix, office address, staff count, revenue or partner numbers are used. Stated facts: KORVA export sourcing desk, South Korea; one public contact email `trade@korvaglobal.com` (the FormSubmit delivery mailbox is internal and not shown on the page); $0 sourcing fee and direct manufacturer contracts for buyers; manufacturer terms — no upfront cost, 3% of FOB on successful orders (repeat orders included, until the trade relationship ends); direct contracts/payment between buyer and manufacturer.
- 2026-12-30 upgrade: Buyer/Supplier smart inquiry form, three operating principles, five category axes, four-step process, buyer/manufacturer trade-terms comparison, seven-item practical FAQ (visible and JSON-LD in sync), email copy button with toast, personal phone number removed from both pages and JSON-LD.
