# Muhammed Gazali Yeşilmen — personal website

A bilingual, buildless website for GitHub Pages. The production documents are
`index.html` (English, `/`) and `tr/index.html` (Turkish, `/tr/`). Shared presentation
and optional navigation enhancement live in `assets/css/styles.css` and
`assets/js/site.js`.

There are no runtime packages, APIs, forms, accounts, databases, tracking scripts,
external fonts, or build commands. Publish the static repository files using the
existing GitHub Pages setup; preserve `CNAME` and `.nojekyll`.

## Local review

Any static file server works. For example, if Python is already installed:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/` and `/tr/`. Python is an optional local-review tool,
not a website or deployment dependency. Root-relative locale links keep the same
origin locally and resolve to the canonical directory URLs in production.

## Navigation

The inline section and language navigation is the baseline. JavaScript enhances
small screens only when native `dialog.showModal()` is supported. The dialog is a
direct body child, uses the browser's top layer and background inertness, and has
its own scrollable panel. No locale preference is persisted. Known section
fragments are preserved when changing language.

Keep section IDs identical between locales: `top`, `work`, `ayotravel`,
`about`, `experience`, and `contact`. `main` is the skip-link target. Section
selection moves focus to the destination; Escape and Close return it to Menu.

## Content integrity

- DevMarathon is the flagship and the sole active venture featured here. Its B2B
  evaluation and individual Solo Marathon paths are distinct. Do not reintroduce
  a universal 72-hour limitation.
- AyoTravel is a historical project on indefinite hold. Google Play and AppGallery
  links refer to its store listings. Keep download, registration, code volume and
  store counts out of the portfolio unless dated, attributable evidence is available.
- Existing role, company, date and education information is carried forward from
  the original site. Confirm it with the owner before changing factual claims.
- No approved public email was found. LinkedIn is the primary contact path,
  followed by the owner-approved X account (`https://x.com/mgy_programmer`) and
  GitHub. Never invent a contact address or service endpoint.

The public product description was checked against
[DevMarathon](https://www.devmarathon.com/) on 25 October 2026. Refer to the product
site for public positioning and use independent evidence for outcomes or adoption.

## Images and metadata

Original portrait and product assets remain in `assets/images/`. The flagship
uses the owner-provided `alex-evaluation-hero.webp`, approved for use here and in
the DevMarathon banner. It is displayed complete, without cropping or UI edits.
The 1920px WebP is a byte-identical copy of that file; 640px and 1280px WebPs and
a 1280px JPEG fallback are resized from it. The linked original opens in a new
tab for inspection at full size. Its example score is part of the supplied
product visual, not a claim of product accuracy, adoption or commercial results.

The former `devmarathon-review-*` illustrations and AyoTravel images are retained
as historical assets. The owner confirmed the old AyoTravel screenshots use dummy
data. The hero uses the real portrait with eager loading and high fetch priority.
The evaluation image is lazy loaded. Social previews are separate standalone
EN/TR PNGs with corresponding editable SVGs.

When editing either locale, review title/description, canonical/hreflang, Open
Graph/Twitter metadata and ProfilePage JSON-LD as well as visible copy. The shared
Person/WebSite IDs and WebSite URL must remain consistent. `sitemap.xml` and
`robots.txt` already point to the canonical domain. Do not add unsupported static
redirect rules. Bump the shared CSS/JS query version in both documents when an
incompatible asset change requires cache invalidation.

## Review checklist

Check both languages at 320×256 (short-height menu), 360×800, 390×844, 768×1024,
1440×900 and 1920×1080. Include full-page overflow, portrait/product image loading,
keyboard navigation, modal backdrop/inertness/scrolling, Escape/focus restoration,
section/language links, and the no-JavaScript inline navigation. Parse both
JSON-LD blocks and the sitemap, check local file/fragment references, and calculate
contrast after changing palette tokens. A working browser check is not a claim of
full WCAG conformance or measured Core Web Vitals.

## Owner verification before publication

The DevMarathon experience entry uses **Current / Güncel**. Confirm the date and
whether it marks founding, development or public launch before displaying it.

- [ ] **DevMarathon:** confirm its own start date and the intended date milestone.
- [ ] **SendPal:** confirm the September 2025 start, ongoing advisory status,
  part-time arrangement, title and exact organization name.
- [ ] **AyoTech:** confirm September 2022–2025, founder/lead-mobile-engineer role,
  and the English/Turkish legal-name wording (Inc. / A.Ş.).
- [ ] **SNT:** confirm November 2021–2023, Flutter Developer role, organization
  names and the stated relationship to Infox.
- [ ] **Eywin:** confirm July 2020–2021, Flutter Developer role, organization
  names and responsibility summary.
- [ ] **Education:** confirm Kastamonu University, Computer Engineering and the
  `alumniOf` statement. No completion status or graduation year was added.
- [ ] **DevMarathon image (for stronger future claims):** the owner has approved
  the supplied banner image for this site. Confirm capture context and release
  details before adding claims about a production release or a real candidate's
  results. The current caption calls it an evaluation example.
- [ ] **Contact (optional):** approve a public business email if desired. Until
  then the existing LinkedIn CTA remains the contact destination.

Other career dates, titles, names, responsibilities and education wording remain
unchanged. Their presence in the repository establishes previous wording, not
independent verification of the professional facts. No revenue, adoption,
or evaluation-performance claim was introduced.
