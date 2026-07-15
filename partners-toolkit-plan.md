# `/partners-toolkit` — Build Plan

A second, deeper toolkit page. The existing `/toolkit` page is the marketing/recruitment overview; this page is the **working toolkit** that signed-up partners actually use to grab assets, copy brand info, and download files.

**Scope of this build:** Header + Hero + Welcome + Brand Kit carousel + Footer. The other carousels (Social Posts, Printable Flyers, Canva Templates) and the "How to use this toolkit" intro block are wireframed and documented under "Future scope" below but will not be built in this pass — we'll return to them later.

---

## Page structure for this build

1. **Header** (component)
2. **Hero** — dark intro block, no photo. H1 + subtitle + Sign Up CTA.
3. **Welcome** — beige editorial. Greeting copy + "Download the entire toolkit here" inline red link.
4. **Toolkit** — single dark wrapper section. Hard cut from beige Welcome to black here. Contains:
   - 4a. **Wrapper heading** — large "Toolkit" H2 at top of the dark section, matching the wireframe's centered "TOOLKIT" treatment.
   - 4b. **Brand Kit** sub-section — H3 + intro + Swiper carousel of 5 cards.
5. **Footer** (component)

The Toolkit wrapper is designed to grow: future sub-sections (How-to-use, Social Posts, Printable Flyers, Canva Templates) will slot in below the Brand Kit sub-section, all sharing the same dark background. That way the page reads as one continuous toolkit experience.

---

## CMS vs hardcoded — refined

**Split it.**

- **Brand Kit → hardcoded** (this build). 5 polymorphic cards (4 colors that copy hex, 1 font that opens a Google Fonts link). Polymorphism is awkward in Webflow CMS.
- **Future carousels → CMS** (later builds). One Collection (`Toolkit Items`) with a Category field will drive separate Collection Lists per carousel. We won't create this Collection until we start that work.

---

## Section details

### Header (component instance)
Drop the existing `Header` component. Transparent over the dark hero, solidifies on scroll (built-in behavior).

### Hero — dark intro block (no photo)
Same pattern as `/team`.

- Background: `black`
- Eyebrow: "For Partners" (white, ~13px, 700, 3px tracking, uppercase)
- H1: **"Partners Toolkit"** (96px / 700 / line-height 1.02 desktop, scales down per breakpoint)
- Subtitle: *"Everything you need to nourish a movement."* (lead body, ~22px, white)
- Primary CTA: **"Sign Up"** — `.cta` class, linked to the same URL the existing `/toolkit` page's CTAs use (I'll grab during discovery; if it's `#`, that matches)
- 80×2px red accent rule beneath the CTA
- Min-height: ~70vh

### Welcome (beige)
Editorial block, max-width 1200px container.

- Eyebrow: "Welcome" (red splash — section has no photography)
- H2: **"Welcome partners!"**
- Body paragraphs:
  - *"Thanks for joining us on the 250th Independence Day in our goal to gather $5M to end childhood hunger."*
  - *"This toolkit should include everything you need to be on-brand with the Nourish the American Dream movement."*
- Inline link line: *"Already have a plan?* <a class="link-red">Download the entire toolkit here.</a>*"* — `href="#"` placeholder; will be wired to the R2-hosted bundle later
- Styling: `.link-red` is a small utility class — red text, underline, no font change — applied explicitly to this one link (and any future emphasis links). **No global anchor styling**, per your call.

### Toolkit (dark wrapper section)
- Background: `black` — hard cut from the beige Welcome section above
- Standard section vertical padding (160 desktop / 112 medium / 80 small)
- **Top of wrapper:** large centered H2 **"Toolkit"** (56–72px, white) — matches the wireframe's prominent "TOOLKIT" header. Acts as the umbrella over all the carousels that live in this dark section.
- Below the H2: stacked sub-sections, each with their own internal heading and content. For this build, only Brand Kit. Future sub-sections slot in below with 80–120px of vertical rhythm between them.

#### Brand Kit (sub-section inside the Toolkit wrapper)
- Sub-heading: **"Brand Kit"** styled as an H3 (28–32px, 700, white). Sized smaller than the wrapper's "Toolkit" H2 so the hierarchy reads correctly.
- Intro: *"Here's a list of colors and fonts and how to use them. They're the same as this website, so feel free to use this site as a go-by, as well."*
- **5 hardcoded cards** in a Swiper carousel.

**Color cards (×4: White, Beige, Red, Black)**
- Card background: white (so colored swatches stand out against the black section)
- **Header zone (top ~40%):**
  - Title: color name — 24–28px, 700
  - Description: short usage note (e.g., "Reserved for CTAs and moments we really want people to see.")
- **Swatch zone (bottom ~60%):**
  - Big filled rectangle in the actual color
  - HEX value text rendered on top — color auto-chosen for contrast (dark text on light swatches, light text on dark swatches)
- **Hover (desktop, `@media (hover: hover)`):** copy icon button fades in bottom-right. Click → copies hex to clipboard → bottom-center toast "Color copied to clipboard" for ~2s.
- **Touch devices:** copy button is permanently visible.

**Font card (×1: Libre Caslon Text)**
- Same card shape
- **Header zone:** Title "Libre Caslon Text" + description "Used for all headers, body, and footers across the brand."
- **Specimen zone:** big **"Aa"** in Libre Caslon Text — display-size, properly large. (Locked.)
- **Hover:** external-link icon fades in bottom-right. Click → opens `https://fonts.google.com/specimen/Libre+Caslon+Text` in a new tab (`target="_blank" rel="noopener"`).

Color hex values to display: pulled from the existing Webflow variables during build via the variable_tool — locked to whatever those resolve to.

### Footer (component instance)
Existing `Footer` component appended to page body.

---

## Tech choices

### Carousel — Swiper.js
- Loaded once in Page Settings → Footer Code via CDN (`swiper-bundle.min.js` + CSS)
- One Swiper instance for Brand Kit in this build. Same library will host future carousels.
- Config: `slidesPerView: 'auto'`, `spaceBetween: 24`, `keyboard: true`, `a11y: true`, `grabCursor: true`, navigation arrows + drag, pagination dots optional
- Lazy-init: each Swiper initializes only when its container is near the viewport (`IntersectionObserver`). Sets the pattern for future carousels too.

### Copy-to-clipboard + toast
- `navigator.clipboard.writeText(value)` — modern API, no library
- Single global `#toast` element appended once. Function `showToast(msg)` toggles `.is-visible` for ~2s with CSS transitions
- Built once now, reused by every future copy interaction

### Hover-to-reveal icon buttons
- Card is `position: relative`
- Buttons absolutely positioned bottom-right, 36×36px, `opacity: 0`
- `:hover` on card sets `opacity: 1`. Also `:focus-within` for keyboard
- Mobile gating: `@media (hover: hover)` — touch devices see buttons always
- Icons: inline SVG, Lucide-style (`Copy`, `ExternalLink`)

### Red link styling — no global rule
- `.link-red` utility class: red color, underline, inherits font
- Applied explicitly where needed (Welcome's "Download the entire toolkit here", any future emphasis links)
- All other anchors keep their existing styling

---

## Build order

1. **Discovery pass** — query existing styles, variables (hex values), components, asset folders. Verify the `/toolkit` page CTA URL.
2. **Create page** — `Partners Toolkit`, slug `/partners-toolkit`, SEO meta.
3. **Add `.link-red` utility class** to site-wide styles.
4. **Insert Header component**.
5. **Hero (dark intro block)** — build, review, iterate.
6. **Welcome (beige editorial)** — build, review, iterate.
7. **Toolkit wrapper section** — dark section shell with the "Toolkit" H2 at the top. Empty inside.
8. **Brand Kit sub-section scaffold** — H3 + intro paragraph + empty Swiper container inside the wrapper.
9. **Brand Kit cards** — static markup first (5 cards rendered, no Swiper yet), review.
10. **Wire Swiper for Brand Kit + hover-reveal + toast + copy/link-out behaviors**. Review.
11. **Insert Footer component**.
12. **Responsive pass** — tablet, mobile landscape, mobile portrait.
13. **Final review, iterate, polish.**

---

## Decisions locked in

- **Hero**: dark intro block, no photo (like `/team`)
- **Sign Up CTA**: same URL as the existing `/toolkit` page's CTAs (confirm during discovery)
- **Download-entire-toolkit link**: plain `<a class="link-red">` with `href="#"` placeholder
- **No global red `<a>` rule** — explicit `.link-red` class instead
- **Brand Kit section background**: dark (black) — light cards pop against it
- **Font card specimen**: "Aa" in Libre Caslon Text
- **Brand Kit**: hardcoded (5 cards: 4 colors + 1 font)
- **Carousel library**: Swiper.js via CDN, lazy-init per carousel — set up once now, ready for future carousels

---

## Future scope (deferred — not part of this build)

The wireframe shows additional content we'll add in later passes:

- **How to use this toolkit** — short instructional block ("Inspiration" tidbits) that sits between Welcome and Brand Kit. Skipped now; comes back when we have at least one of the other carousels in place to reference.
- **Social Posts** — two sub-carousels (Images with copy-URL + download icons; Copywriting with copy-text icon)
- **Printable Flyers** — PDF thumbnails with download icon
- **Canva Templates** — preview images with external-link icon

**When we return to the carousels:**

1. Create a `Toolkit Items` Collection with these fields:
   | Field | Type | Purpose |
   | --- | --- | --- |
   | Name | Plain Text (required) | Card title |
   | Category | Option | Social Image / Social Copywriting / Printable Flyer / Canva Template |
   | Thumbnail | Image (optional) | Preview |
   | Body | Rich Text (optional) | Caption text for Copywriting items |
   | File URL | Plain Text | Direct download URL or external link |
   | File Size | Plain Text (optional) | Display label like "3.2 MB" |
   | Order | Number (optional) | Manual sort |

2. One Collection List per category, each with its own card template (cleaner than conditional visibility within a single template).
3. Large files (>10MB) hosted on Cloudflare R2 with a custom domain like `downloads.nourishingneighbors.com`. Small images can live on Webflow Assets.
4. Same Swiper + toast + hover-reveal infrastructure from the Brand Kit build is reused as-is — no new tech needed.

The Toolkit wrapper section is designed to host these — they'll slot in below Brand Kit with eyebrow labels "02 · Social Posts", "03 · Printable Flyers", "04 · Canva Templates" continuing the numbered rhythm.

---

## Working agreement

Build one section, review, iterate, move on. Auto mode off — propose before building each section.
