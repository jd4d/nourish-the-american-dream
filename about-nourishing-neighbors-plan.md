# About Nourishing Neighbors — Page Plan

**Goal:** A short, editorial "who we are" page for people who land on the campaign site and wonder about Nourishing Neighbors / Albertsons Companies Foundation. More for posterity than conversion — but still design-studio quality.

**Decisions (locked):** slug `/about` · **full-bleed photo hero** · closing CTA → **NourishingNeighbors.com**

**Source content (verbatim facts to work from):**
- Albertsons Companies Foundation's Nourishing Neighbors program.
- Foundation framing: *"We are at our best when we are stewards of our communities."* / "committed to reducing food insecurity and lifting up the neighborhoods we serve."
- Priority triptych: feed our neighbors **today**, connect them to resources to feed themselves **tomorrow**, and **end hunger forever**.
- Fights food insecurity; ensures at-risk children, adults, seniors, and families have access to food.
- Initiatives: nutritious breakfasts for children, holiday dinners, school pantries.
- Since 2014: raised & donated **$300M+**, enabling **1 billion+ meals** donated, including to disaster-affected communities.
- Long-term solutions: connecting people to federal meal programs like **SNAP** and **WIC**.
- Aim: sustainable, lasting change in the fight against hunger.
- (Left off by design: eligibility / exclusions / how-to-apply / RFP mechanics — grant-applicant admin, wrong audience + tone for this overview.)

---

## Section rhythm (dark → light → dark → light → dark)

### 1. Header
Component instance (transparent over the dark hero).

### 2. Hero — full-bleed photo (LOCKED)
Full-bleed warm photo + dark overlay, content anchored bottom-left (reuse the `/local-orgs` combo-class stack pattern: `lo-hero-photo` / `lo-hero-pos` style approach, new `about-*` classes). Muted-black eyebrow is moot on a dark overlay → white eyebrow.
- Photo: reuse an existing warm campaign asset (girl-eating / FeedThis sprinkler kid / toolkit-hero kids running) OR curate new. Decide once Designer is connected and we can see the asset list.
- Eyebrow: `ALBERTSONS COMPANIES FOUNDATION`
- H1: **"About Nourishing Neighbors"**
- Lead: "A nationwide commitment to ending hunger — one neighbor, one meal, one community at a time."

### 3. The mission — beige editorial
The "richtext" heart of the page, set as a proper editorial block (drop-cap opener + 2–3 body paragraphs at ~880–940px centered, or a 2-column lead). Content = the NN overview paragraph, lightly broken for rhythm. Closes with a red-bordered pull-quote:
> *"Long-term solutions to hunger — not just the next meal, but a path beyond it."*

### 4. By the numbers — dark
Stat strip, big Caslon numerals (one red splash — labels or a divider rule). Three stats:
- **2014** — Year we began
- **$300M+** — Raised & donated
- **1B+** — Meals donated

### 5. What we do — beige
Section intro = the priority triptych as a lead-in line: **"Feed our neighbors today. Connect them to resources for tomorrow. End hunger forever."** Then the four initiatives as numbered editorial rows (01–04, red Caslon numerals, like `/partners` "Ways to Activate"):
1. **Breakfast for kids** — Nutritious breakfasts so children start the day ready to learn.
2. **Holiday dinners** — A full table for families during the holidays.
3. **School pantries** — Food where kids already are — at school.
4. **SNAP & WIC** — Connecting people to lasting federal support.

*(Optional, low-key:* a single muted "For organizations — explore grant opportunities →" line linking to NourishingNeighbors.com, to acknowledge the RFP audience without importing the admin content.)*

### 6. Closing callout — dark
Oversized italic "drop-the-mic" statement tying NN to the campaign mission, plus the CTA.
- Callout: *"Because the American Dream starts with a full plate."*
- CTA → **NourishingNeighbors.com** ("Learn more" / "Visit Nourishing Neighbors").

### 7. Footer
Component instance.

---

## Build notes
- Hardcoded editorial (not a literal CMS richtext field) for design control — matches `/team` and `/local-orgs` static pattern. The richtext-field idea was the minimum fallback; hardcoding gives a nicer result for a one-off page.
- Reuse existing styles/components wherever possible (CTA, eyebrow, dividers, stat patterns from `/partners`). New classes prefixed `about-*`.
- One font (Libre Caslon Text), no `font-family` declarations. Red reserved for CTA + one splash per image-free section; muted-black eyebrows on any photo section.
