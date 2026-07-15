# Nourish the American Dream — Working Notes

This file is the working reference for building pages on the **Nourish the American Dream** Webflow site. It covers the brand kit, how we collaborate, and Webflow MCP gotchas so we can move fast on subsequent pages.

---

## Site

- **Name**: Nourish the American Dream
- **Webflow Site ID**: `69f9fc9ef7331a2a5d377a3c`
- **Designer URL**: https://nourish-the-american-dream.design.webflow.com
- **Campaign theme**: Albertsons Companies Foundation / Nourishing Neighbors program. Multi-year nationwide movement to end childhood hunger, launched around July 4th, 2026 (250 years after the Declaration of Independence). Tone: editorial, agency-style, optimistic, action-oriented. Echoes of American history and the "Declaration" metaphor.

---

## Working agreement

- **Plan first, then build.** For multi-section pages we draft a plan markdown (sections, copy, layout intent) and review before writing code.
- **Section by section.** Build one section, review, iterate, move on. The user gives copy + visual feedback after each.
- **Photo selection is collaborative.** User picks from curated Unsplash options; user uploads the chosen image to Webflow Assets with a meaningful name (e.g., `freedom`, `girl-eating`, `toolkit-hero`). We reference by Webflow CDN URL.
- **Side-by-side comparison for design alternatives.** When iterating on a section's design, insert the new version *after* the current one with a temporary dashed top border so both render in the canvas; user picks, we delete the loser.
- **Auto mode**: when the user enables it, execute reasonable decisions immediately. When auto is off, propose before building.
- **No commits / pushes.** This is a Webflow project, not a git workflow.

---

## Brand kit

### Colors

Use the **existing** Webflow color variables — do not create new color variables.

| Name  | Variable ID                                          | CSS name           | Use                                  |
| ----- | ---------------------------------------------------- | ------------------ | ------------------------------------ |
| white | `variable-3df2e1e3-8048-b001-a52f-226e6ccb5fbe`      | `--_colors---color` | Text on dark sections, CTA text     |
| beige | `variable-d71ac601-22c6-688b-3aa6-e36f8344cb38`      | `--_colors---beige` | Light section backgrounds, body BG  |
| black | `variable-fe486b9d-68ec-e897-cadf-f9b36248e875`      | `--_colors---black` | Text on light sections, dark BG     |
| red   | `variable-0c84288e-d1cd-c6cf-98ce-95170a6a5dec`      | `--_colors---red`   | CTAs and highest-priority accents   |

> **Note**: the white variable is unusually named `color`. Its CSS custom property is `--_colors---color`.

**Red usage rules:**

- Red is reserved for **CTAs** and **moments we really want people to see**.
- **Sections with photography**: minimize red. Eyebrows in image-rich sections should be muted black (`rgba(0,0,0,0.55)`), not red.
- **Sections without photography** (dark blocks, beige content blocks): red can splash as an accent — eyebrows, divider rules, stat labels, small marks. One splash per section is usually enough.
- The pull-quote red border-left and the drop-cap initial-letter are good places for red accents in narrative sections.

### Typography

**One font family for the entire site**: **Libre Caslon Text**.

- It's already set on the `body` style. **Do not declare `font-family` in any new CSS** — the cascade handles it.
- Limit treatments to ~3–4 distinct sizes/weights across a page:

| Treatment        | Size (desktop) | Weight | Style  | Notes                                              |
| ---------------- | -------------- | ------ | ------ | -------------------------------------------------- |
| Hero display     | 96px           | 700    | normal | H1 only, line-height 1.02                          |
| Section heading  | 56–72px        | 700    | normal | H2 per section, line-height 1.04                   |
| Sub-heading      | 28–32px        | 700    | normal | H3 within sections                                 |
| Stat / number    | 38–80px        | 700    | normal | Big numerals (e.g. revolution stats)               |
| Body large       | 21–22px        | 400    | normal | Lead paragraphs                                    |
| Body             | 17–19px        | 400    | normal | Standard body. Line-height 1.55–1.65               |
| Italic quote     | 28–40px        | 400    | italic | Pull-quotes, climactic statements                  |
| Callout climax   | 60–80px        | 400    | italic | The "drop the mic" moment of a section            |
| Wordmark         | 15–18px        | 700    | normal | Header brand mark. Drops to 16/15px on small/tiny  |
| Eyebrow          | 12–13px        | 700    | normal | Uppercase, letter-spacing 2.5–3px. Used for nav links too |
| CTA              | 16px           | 700    | normal | Uppercase, letter-spacing 2.5px                    |

> Avoid pushing italic callouts past ~80px — bigger gets cartoonish.

### Spacing

- **Section vertical padding**: `160px` desktop, `112px` medium, `80px` small
- **Section horizontal padding**: `32px` desktop, `24px` medium, `20px` small
- **Content container (canonical — keep everything consistent with this)**: content is **max-width `1200px`, centered**, with horizontal gutters of **`32px` desktop / `24px` medium (≤991) / `20px` small (≤767)**. Net content width = `min(1200px, viewport − 2×gutter)`; content left edge = `(viewport − 1200) / 2` on wide screens. (Occasional `880–940px` for centered manifesto-style blocks.)
  - **Sections**: the section element carries the horizontal padding (32/24/20); an inner wrapper gets `max-width: 1200px; margin: 0 auto` (e.g. `.localorgs-hero-inner`, `.ways-inner`).
  - **Self-contained blocks** (the `Header`'s `.header-inner`, the Local Orgs map embed's `.lo-map-shell`): bake the gutter in — `max-width: 1264px` (= 1200 + 2×32), `margin: 0 auto`, `padding: 0 32px` (→24 at ≤991, →20 at ≤767), `box-sizing: border-box`. This lands content at exactly 1200px and aligns with section content at every breakpoint.
  - **Gotcha**: do **not** use `max-width: 1200px` *with* its own side padding (border-box) — that yields only **1136px** content and sits 32px narrower each side than real sections. The `Header` originally did this (1136) and drifted out of alignment; fix is `max-width: 1264px` so its content is a true 1200.
- **Inter-row gap inside a section**: 80–120px between major moments
- **Eyebrow → H2**: 24–36px margin-bottom on the eyebrow
- **H2 → body**: 24–36px margin-bottom on the H2
- **Body → CTA**: 32–36px (use the `.cta-spaced` combo class)

### Component patterns

#### CTA (`.cta` class)

Single canonical button class. Use `.cta` alone, or with one of the combo classes for variants.

- Red bg, white text, 26×60px padding, 16px / 700 / 2.5px letter-spacing, uppercase
- Hover: `translateY(-2px)` + soft red-tinted box-shadow
- Small breakpoint: 18×36px padding, 13px font

Combo classes:
- `.cta-spaced` — adds `margin-top: 36px` and `align-self: flex-start` (so it left-aligns inside a flex parent). Use when the button sits beneath a body paragraph.
- `.cta-header` — compresses padding to 14×32 for the header bar. Same text style, smaller chrome.

#### Eyebrow

Small uppercase label. Two flavors:

- **Splash red** (`color: var(--_colors---red)`) — for image-free sections that need a red moment
- **Muted black** (`color: rgba(0,0,0,0.55)`) — for image-rich sections so the eyebrow doesn't compete with photos

13px / 700 / 3px letter-spacing / `text-transform: uppercase` / `margin-bottom: 24–36px`.

#### Dividers (hairline rules)

The Webflow Designer canvas renders thin divs as thick gray placeholders, but the **published page renders them as a true 1px hairline**. Don't be fooled by the canvas preview.

- Light section divider: `height: 1px; min-height: 1px; max-height: 1px; flex-shrink: 0; background-color: var(--_colors---black); opacity: 0.12; width: 100%`
- Dark section divider: same but `background-color: rgba(255,255,255,0.18)` (no opacity)
- Accent red rule (centered, narrow): `width: 80–100px; height: 2px; min/max-height: 2px; background-color: var(--_colors---red); margin: 0 auto`

#### Photos

- Use Webflow CDN URLs as CSS `background-image` on a div (more reliable than `<img>` for full-bleed and aspect treatments)
- Use fixed `height` not `aspect-ratio` (the Webflow WHTML parser drops `aspect-ratio`)
- Common heights: hero 92vh; in-section photos 380–540px desktop, 320–440px tablet, 260–340px mobile
- `background-size: cover; background-position: center; background-repeat: no-repeat`

#### Page section rhythm

Alternate dark and light sections so the page reads as a story:

1. Hero — dark photo overlay
2. Editorial / about — beige
3. Movement / rally — black
4. Benefits / participation — beige
5. Resources / closing — black

Don't run two same-color sections in a row.

---

## Voice & content patterns

- **Headlines**: declarative and short ("Nourish the American Dream", "Join the Revolution", "Our Declaration").
- **Subtitles**: 1–2 sentences, no hype-words.
- **Body**: editorial — full sentences, no marketing-bullet voice in body paragraphs. Bullet lists with icons are fine for benefits/activations.
- **Italic** = climactic, slow-down moment. Reserve for pull-quotes and section-closing callouts.
- **Avoid**: "Feed the American Dream" (early naming). The campaign is **Nourish the American Dream**.
- **Section-closing callouts** are powerful: end a section with an oversized italic statement that ties the section's argument to the campaign mission.

---

## Webflow MCP working patterns

### ⚠️ July 2026: MCP server tool rename + connector bug

The Webflow MCP server **renamed its entire tool set** (~July 2026). The old Designer tool names (`element_tool`, `style_tool`, `whtml_builder`, `element_builder`, `de_component_tool`, `de_page_tool`, `component_builder`) were **removed**. New taxonomy (headless — most take `siteId` + `pageId` top-level and an optional `scope_component_id` instead of canvas navigation):

- `data_element_tool` — element tree read/write (query_elements, set_style, set_text, set_attributes, set_settings, `set_dom_id` ← replaces set_id/update_id_attribute, move/remove_element, get_bindable_sources…)
- `data_element_builder` — create elements (same type enum incl. Form/FormTextInput etc.)
- `data_whtml_builder` — WHTML insert (now takes siteId + pageId)
- `data_style_tool` — create_style/update_style/get_styles (+ variable-mode actions). Combo: `parent_style_name` (singular) per the guide
- `data_component_tool` — components/props/variants/instances (headless; no open_canvas needed)
- `data_component_builder` — insert component instances (incl. into slots)
- `designer_tool` — the only canvas-coupled tool left (select_element, get_selected_element)
- `data_forms_tool` — list forms + submissions (new)
- `data_pages_tool` gained create_page (headless beta); `data_cms_tool`, `data_assets_tool`, `data_scripts_tool` etc. unchanged
- Full usage guide: call `webflow_guide_tool` (verbose; ~59KB)

**Connector bug**: Claude Desktop/claude.ai sessions (Webflow via Claude Connectors) freeze their tool list at session start — mid-session "Refresh tool list" in connector settings did NOT propagate into a running session. Webflow's recommended fix: connect Claude Code **directly** via `claude mcp add --transport http webflow https://mcp.webflow.com/mcp` (already added to this project's local config), then authenticate via `/mcp` in an interactive session (OAuth browser flow). New sessions get the current tool list.

### In-flight work (post-campaign updates, July 2026)

Campaign is over. Two builds in progress — **script side done, Designer side pending**:

1. **2027 signup modal** — replaces every Sign Up link (all point at the retired MS Forms URL; a site-wide JS intercept in `site-footer-code.html` §5 catches `a[href*="forms.office.com"]` + `[data-action="open-signup-modal"]` and opens `.signup-modal`). Modal lives in the **Footer component** (`eb6c9e66-56dc-a1e2-618f-9964ed484be7`) — NOT the Header (its scroll transform breaks position:fixed children). Pending Designer build: styles `signup-modal` (fixed overlay, display:none, z-index 9999; JS sets display:flex inline), `signup-modal-backdrop` (abs fill, rgba(0,0,0,0.72)), `signup-modal-card` (white var bg, max-w 520, pad 48/44, 3px radius, max-h 90vh auto-scroll), `signup-modal-close` (abs 12/12, 38px, "×" text), `signup-modal-title` (26px/700), `signup-modal-lead` (16px, black-65%), `signup-form-label` (12px/700/2px ls uppercase black-55%), `signup-form-input` (100%, 12/14 pad, 1px black-18% border longhand, 3px radius, 16px), `.cta` + combo `cta-modal` (width 100%), styled success/error. Native Webflow Form named "2027 Campaign Signup" with fields Contact Name (req), Contact Email (email, req), Partnering Org Name (optional). Copy — title: "The 2026 Nourish the American Dream campaign is complete." / lead: "Sign up to be notified about participating in the 2027 campaign." / success: "Thank you for doing your part to end childhood hunger in America. We'll be in touch about the 2027 campaign."
2. **Quote Carousel component** — new component: dark section `.quotecar-section` > `.quotecar-inner` (880px centered) > red eyebrow "Partner Voices" + H2 "The movement, in their words." + `.quotecar-mount` > 5 × `.quotecar-item` (each: `.quotecar-quote` italic 24px white-92% + `.quotecar-attr` eyebrow-style white-55%). Quotes (verbatim from user, outer quote marks stripped): Feeding Westchester, Hunger Free Vermont, The Food Bank of Lower Fairfield County, Caldwell Meals on Wheels, Move for Hunger (skipped ROCK / Empowering the Masses / Sunshine Division for length). Items all visible in Designer (stacked); the Footer Code JS (§6 of `site-footer-code.html`) absolutizes + cross-fades them, injects arrows/dots, 9s auto-advance, min-height = tallest quote. Build path: whtml-insert the section on /partners before the Footer instance → `transform_element_to_component` "Quote Carousel" (replace: true keeps an instance in place for review).

`site-footer-code.html` already contains both features' CSS+JS (§5 modal, §6 carousel) — user must re-paste into Site Settings → Custom Code → Footer Code and publish once the Designer side is built.

### Hand off to the user — operations that are faster in Designer than via API

**Stop attempting these via API after one verification. Ask the user to do them in Designer instead — they take ~30s each and the API either silently fails or burns 10+ minutes.**

1. **CMS bindings on newly-created component props.** API returns `Prop values updated` but `hasOverride` stays `false` and `value` stays at the default. Affects ALL prop types when the prop was just created in the same session — not just `richText`. Confirmed for `string`, `link`, `image` props. **Workaround**: user opens the instance in Designer, clicks the prop's purple-dot menu → "Get from..." → CMS field. Existing CMS field must have at least one item with content for the binding option to appear.
2. **richText prop bindings on instances.** Same as above — rich text is even pickier because it renders as a `RichTextPropElement` slot.
3. **Visibility bindings on new variants.** Webflow's conditional/comparison visibility (e.g., `type === "brand-color"`) is not exposed via API — only `sourceType: "conditional"` is visible on read. **Workaround**: user adds a boolean visibility prop per variant on the component (e.g., `show-brand-color`), binds each variant's Visibility setting to its matching boolean in Designer. CMS items set the right boolean to drive which variant renders. Don't try to substitute with JS/CSS hacks — the boolean pattern is the actual architecture.
4. **Collection List Source / Filter / Sort.** Not API-exposed. User configures in the Designer right panel after the Collection element is created.
5. **Style property bindings to props** (e.g., background-color bound to a string prop). Not API-exposed and the Designer UI sometimes doesn't surface them either. **Workaround**: bind a `data-*` attribute to the prop and read it from JS at runtime.

**Don't do these via API even once.** Build the structure, run a single verify query, and if the binding/setting didn't take — hand it to the user with a clear list.

### Style creation & combo classes

- Create a single base class for shared component styles (e.g. `.cta`), then create combo classes underneath for variants (e.g. `.cta-spaced`). Pass `parent_style_names: ["cta"]` when creating the combo. Combo classes set only the deltas from the base.
- Variants are about real visual difference (size, color, dark/light context). For positional differences (margins), prefer combo classes over inline styles.

### Editing in place vs. rebuilding

- **In-place** (preferred when possible):
  - `element_tool > set_style` — swaps an element's class list (replaces, not additive — pass every class you want to keep)
  - `element_tool > set_text` — change visible text
  - `element_tool > add_or_update_attribute` — HTML attributes
  - `style_tool > update_style` — change a class's properties (per-breakpoint via `breakpoint_id`, per-pseudo via `pseudo`)
- **Rebuild** (`whtml_builder` or `element_builder`): use when changing element tag/type, restructuring DOM, or when in-place would touch too many things.

### WHTML builder gotchas

| Issue                                                          | Workaround                                                                 |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `<style>` tags forbidden in HTML param                         | Put all CSS in the `css` param                                             |
| **Classes in the HTML are only applied if they're defined in the `css` param.** Insert with no `css` and the elements come in class-less. | Either define every class in `css`, OR insert class-less and apply existing classes afterward with `element_tool > set_style` (the pattern used for header nav links + the National card children). |
| **The whole insert silently rolls back** (reports success, nothing persists) when the HTML contains an `<input>`, an inline `<svg>`, or `id=""` attributes. | Insert plain divs/links/headings only. Add the search `<input>`/icons inside an HTML Embed instead (that's why the Local Orgs map is an Embed, not WHTML). Set DOM ids afterward via `element_tool` (or just target elements by unique class in JS). |
| `<script>` tags preserved in DOM but don't reliably run on publish | Use Page Settings → Custom Code → Footer Code instead                  |
| Attribute selectors (`[data-fade]`) get dropped                | Use class-based selectors (`.fade-up`)                                     |
| Shorthand CSS (`border: 1px solid red`) sometimes drops the rule | Use longhand (`border-top-width`, `border-top-style`, `border-top-color`)  |
| `aspect-ratio` may not apply                                   | Use fixed `height` or `padding-bottom: 100%` trick                         |
| Inserting an element with an existing class name **renames** the new class | Either use new class names or accept the rename and reuse via `set_style` later |
| Custom `@media` queries (other than Webflow's breakpoints) get stripped | Use Webflow breakpoint names: Desktop, Tablet (`medium`), Mobile Landscape (`small`), Mobile Portrait (`tiny`). Feature queries like `@media (hover:hover)` and value queries like `@media screen and (max-width: 991px)` (Webflow's medium breakpoint expressed numerically) DO survive the CSS injection in Page Settings → Custom Code — so those work in injected `<style>` blocks. |
| Designer must be in **Design mode** (not Preview)              | User toggles via the eye icon top-right of the Designer                    |

### Element_builder / element_tool gotchas

| Issue                                                          | Workaround                                                                 |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `set_text` on nested TextBlock child during element_builder creation can silently fail — element renders with the Webflow placeholder text ("This is some text inside of a div block.") | After creation, query the element to find the inner `String` node and call `set_text` on the **String child** (the parent Block doesn't support `set_text` directly) |
| Multi-prop creation in one `create_prop` batch frequently times out for 8+ props | Send as 1-3 props per call, OR fire many parallel single-prop calls. After timeouts, the operation often succeeded server-side — verify with a query before retry |
| Component prop types are **immutable** — can't change a `string` prop to `richText` | Delete the prop via `remove_prop`, then create a fresh one with the desired type. Any element bindings to the deleted prop go invalid; rewire them |
| `set_settings` returns "Element not found" when targeting page elements while the component canvas is open (or vice versa) | Use `de_component_tool.open_canvas` to switch context before write operations (`component_id` for the component canvas, `page_id` for the page) |
| `set_style` on an element **replaces all classes** — not additive | Always pass the full class list you want, including any classes you want to keep |
| `update_id_attribute` accepts only static IDs (use `set_id` for prop-bound IDs) | Most cases want static — fine. Note that the resulting DOM id is normalized: invalid chars stripped, spaces → hyphens, lowercased |
| **CMS bindings on newly-created component props silently fail via API** — affects all prop types (`string`, `link`, `image`, `richText`, etc.) when the prop was just created. `set_component_instance_prop_values` returns `Prop values updated` but `hasOverride` stays `false` and `value` stays at its default. Static values DO write (so the prop is functional) — only CMS bindings are rejected. | User binds in Designer: open the instance → in the right panel, click the prop's purple-dot menu → "Get from..." → pick the CMS field. For richText specifically, double-click into the rich text area and bind via the in-context editing UI. **Binding option only appears once the target CMS field has at least one item with content.** See the "Hand off to the user" section above — don't burn time retrying via API. |
| CMS `update_collection_field` doesn't accept `type` — field types are immutable | Delete + recreate. Webflow **reserves the old slug** for a period; the new field gets `slug-2` (display name unchanged). For our `social-copywriting--body`, that's why the field's actual slug is `social-copywriting--body-2` |
| Style property bindings (e.g., bind `background-color` to a string prop) are not exposed by the API. The Designer UI sometimes doesn't expose them either (no purple-dot "Get from..." dropdown for color → string-prop binding) | Use a **data attribute** on the element bound to the string prop, then JS reads the attribute and applies the style at runtime. Pattern used for swatch bg color, text-on-dark class swap, has-border conditional. JS lives in the page's Custom Code |
| Collection List **filter/source** settings aren't exposed by the API (no settable key for the collection binding, filter rules, or sort) | User configures in Designer: click the Collection List → right panel → Source / Filter / Sort. After the user binds the collection, prop-binding via API works |
| `data_scripts_tool` calls return 404 "Custom code block not found" for sites that haven't initialized API-managed Custom Code | The site's existing UI-managed Custom Code (Site Settings → Custom Code, Page Settings → Custom Code) is a separate system not visible to the API. For now, save JS to a file in the project root and paste manually into Page Settings → Custom Code |
| **`style_tool > update_style` on the `main` breakpoint silently no-ops on this site** — reports `"updated"` but the value never changes (verified repeatedly across `localorgs-hero`, `header-inner`, `natorg-cta`, `localorgs-map-wrap`, etc.). It can also **wipe** Designer-set properties (e.g. a background image) on the touched class. `medium` / `small` / `tiny` updates work fine. | For any **desktop-only** style change, don't use `update_style`. Instead `create_style` a fresh class (or combo via `parent_style_names`) with the property baked in — `create_style` writes `main` reliably — then `set_style` it onto the element. The Local Orgs hero stacks `lo-hero-photo` + `lo-hero-pos` + `lo-hero-inner-fluid` combos exactly for this reason. Combo specificity (`.base.combo`) overrides the base, so it's also how you "change" a stuck base value. |
| `create_style` / `update_style` silently **drop a single-value `background-position: center`** | Always use a **two-value** position (`50% 0%`, `30% 50%`, `center top`). Single keywords get dropped. |
| **`remove_style` on a combo fails** ("Style … not found") even with the right `parent_style_names`, so you can't delete-and-recreate a combo to fix it | Add a *new* combo with a different name carrying the corrected property and `set_style` all of them onto the element (combo specificity wins). |

### CSS Grid + carousel layout gotcha

Putting a carousel (or anything with wide intrinsic content) inside a CSS Grid item without `min-width: 0` lets the grid track expand to fit the carousel's slide row — and the entire grid container overflows horizontally. Symptoms: "infinitely wide" carousels, the title overflowing, layout shattered.

**Fix:** add `min-width: 0` to **every grid item** that contains a carousel or other wide content. The `.ptoolkit-subsection` and `.ptoolkit-toc-mount` classes on `/partners-toolkit` both have this set.

### Smooth scroll easing

Don't use CSS `scroll-behavior: smooth` — the browser default has a slow-start + fast-end feel users describe as "jumpy." Implement a JS-driven scroll with `requestAnimationFrame` and a custom easing function:

```js
function easeOutCubic(t){ return 1 - Math.pow(1 - t, 3); }
```

Over ~700ms. Intercept all `a[href^="#"]` clicks via delegated `document` listener, compute the target Y minus the sticky-header offset, and animate. The `/partners-toolkit` script implements this — copy from there.

### CMS-driven carousel pattern (used on `/partners-toolkit`)

Pattern for a CMS-driven Swiper carousel:

1. **DOM structure** — apply `.ptoolkit-carousel` directly to the Collection List Wrapper (DynamoWrapper). Don't nest it inside an outer container — flatten so the DynamoWrapper IS the carousel container (matches the structural depth of the hardcoded `<div class="ptoolkit-carousel">` pattern Swiper expects).
2. **Class promotion** — apply `swiper-wrapper` class to the DynamoList element (Webflow's CMS items container) and `swiper-slide` class to the DynamoItem template element. Both Webflow's auto-classes (`w-dyn-items`, `w-dyn-item`) and these will be present at render time; Swiper picks up `.swiper-wrapper` and `.swiper-slide` regardless.
3. **Filtering** — user sets the Collection List Source to **Filter** mode (not "Selected items") with rules like `Group equals brand-kit`. Designer-only.
4. **Item template** — a single Toolkit Item component instance inside the DynamoItem. Component handles polymorphism via per-variant visibility props.
5. **Swiper config** — uses default `wrapperClass: 'swiper-wrapper'` and `slideClass: 'swiper-slide'`; no overrides needed when the classes are present.

### Local Orgs Mapbox map pattern (used on `/local-orgs`)

A CMS-driven Mapbox map without exposing a server API token at runtime. Architecture:

1. **One self-contained HTML Embed** holds the entire interactive widget: Mapbox GL JS (CDN), all CSS + JS inline, and a CONFIG block with the **public** `pk.` token + style URL baked in. Source of truth = `local-orgs-map-embed.html` in project root; edit the file then paste the whole thing into the page's single Embed. The map markers are red campaign pins with clustering; click a pin → popup (logo + name + address + "Visit site" → website). Filters: debounced name search + a derived-from-data state checkbox dropdown; the left list is **viewport-synced** (re-renders on `moveend`, intersected with the active filters).
2. **The data comes from hidden Collection List(s)** the JS reads from the DOM (server-rendered, so no runtime API token). User binds in Designer: Collection Item class `org-item`; inside it bind text elements `org-name`, `org-lat`, `org-lng`, `org-state`, `org-address`, a Link Block `org-website` (link → Website field), an Image `org-logo` (→ Logo field). Set the Collection List Wrapper to `display:none`. Filter the list to `Is National = false` so only Local orgs map.
3. **>100 items (Webflow caps a Collection List at 100):** add a **second** hidden Collection List (same filter) with **Items per page 100 + skip first 100** (clean, non-overlapping) — OR opposite Sort with overlap. The embed JS reads `.org-item` across *both* lists and **dedupes by `lat,lng|name`**. Covers up to ~200; add a third list past that.
4. **Empty image fields:** Webflow renders an empty Image binding as `<img class="… w-dyn-bind-empty" src="…/placeholder.<hash>.svg">` — a *non-empty* placeholder URL, so a naive `src` check shows a broken image. The JS treats a logo as absent if the element has `w-dyn-bind-empty` OR its src contains `/placeholder.`.
5. **Mobile:** desktop has a left list ⟷ map split; below 991px the list is hidden and a **Map / List segmented toggle** swaps `data-mode` on `.lo-layout` (list shown full-width in List mode; tapping a card flips back to Map + flies/opens popup; `map.resize()` after switching since the canvas was hidden).
6. **Container/spacing** is a real Webflow section (`.localorgs-map-section` > `.localorgs-map-inner`), NOT the embed — the embed's `.lo-map-shell` is just `display:block`. Keeps spacing tunable in the Designer.

**Bulk-import + geocoding recipe** (used to load 146 orgs from a sign-up CSV): parse CSV with a real CSV parser (multi-line quoted address fields), normalize the website to a proper URL, **forward-geocode each address via the Mapbox Geocoding API** (`api.mapbox.com/geocoding/v5/mapbox.places/{addr}.json?access_token=…&country=us&limit=1`) → lat/lng + state (`context[].short_code` `US-XX`). When the geocoder's state disagrees with the state parsed from the CSV address (PO-box mis-hits), strip the PO box and re-geocode, else override state from the address. Required Option field (State) needs a valid option ID per item — derive abbreviation, map to the option ID. Create items in batches of ~50 via `data_cms_tool > create_collection_items` (`isDraft:false`), then `publish_collection_items` in batches of ~75. Webflow rejects empty **required** Link fields, so blanks were filled with `#` placeholders (logged for the user). A large `list_collection_items` response exceeds the tool's token cap — read the saved tool-result file with `jq` instead.

### Polymorphic component rendering

**Use per-variant boolean props with native Webflow Visibility binding.** Used in production on `/partners-toolkit`. Pattern:

1. Add one boolean prop per variant on the component (e.g., `show-brand-color`, `show-brand-font`, `show-canva-template`).
2. On each variant's root element, bind its Visibility setting to the matching boolean prop **in Designer** (the visibility binding is not API-exposed — sec. "Hand off to the user" above).
3. CMS items drive which variant renders. In the CMS, items can be filtered/grouped however you like; the `type` discriminator + a parallel set of booleans (or comparison rules in Designer UI) decide the visible variant.

Don't try alternative patterns:
- **JS/CSS hack** (hide variants based on `data-type` attribute) — looks tempting but conflicts with Webflow's render of the bound visibility. Skip.
- **Bind Visibility directly to the string `type` prop** — Webflow treats any non-empty string as truthy, so the visibility never toggles.
- **Comparison binding via API** (`type === "brand-color"`) — Designer UI supports this but the API doesn't expose it. Reads back as `sourceType: "conditional"` and isn't writable.

### Sticky sidebar TOC pattern

Used on `/partners-toolkit` for the Toolkit TOC sidebar. Reusable for any section that needs left-rail in-section navigation:

1. Wrap section's inner container in `display: grid; grid-template-columns: <sidebar-width>px 1fr; column-gap: <gutter>px; max-width: <wider-than-1200>px`. Bump max-width by the sidebar width + gutter so the content area doesn't shrink versus the rest of the site.
2. Title element: `grid-column: 1 / -1` to span both columns.
3. Sidebar mount element: `grid-column: 1; grid-row: 2 / 99; position: sticky; top: <header-height + buffer>px; align-self: start; height: max-content; min-width: 0`.
4. Content items (subsections, etc.): `grid-column: 2; scroll-margin-top: <header-height + buffer>px; min-width: 0`.
5. Mobile (≤991px): grid collapses to single column; sidebar mount hidden via `display: none !important`. Replace with a floating bottom-right button + bottom sheet (see `/partners-toolkit` script).
6. JS auto-builds the nav from `.ptoolkit-h3` headings inside subsections with stable IDs. New subsections appear automatically as long as they have an `id`.

### Iconography (update)

- Inline SVG icons are best inserted via WHTML into existing LinkBlock/Button elements. Pattern: `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><...lucide paths...></svg>`. Always set explicit `width`/`height` attributes — Webflow doesn't apply CSS to nested SVGs via descendant selectors.
- For action buttons with two icons (copy + download), use the `.action-secondary` combo class (overrides `right: 18px` → `right: 64px`) on the second button. **Don't wrap two absolute-positioned buttons in a flex `actions-wrap`** — both buttons were `position: absolute` inherited from `.ptoolkit-card-action`, so they collapsed to 0 width and stacked on top of each other inside the wrap. Direct sibling absolute positioning with the combo class is cleaner.

### Card design conventions (updated)

- **Border radius**: cards (`.ptoolkit-card`), swatches, image displays, specimens, and modal cards all use **3px** border radius (very subtle, takes the edge off without looking soft). This replaces the original 20px which felt too playful.
- **Card dimensions** on `/partners-toolkit`: `min-height: 440px` desktop, `400` tablet, `360` mobile. `padding: 28px` desktop, `24px` mobile.
- **Color swatch background** is dynamic (driven by CMS hex value). Pattern: `data-bg-color` attribute on the swatch element bound to the CMS hex string prop, JS reads it at runtime and applies as `style.backgroundColor`. Same pattern for the hex text color (`data-text-on-dark` boolean toggles `.hex-on-light` / `.hex-on-dark` class) and the swatch border (`data-has-border` boolean for the white swatch).
- **Modal preview** for text-heavy cards: opens centered, displays cached HTML, has a small "Copy" button (icon + label, no card-type-specific wording so it's reusable for any future text-card type). Close via X / backdrop / Esc. Copy preserves rich text line breaks when pasted as plain text.

### Interactions / animations

The Webflow MCP does **not** expose the IX2 (Interactions) API. Two options:

1. **Custom Code via Page Settings** — paste a small `IntersectionObserver` script in the page's Footer Code. The `fade-up` and `is-visible` Webflow classes already exist on the site to support this pattern; the script just toggles `is-visible` on elements that have `fade-up`.
2. **Native IX2 in the Designer** — set up a "Scroll Into View" element trigger with `Affect → Class` so it fires on every element with a chosen class (e.g., `fade-in`). One-time setup, then apply the class to anything via the Style panel.

For most pages, native IX2 is preferred — it's editor-discoverable for the user, runs without custom JS, and is what other Webflow designers expect.

### Asset references

- Upload photos to Webflow Assets manually (drag into the Assets panel), then re-query `asset_tool > get_all_assets_and_folders` to get the CDN URL.
- Use the CDN URL as a CSS `background-image` for full-bleed sections; use the asset ID with an Image element when you want Webflow's responsive image variants and `srcset`.
- Source candidates from Unsplash. Curate 4–6 options per slot, let the user pick.

### Iconography

- Inline SVGs in WHTML markup work well. Use **Lucide-style** line icons (`viewBox="0 0 24 24"`, `stroke="currentColor"`, `stroke-width="1.5"`, `stroke-linecap="round"`, `stroke-linejoin="round"`).
- Set explicit `width` / `height` attributes on the `<svg>` element — Webflow won't apply CSS to nested SVGs via descendant selectors (no descendant selectors in the style system).
- Use `color: var(--_colors---black)` on the SVG's parent — SVGs with `stroke="currentColor"` inherit it.

---

## Pages built so far

### `/partners` — Partners (recruitment / outreach)

> Despite the title "Partners Toolkit," this page lives at slug **`/partners`** (not `/toolkit` — that was the original working title). It's the **recruitment** page partners land on before signing up. The actual working toolkit is at `/partners-toolkit` (see below).

Sections in order:

1. **Hero** — full-bleed kids-running photo (`toolkit-hero` asset), dark overlay, H1 "Nourish the American Dream", subtitle, CTA.
2. **Our Declaration** — editorial two-row with `freedom` photo + `girl-eating` photo, body paragraphs, closing italic callout: "Because the American Dream starts with a full plate."
3. **Join the Revolution** — black background, H2 + body + 3-stat strip (July 1–7 / $5M / Nationwide) + CTA.
4. **Why Participate?** — beige, 2-column layout (heading + CTA on left, bulleted benefits with icons on right), legal footnote.
5. **Ways to Activate** — beige, numbered editorial rows (01, 02) with red Caslon numbers, italic toolkit note.
6. **Toolkit Resources** — black, "Available June 1" red-bordered badge, headline, body, 5 resource tags.

All CTAs (`Sign Up`, `Join Us`) link to the Microsoft Forms signup URL: `https://forms.office.com/Pages/ResponsePage.aspx?id=oAT2t6kAiEGSSELzparC6XWJ-PaTgBhHqs0OHg857NdUM0VWUzlOUjFEVjJGUTlUTkdXMTdCTkpaSS4u`. Reuse this URL for any new "Sign Up" entry point across the site.

### `/partners-toolkit` — Partners Toolkit (working toolkit, CMS-driven)

The actual toolkit page partners use after signing up. CMS-driven; new carousels and items can be added entirely via the CMS without touching code.

Page ID: `6a1470d86b70d174826a7b1c`. Body element ID: `6a1470d86b70d174826a7b28`.

Sections in order:

1. **Header** (component instance — transparent over the dark Hero).
2. **Hero** — dark intro block, no photo (mirrors `/team` pattern). H1 "Partners Toolkit" (96px), subtitle "Everything you need to nourish a movement.", `.cta` Sign Up button linked to the same MS Forms URL as `/partners`, red `.ptoolkit-rule` (80×2px). Bottom-right: a **"Jump to toolkit"** link that smooth-scrolls to `#toolkit` (subtle white-on-black with a downward chevron icon).
3. **Welcome** — beige editorial. Eyebrow-less. H2 "Welcome partners!" (64px), two body paragraphs, then an inline "Already have a plan? [Download the entire toolkit here.](#)" line. Uses `.link-red` utility for the red emphasis link. Toolkit bundle URL not yet wired.
4. **Toolkit** (dark `id="toolkit"`) — CSS Grid layout: 220px **sticky TOC sidebar** on the left + content on the right. Big centered "TOOLKIT" H2 (uppercase, 64px, 0.04em letter-spacing). Below the title, seven flat carousel subsections share the dark wrapper:
   - **Brand Kit** (`id="brand-kit"`) — 4 colors + 1 font
   - **Social Posts — Images** (`id="social-posts-images"`) — 6 ready-to-post images
   - **Social Posts — Copywriting** (`id="social-posts-copywriting"`) — 4 captions (Week Before, Launch, Midway, Final Push)
   - **Email Templates** (`id="email-templates"`) — 3 emails (Launch, Midway, Final Push). Meta = email purpose + date; title = subject line; body = email body (richText)
   - **Website Copy** (`id="website-copy"`) — 2 blocks (Our Declaration, Join the Revolution)
   - **Key Messages** (`id="key-messages"`) — 1 block (Campaign Overview)
   - **Canva Templates** (`id="canva-templates"`) — 4 templates (Email Banners, Flyer, Logo Lockup, Website Banner). Title + description + thumbnail + external link to Canva edit URL (new tab)
   
   Each subsection: H3 + intro paragraph + Swiper carousel (3 per page desktop / 2 tablet / 1.15 mobile, with prev/next arrows and keyboard nav). Carousels are CMS-driven via the `Toolkit Item` component (see Components below) inside Collection Lists filtered to the matching Group.
5. **Footer** (component instance).

**TOC sidebar (`.ptoolkit-toc-mount` mounted as second child of `.ptoolkit-toolkit-inner`):**
- Desktop: sticky vertical nav with a "TOOLKIT CONTENTS" eyebrow label and a list of section links. Active section gets brand-red text + 2px red left bar (Google Docs style). Inactive is white at 55% opacity.
- Mobile (≤991px): the sidebar mount is hidden; a floating red **"TOC" button** appears bottom-right of the viewport (only when the toolkit section is in view via IntersectionObserver). Button label shows the current active section name. Tap → bottom sheet with the full list slides up from the bottom of the screen. Tap a section, the backdrop, or Esc to close.
- Auto-built by the page script — iterates `.ptoolkit-subsection` elements inside `#toolkit` and reads each one's `.ptoolkit-h3` text + `id`. Adding a new carousel = add a new subsection with an `id` and H3 — TOC updates automatically.
- Active-section tracking via IntersectionObserver with `rootMargin: '-100px 0px -70% 0px'` (top-third of viewport is the "active zone").

**Style classes new to this page (`ptoolkit-*`):**
- Hero: `ptoolkit-hero`, `ptoolkit-hero-inner`, `ptoolkit-h1`, `ptoolkit-lead`, `ptoolkit-rule`, `ptoolkit-hero-jump`
- Welcome: `ptoolkit-welcome`, `ptoolkit-welcome-inner`, `ptoolkit-h2`, `ptoolkit-body`, `ptoolkit-eyebrow-red`, `ptoolkit-download-line`, `link-red`
- Toolkit wrapper: `ptoolkit-toolkit`, `ptoolkit-toolkit-inner` (CSS Grid, `220px 1fr`, max-width `1400px`), `ptoolkit-toolkit-title`, `ptoolkit-subsection` (grid-column: 2; **`min-width: 0`** — see Gotchas), `ptoolkit-subsection-spaced` (combo, adds `margin-top: 120/88/64`), `ptoolkit-h3`, `ptoolkit-h4` (no longer used after the flatten — kept for reference), `ptoolkit-body-light`, `ptoolkit-carousel`
- TOC: `ptoolkit-toc-mount`, `ptoolkit-toc`, `ptoolkit-toc-label`, `ptoolkit-toc-list`, `ptoolkit-toc-item`, `ptoolkit-toc-link` (`+is-active`)
- Cards (used by the `Toolkit Item` component): `ptoolkit-card` (+ variants `-color`, `-font`, `-image`, `-copy`, `-canva`), `ptoolkit-card-header`, `ptoolkit-card-title`, `ptoolkit-card-meta`, `ptoolkit-card-desc`, `ptoolkit-card-swatch`, `ptoolkit-card-hex` (+ `hex-on-light`/`hex-on-dark`), `ptoolkit-card-specimen`, `ptoolkit-card-image-display` (shared by social-image and canva-template — has `-20px` negative margins to push thumbnail close to card edge), `ptoolkit-card-image-fill`, `ptoolkit-card-copywriting-body` (now `display: block` — was `-webkit-box` clamp which broke `<p>` margins), `ptoolkit-card-action` (+ `action-secondary` combo to shift left when two actions on one card), `toolkit-item` (component root)
- Page Settings → Custom Code: substantial inline `<script>` block (current version v2.5). Source of truth is `/Users/jesse/Code/NourishtheAmericanDream/partners-toolkit-script.html` in the project root. When you change script behavior, update that file first, then user re-pastes into Webflow.

**Page Settings → Custom Code script (v2.5) handles:**
- Loads Swiper CSS + JS from `cdn.jsdelivr.net/npm/swiper@11`
- Inits Swiper on every `.ptoolkit-carousel` (3-per-page desktop, paging arrows, drag, keyboard, a11y). Each init wrapped in try/catch so one bad carousel can't kill the others.
- Brand-color swatch styling: reads `data-bg-color` / `data-text-on-dark` / `data-has-border` data attributes (bound from CMS via component props) and applies bg color + class swap + border
- Caption truncation + caching: copywriting card body innerHTML cached; truncation walks top-level blocks (`<p>`, `<li>`), keeps whole blocks under 280 chars, truncates the last partial block while preserving its tag wrapper. Old behavior flattened to plain text and killed all paragraph spacing.
- CSS for rich text inside `.ptoolkit-card-copywriting-body p/ul/ol/li/strong/em/br` so paragraphs render with proper spacing on the card (not just in the modal).
- Caption preview modal (centered, white card, 3px radius, max-width 640px) with header (eyebrow + title), full rich body (paragraphs, bold, italic, lists, links styled), and a small Copy button (icon + "COPY"). Closes via X / backdrop / Esc
- Action handlers via **single delegated click listener on `document`** — `data-copy` (hex), `data-action="copy-image-url"` (reads sibling `<img>.src`), `data-action="download-image"`, `data-action="copy-caption"` (uses cached plain text), `data-action="preview-caption"` (opens modal). Brand-font and canva-template external-link actions are regular `<a target="_blank">` and bypass JS entirely. The v2.4 pattern bound these handlers *inside* `Swiper.onload` which meant one bad init killed all of them — the v2.5 delegation pattern is the fix.
- TOC auto-build + active-section tracking + JS-controlled smooth scroll (`easeOutCubic` over 700ms — replaces native `scroll-behavior: smooth` which felt jumpy)
- Toast notifications (bottom-center, "Copied to clipboard" etc., 2s)

### `/` — Home (Coming Soon)

Single-section placeholder until the campaign launches.

1. **Header** (component instance, transparent over the dark section).
2. **Coming Soon** — black, `min-height: 100vh` so the section flexes to fill the viewport between header and footer. Centered stack: big serif "Coming Soon" headline (120px desktop / 88 medium / 64 small / 48 tiny), 80×2 red rule, italic supporting line.
3. **Footer** (component instance).

Style classes: `coming-soon-section`, `coming-soon-inner`, `coming-soon-headline`, `coming-soon-rule`, `coming-soon-sub`. Page body element ID: `69f9fc9ff7331a2a5d377a63`. Page component ID: `69f9fc9ff7331a2a5d377a5e`. Replace this section with the full landing page when the campaign goes live.

### `/team` — Our Team

Sections in order:

1. **Header** (component instance — sits above intro, transparent over the dark intro).
2. **Intro** — dark editorial block: eyebrow "12 Divisions Nationwide", H1 "Our Team", lead paragraph (verbatim from the source doc), 80×2 red rule. Replaces the conventional dark-hero photo since this is a directory page.
3. **Card grid** — beige, three-column grid (2-col tablet, 1-col mobile) of 14 white cards. Foundation HQ is the first card and gets a permanent red top accent; the 13 divisions follow with a hover red top accent. Each card's anatomy: **eyebrow** = division name (the pre-dash chunk of the bold line in the source doc), **H3 title** = banner brands (post-dash chunk), **lighter line beneath title** = region/state list, **semi-bold contact name(s)**, **lighter muted address lines**. Foundation has no location line and no brand split. Shaw's/Star Market has no dash in source so the full name appears in both eyebrow and title. Last row has one orphan slot.
4. **Footer** (component instance).

Style classes: `team-intro`, `team-intro-inner`, `team-eyebrow`, `team-h1`, `team-lead`, `team-rule`, `team-grid-section`, `team-grid`, `team-card` (with `team-card-foundation` combo for the HQ card), `team-card-tag` (eyebrow), `team-card-head`, `team-card-name` (H3 title), `team-card-location` (lighter line under title), `team-card-meta`, `team-card-contacts`, `team-card-contact` (semi-bold 600), `team-card-address`, `team-card-address-line` (lighter muted).

Source content note: the source doc said "12 divisions" but listed 13 division entries + 1 foundation. User chose to keep "12" in the intro copy verbatim. A typo "sepcific" in the doc was corrected to "specific" per user direction. The NORCAL address had a missing space between street and city in the source — fixed.

### `/local-orgs` — Local Orgs (find a local org to donate to, Mapbox map)

Page ID: `6a10639cbc97f7f759ea9e34`. Body element ID: `6a10639cbc97f7f759ea9e3d`. Slug `/local-orgs`. Static page (not a CMS template — the auto-generated CMS template lives separately at `/local-orgs-collection`, page `6a106587675a08c5fe3becc7`).

Sections in order:

1. **Header** (component instance, transparent over the photo hero).
2. **Hero** — **full-bleed photo** (kid-in-sprinkler, asset `FeedThis_7150839_V2.jpg`). H1 "Give where you live." + lead, anchored **bottom-right** on desktop, **left + full-width** below desktop. No eyebrow / no red rule (photo hero). See the combo-class stack note below.
3. **Map section** (`.localorgs-map-section` > `.localorgs-map-inner`) — eyebrow-less H2 "Find orgs near you" + lead, then the **Mapbox map embed** (an HTML Embed; see "Local Orgs Mapbox map" under Webflow MCP patterns). Beige (body) bg, brand 160/112/80 + 32/24/20 padding.
4. **National orgs** (`.natorgs-section`, dark) — eyebrow "National partners", H2 "Orgs local to everyone", then a Collection List of `Is National = true` orgs as minimal cards (name + "Visit website →"). Cards: `.natorgs-grid` (3/2/1 col) > `.natorg-card` (white Div) > `.natorg-name` (H3, bound to Name) + `.natorg-cta` (link bound to Website, `target=_blank`). Card is a Div (not a Link Block) so only the CTA is clickable — fine for the brief.
5. **Footer** (component instance).

**Hero combo-class stack (important — works around the `update_style → main` bug, see Gotchas):** the hero `<section class="localorgs-hero">` carries three stacked combo classes, all created via `create_style` (the only reliable way to write `main`):
- `lo-hero-photo` — photo background + left-fade overlay on desktop / bottom-fade overlay on tablet+mobile, `min-height` 88/80/70vh, `display:flex; flex-direction:column; justify-content:flex-end` (anchors content to the bottom), `padding-bottom`.
- `lo-hero-pos` — background-position only: `50% 0%` desktop (top-anchored so overflow crops the bottom), `30% 50%` tablet/mobile (frames the kid). **Two-value positions only** — single `center` gets silently dropped.
- `localorgs-hero-inner` also carries `lo-hero-inner-fluid` (`width:100%`) so the inner is fluid up to its `max-width:1200px` instead of a rigid `width:1200px` — otherwise the right-aligned text overflows off-screen between 992–1264px.
- Below desktop the inner is forced `width:100%; max-width:100%; align-items:flex-start` (left) at medium/small so it never overflows and reads left-aligned.

**Map embed = `local-orgs-map-embed.html`** in project root (source of truth). It's a self-contained HTML Embed (Mapbox GL JS via CDN, all CSS + JS inline, public token + style URL baked into the CONFIG block at top). Paste the whole file into the page's single HTML Embed when it changes. The embed is purely the interactive widget — **container/spacing lives in the Webflow `.localorgs-map-section`**, not the embed (`.lo-map-shell` is just `display:block`).

Style classes new to this page: `localorgs-hero` (+combos `lo-hero-photo`, `lo-hero-pos`), `localorgs-hero-inner` (+combo `lo-hero-inner-fluid`), `localorgs-h1`, `localorgs-lead`, `localorgs-map-section`, `localorgs-map-inner`, `localorgs-map-h2`, `localorgs-map-lead`, `natorgs-section`, `natorgs-inner`, `natorgs-eyebrow`, `natorgs-h2`, `natorgs-grid-mount`, `natorgs-grid`, `natorg-card`, `natorg-name`, `natorg-cta`. Plus the embed-internal `lo-*` classes (scoped inside the embed). The `localorgs-eyebrow`/`localorgs-rule` classes are now orphaned (removed from the hero when the photo was added).

### `/about` — About Nourishing Neighbors (overview, "for posterity")

Page ID: `6a3956fe11df7428a0b5ed70`. Body element ID: `6a3956fe11df7428a0b5ed76`. Slug `/about`. Static page. Short editorial "who we are" overview of the Albertsons Companies Foundation / Nourishing Neighbors program (the grant/RFP/eligibility/exclusions admin content from the source ACF page was deliberately left off — wrong audience + tone). Plan source: `about-nourishing-neighbors-plan.md` in project root.

Sections in order:

1. **Header** (component instance, transparent over the photo hero).
2. **Hero** (`.about-hero`) — **full-bleed photo** (asset `FeedThis_Nourishing-Neighbors-833_V2.jpg`, golden-hour kids playing). H1 + lead **anchored top-left** (`justify-content: flex-start`) so the kids stay visible below; overlay is a top-down dark gradient (`linear-gradient(to bottom, …)`) baked into `background-image` with the CDN URL. White eyebrow "Albertsons Companies Foundation" (white, not muted-black, since it sits on the dark overlay). `min-height` 88/80/72vh.
3. **The Mission** (`.about-mission`, beige) — centered 900px editorial: grey eyebrow, H2 "Fighting food insecurity, for good.", body paragraphs (the NN overview), a **red border-left pull-quote** ("We are at our best when we are stewards of our communities."). The drop cap was removed per feedback — `.about-dropcap` is now neutralized (float none / inherit) so the leading "A" reads as normal body text.
4. **By the Numbers** (`.about-stats`, dark) — centered eyebrow "Our Impact" + 3-up stat grid: `$300M+` (Raised & donated) / `1B+` (Meals donated) / `2014` (Fighting hunger since), each big white Caslon numeral over a 40×2 red rule + muted-white label. (Eyebrow was trimmed from "Our Impact Since 2014" so the `2014` stat isn't redundant; the `2014` label was made braggier per feedback. Only two hard numbers exist in the source — swap `2014` for a real 3rd metric if one surfaces, e.g. # of communities/states/disaster responses, and put "Since 2014" back in the title.)
5. **What We Do** (`.about-pillars`, beige) — grey eyebrow, H2 "More than the next meal.", lead, then a **3-column pillar grid** (`feed today · build tomorrow · end hunger for good`), each with a hairline top rule + H3 + paragraph. The **third pillar's rule is red** (`about-pillar-rule-red` combo on `about-pillar-rule`) to draw the eye to "End hunger for good"; the first two stay grey. Programs (breakfasts, holiday dinners, school pantries, disaster relief, SNAP/WIC, local partners) are folded into the pillar copy. **This replaced an earlier numbered 01–04 row layout** that read too small + too red; the old `about-do*` classes are now orphaned.
6. **Closing callout** (`.about-closing`, dark) — centered italic callout "Nourishing neighbors, nourishing the American Dream." + red `.cta` button "Visit Nourishing Neighbors" → `https://www.nourishingneighbors.com` (new tab). CTA = base `.cta` + `.about-closing-cta` combo (`display: inline-flex` so it centers).
7. **Footer** (component instance).

Style classes new to this page (`about-*`): `about-hero`, `about-hero-inner`, `about-hero-eyebrow`, `about-h1`, `about-hero-lead`, `about-mission`, `about-mission-inner`, `about-eyebrow-red` (now grey despite the name), `about-h2`, `about-body`, `about-dropcap` (neutralized), `about-pullquote`, `about-stats`, `about-stats-inner`, `about-stats-eyebrow`, `about-stats-grid`, `about-stat`, `about-stat-num`, `about-stat-rule`, `about-stat-label`, `about-pillars`, `about-pillars-inner`, `about-pillars-eyebrow`, `about-pillars-h2`, `about-pillars-lead`, `about-pillars-grid`, `about-pillar`, `about-pillar-rule` (+combo `about-pillar-rule-red`), `about-pillar-title`, `about-pillar-desc`, `about-closing`, `about-closing-inner`, `about-closing-callout`, `about-closing-cta`. Orphaned (from removed numbered section): `about-do`, `about-do-*`, plus unused `about-body-first`.

**Nav links added (shared components — affect every page):** Footer nav is now Team · **About** · Privacy · Terms (new `footer-nav-link` + `footer-nav-sep` inserted after Team). Header **mobile drawer** got an About `drawer-link` after Team. Per request, About was NOT added to the desktop header nav.

---

## Components

### `Header`

- Component ID: `926132f8-714b-1be3-e6ef-fbb3eecae1d8`
- Sticky top header with transparent-by-default styling, solid black on scroll, and slide-out mobile drawer.
- Wordmark "Nourish the American Dream" at left (links to `/`), nav links "For Partners" (→ Partners page) and **"Local Orgs"** (→ `/local-orgs`), and a compact red `.cta cta-header` CTA ("Sign up") at right. The Local Orgs link exists in both the desktop nav (`.header-nav-link`) and the mobile drawer (`.drawer-link`). Adding it via MCP: insert a class-less `<a>` next to the existing link, then `set_style` the existing class + `set_link` to the page.
- ≤991px breakpoint: inline nav cluster hides, hamburger appears. Tapping hamburger slides a 75%-width (max 480px) black drawer in from the right, dims a backdrop, and morphs the hamburger lines into an X.
- Style classes: `site-header`, `header-inner`, `header-wordmark`, `header-nav-desktop`, `header-nav-link`, `header-hamburger`, `hamburger-line` (+ `line-top`/`line-mid`/`line-bot` combos), `header-backdrop`, `header-drawer`, `drawer-inner`, `drawer-link`.
- **Site-wide JS lives in Site Settings → Custom Code → Footer Code. Source of truth: `site-footer-code.html` in project root** — edit there, then re-paste the entire block into Webflow and publish. The Footer Code bundles: GTM noscript; header scroll solidify (toggles `.is-solid` past 80px) + hide-on-down/show-on-up (`.is-hidden`); hamburger toggle (`pointerup` for mobile reliability), backdrop tap-to-close, Esc-to-close, auto-close on drawer link tap (drawer morph uses **inline styles**); the **For Partners dropdown** open/close JS; the **dynamic CTA per page** (on non-partner pages it rewrites the header + drawer `.cta` to *Donate → PayPal*; partner pages keep *Sign up → MS Forms*); and the footer logo-bar marquee.
- **GOTCHA — the scroll solidify/hide CSS must live in custom code, not the Designer stylesheet.** The JS toggles `.is-solid` / `.is-hidden` classes that are *never applied to an element in the Designer* (only added at runtime), so Webflow's **"Clean up Styles" prunes them from the published CSS** and the header silently stops solidifying. Fix: keep the class-toggling JS, but define `.site-header.is-solid { background-color: var(--_colors---black); }` and `.site-header.is-hidden { transform: translateY(-100%); }` in custom code — custom-code CSS is never pruned. (Source of truth: now folded into the site-wide Footer Code, `site-footer-code.html`. The old `header-scroll-fix.html` is **deprecated** → `DEPR__header-scroll-fix.html`; don't edit or paste it.) The bug was invisible for ages because every other page opens on a dark hero where a transparent header looks fine — only the light beige section under the `/local-orgs` header exposed it.
- **CTA per page (wired via Footer Code JS, not component props):** the header/drawer CTA is swapped at runtime by the dynamic-CTA block in `site-footer-code.html`. Partner pages (`/partners`, `/partners/*`, `/partner-toolkit`, `/partner-toolkit/*`) show **Sign up → MS Forms**; all other pages show **Donate → PayPal** (`hosted_button_id=X24U5X5TUVPR4`). This replaced the earlier (never-wired) plan to use `CTA Label`/`CTA URL` component props.

### `Footer`

- Component ID: `eb6c9e66-56dc-a1e2-618f-9964ed484be7`
- Beige background. The wordmark has been removed by the user. Stack from top:
  1. Utility nav row: Team · Privacy Policy · Terms of Service in muted eyebrow style
  2. Italic press contact paragraph with red mailto link to the Praytell agency
  3. 80px × 2px red accent divider rule
  4. Nourishing Neighbors / Albertsons Companies co-brand logo (centered)
  5. Copyright + general contact email
- Logo asset ID: `6a037cf6f59644e629ba0320` (Nourishing Neighbors co-brand SVG, alt: "Nourishing Neighbors, an Albertsons Companies Foundation program"). Rendered at 180px wide desktop / 140px mobile.
- Footer nav links: Team → `/team`, Privacy → `https://www.nourishingneighbors.com/privacy` (new tab), Terms → `https://www.nourishingneighbors.com/terms` (new tab).
- Press contact: `albertsonsfoundation@praytellagency.com` (Praytell agency, opens in new tab). The paragraph above it gives the press intent in italic muted body type.
- Sample general email: `info@albertsonscompaniesfoundation.org` (placeholder — swap when the real foundation contact is known).
- Insert via `de_component_tool > insert_component_instance` at the bottom of any page (`append` into the page body).
- **Emphasis-link pattern:** `.footer-email` is the red underlined mailto styling. Reuse it for any new email/emphasis link in the footer (or globally if needed). Avoid setting "All Links" globally red — header/drawer/nav links across the site are intentionally white or muted black; a global rule would clobber them.
- Style classes: `footer-section`, `footer-container`, `footer-brand` (still present but content removed by user — could be deleted later), `footer-logo`, `footer-rule`, `footer-meta`, `footer-copyright`, `footer-contact`, `footer-email`, `footer-press`, `footer-nav`, `footer-nav-link`, `footer-nav-sep`.

### `Toolkit Item`

- Component ID: `b8bfd97a-035b-e5d8-f9cb-119920faa35e`
- A polymorphic card component used inside Collection Lists on `/partners-toolkit`. Holds **all five card variants** stacked inside its canvas — only one is visible per instance, determined by user-set boolean visibility props.
- Root element: a single `.toolkit-item` div with the `data-type` attribute bound to the `type` string prop. JS reads this attribute for brand-color swatch styling (bg color, text-on-dark, border).
- Five card variants inside:
  - **brand-color** card — `.ptoolkit-card.ptoolkit-card-color` — header (title + description) + swatch zone (hex value displayed on a colored background) + circular copy action
  - **brand-font** card — `.ptoolkit-card.ptoolkit-card-font` — header (title + description) + specimen zone (big "Aa" on dark) + external-link action (`target=_blank`)
  - **social-image** card — `.ptoolkit-card.ptoolkit-card-image` — title + Image element (bound to image prop) + two side-by-side action buttons: copy URL (`.action-secondary` combo, shifted left to right:64) and download (default position right:18)
  - **social-copywriting** card — `.ptoolkit-card.ptoolkit-card-copy` — header (meta label + title) + RichText element (bound to richText prop, see Gotchas) + preview action (`.action-secondary` combo, shifted left) and copy action (default right)
  - **canva-template** card — `.ptoolkit-card.ptoolkit-card-canva` — header (title + description) + thumbnail Image (bound to canva-template--thumbnail) + single external-link action (`target=_blank`, opens Canva edit URL)
- Each card variant has its own SVG icon inside the action button (Lucide-style: Copy, External-link, Eye, Download).
- **Props** (18 CMS-bindable + 5 visibility booleans the user added in the Designer):
  - `name` (string) — for brand-color / brand-font / canva-template card titles (bound to CMS Name field)
  - `type` (string) — discriminator; bound to CMS Type field; appears as `data-type` attribute on root
  - `brand-color--description`, `brand-color--hex` (strings); `brand-color--text-on-dark`, `brand-color--has-swatch-border` (booleans)
  - `brand-font--description`, `brand-font--specimen` (strings); `brand-font--external-url` (link)
  - `social-image--image` (image); `social-image--title` (string)
  - `social-copywriting--meta`, `social-copywriting--title` (strings); `social-copywriting--body` (richText — see Gotchas below)
  - `canva-template--description` (string); `canva-template--external-url` (link); `canva-template--thumbnail` (image)
  - 5 user-added boolean **visibility props** (one per card variant: `show-brand-color`, `show-brand-font`, `show-social-image`, `show-social-copywriting`, `show-canva-template`). Bound to the five card variants' Visibility settings natively in Designer.
- **The component renders the right variant via Webflow's native Visibility setting** on each card, bound to a boolean prop. Comparison binding (`type === "brand-color"`) works in the Designer UI but isn't API-exposed and reads back as `sourceType: "conditional"`. The boolean-per-variant pattern is the architecture in use. Each CMS item sets exactly one boolean to true.
- **Component canvas vs page canvas:** any element edits inside the Toolkit Item must be done while the component canvas is open (`de_component_tool.open_canvas` with `component_id`). Editing instance props on the page requires switching back (`open_canvas` with `page_id`). Targeting the wrong canvas yields "Element not found" errors.
- **CMS bindings on existing instance props** are set via `de_component_tool.set_component_instance_prop_values` with `type: "bindable", binding_source_type: "cms", binding_collection_id, binding_field_id`. **But: newly-created component props silently reject bindings via API** (returns `Prop values updated` while `hasOverride` stays `false`). User must bind those in Designer the first time. See "Hand off to the user" in the Webflow MCP working patterns section.

---

## CMS Collections

### `Toolkit Items` — drives all carousels on `/partners-toolkit`

- Collection ID: `6a15e1bd3d454ad5c0646180`. Slug: `toolkit-items`. Singular: "Toolkit Item".
- Schema pattern: each field that's specific to a card type is **prefixed with the type name + double dash** so it's obvious which variant uses it. Example: `social-image--title`, `brand-color--hex`. Common fields (Name, Type, Group, Order) are unprefixed.
- **Type field** (Option): single-select discriminator. Values: `brand-color`, `brand-font`, `social-image`, `social-copywriting`, `canva-template`. The Toolkit Item component uses this to drive the per-CMS-item boolean visibility flags on each instance.
- **Group field** (Option): determines which carousel an item appears in. Values: `brand-kit`, `social-images`, `social-copywriting`, `email-templates`, `website-copy`, `key-messages`, `canva-templates`. Each Collection List on the page is filtered to one Group.
- **Order field** (Number): manual sort within a Group.
- **Type-prefixed fields:**
  - `brand-color--description` (PlainText), `brand-color--hex` (PlainText — stores `"#F20C0C"` etc.), `brand-color--text-on-dark` (Switch), `brand-color--has-swatch-border` (Switch — toggle ON for the white swatch so it has a subtle border against the white card)
  - `brand-font--description` (PlainText), `brand-font--specimen` (PlainText), `brand-font--external-url` (Link)
  - `social-image--image` (Image), `social-image--title` (PlainText)
  - `social-copywriting--meta`, `social-copywriting--title` (PlainText); `social-copywriting--body` (**RichText**, slug `social-copywriting--body-2` — Webflow reserved the original `social-copywriting--body` slug after the field was deleted + recreated; display name unchanged)
  - `canva-template--description` (PlainText), `canva-template--external-url` (Link), `canva-template--thumbnail` (Image)
- **Group → item membership** (Type in parens shows which variant renders):
  - `brand-kit` (5): White, Beige, Red, Black (brand-color) + Libre Caslon Text (brand-font)
  - `social-images` (6): Social Image 1–6 (social-image)
  - `social-copywriting` (4): Post 01-04 — Week Before / Launch / Midway / Final Push (social-copywriting). Meta = stage + date; title = post summary; body = caption text
  - `email-templates` (3): Email 01-03 — Launch / Midway / Final Push (social-copywriting variant — reuses the copywriting card layout). Meta = email purpose + date; title = email subject line; body = email body excluding the subject paragraph
  - `website-copy` (2): Our Declaration, Join the Revolution (social-copywriting variant)
  - `key-messages` (1): Campaign Overview (social-copywriting variant)
  - `canva-templates` (4): Email Banners, Flyer, Logo Lockup, Website Banner (canva-template). Thumbnails NOT yet uploaded — user adds Canva screenshots as Image asset uploads.
- **Hex values for the brand colors (computed from the existing site Color variables):**
  - White: `#FFFFFF` (text-on-dark off, has-swatch-border ON)
  - Beige: `#EAE7E3` (HSL `34.29° 14.29% 90.39%`; text-on-dark off)
  - Red: `#F20C0C` (HSL `0° 90.55% 49.80%`; text-on-dark ON)
  - Black: `#000000` (text-on-dark ON)
- **Collection Lists on the page** (7 total, one per carousel):
  - Each list lives directly inside its subsection's `.ptoolkit-carousel` container. The CMSCollection (DynamoWrapper) **is the carousel container** — apply `.ptoolkit-carousel` to it directly rather than nesting it inside an outer wrapper div (see Gotchas).
  - DynamoList gets `.swiper-wrapper`; DynamoItem template gets `.swiper-slide`. Swiper finds these classes regardless of the DynamoWrapper/List nesting.
  - Each list's **Source** is filtered to its Group (`Filter` mode, not "Selected items"). User sets this in Designer because the API doesn't expose Collection List filter settings.
  - Inside each item template: a single **Toolkit Item component instance** with all 18 CMS-bindable props + 5 visibility booleans bound. User pattern: bind props in Designer (see "Hand off to the user" — API silently fails on newly-created props).

### `Local Orgs` — drives the map + national-orgs list on `/local-orgs`

- Collection ID: `6a106587675a08c5fe3bec92`. Slug: `local-orgs-collection`. Singular: "Local Org". ~146 items (135 Local + 11 National).
- Fields: `name` (PlainText), `address` (PlainText), `latitude` / `longitude` (PlainText, required — geocoded from address; see the map pattern's bulk-import recipe), `website` (Link, required), `logo` (Image, optional), `state` (Option — **actual slug is `state-2`**, see below), `is-national` (Switch — true = a National org, excluded from the map, shown in the National section), `slug`.
- **State field**: Option with all 50 US states **+ DC**, alphabetical. Its slug is `state-2` (not `state`) because the original field was deleted + recreated to bulk-add the abbreviations, and Webflow reserved the old slug — so item `fieldData` must use the key `state-2`. Each item stores the option **ID**, not the abbreviation. Adding more options later = delete + recreate again (the API can't append to an Option field's choices), which breaks any Designer binding to it (rebind after).
- The map's state dropdown is **derived from the data at runtime** (only states that actually have Local orgs appear), so unused options don't clutter it.

- Site ID: `69f9fc9ef7331a2a5d377a3c`
- Page `/partners` (recruitment): component `69fa0ed9807aa284edcf8d25`, body `69fa0ed9807aa284edcf8d2b`
- Page `/partners-toolkit` (working toolkit): component `6a1470d86b70d174826a7b1c`, body `6a1470d86b70d174826a7b28`. Page Settings → Custom Code (Before `</body>`) holds the toolkit script — source of truth in `partners-toolkit-script.html` in project root.
- Page `/team`: component `6a037240237d2980611a8733`, body `6a037240237d2980611a8739`
- Page `/local-orgs`: page `6a10639cbc97f7f759ea9e34`, body `6a10639cbc97f7f759ea9e3d`. The Mapbox map is a single HTML Embed — source of truth `local-orgs-map-embed.html` in project root (public token + style URL baked in). Hero uses combo-class stack (`lo-hero-photo`, `lo-hero-pos`, `lo-hero-inner-fluid`) to work around the `update_style → main` bug.
- Page `/about` (NN overview): page `6a3956fe11df7428a0b5ed70`, body `6a3956fe11df7428a0b5ed76`. Static, `about-*` classes. Plan: `about-nourishing-neighbors-plan.md`. About link added to Footer nav + Header mobile drawer (shared components).
- Header component: `926132f8-714b-1be3-e6ef-fbb3eecae1d8`
- Footer component: `eb6c9e66-56dc-a1e2-618f-9964ed484be7`
- Toolkit Item component: `b8bfd97a-035b-e5d8-f9cb-119920faa35e`
- Toolkit Items CMS collection: `6a15e1bd3d454ad5c0646180`
- Local Orgs CMS collection: `6a106587675a08c5fe3bec92` (State field slug is `state-2`)
- Project-root source-of-truth files for pasted custom code: `partners-toolkit-script.html`, `local-orgs-map-embed.html` (the map widget), `site-footer-code.html` (**the entire Site Settings → Custom Code → Footer Code** — GTM noscript, header scroll/drawer CSS+JS, For Partners dropdown JS, dynamic CTA swap, footer logo-bar marquee), `home-footer-code.html` (Home **page** custom code — hero keyframes + PSA video JS; site-scope ≠ this). **Deprecated:** `header-scroll-fix.html` → `DEPR__header-scroll-fix.html` (folded into `site-footer-code.html`).
- Asset folders: `Feed This Draft Images` (`6a15daab9c32027d0320353e`), `Partner Logos` (`6a14919161f74c25a60da1b8`). Plus loose assets in root.
- Site Settings → Custom Code → Footer Code contains the Header's scroll + drawer JS, the For Partners dropdown JS, and the dynamic CTA (Donate/Sign up) swap. **Source of truth: `site-footer-code.html`** — edit there, re-paste the whole block, publish. **Don't overwrite it** without preserving everything.
- `/partners-toolkit` has its own substantial Page Settings → Custom Code (the toolkit script). Source of truth: `partners-toolkit-script.html` in project root. When the script changes, update that file first, user re-pastes into Webflow.

Whenever a new page starts, do a discovery pass first: list existing styles, variables, components, and assets so we reuse what's already there.
