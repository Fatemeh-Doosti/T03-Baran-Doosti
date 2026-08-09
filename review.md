# T03-Baran-Doosti — grading

Graded against `../../reference-task/` using `../../grading/CHECKLIST.md`.

- **Commit graded:** `b43b923` (as submitted, before the fixes below were applied)
- **Files graded:** `index.html`, `style/style.css`, `style/font.css`

## Score: raw **86/100** + curve **+0** (raw ≥80) = **final 86 / 100** · Band: خوب (75+)

Raw breakdown: Design 50/60 · Code 36/40. Curve tiers (per `grading/CHECKLIST.md`):
raw `<50`→+20 · `50–69`→+15 · `70–79`→+10 · `≥80`→+0. Band is based on the **final**,
post-curve score.

> One of the strongest submissions so far. Fully Persian numerals with no Latin leakage,
> textbook BEM, a comprehensive token system (colors + spacing + type + radius + layout),
> perfectly bound labels, correctly hidden radios with a `:has()` selected state, and a
> CSS-pseudo-element select caret on the visual left. The two real defects are both
> asset-path bugs that silently break the webfont, plus a missing `:focus-visible` ring.

## Breakdown

### A. Design fidelity — 50/60
| # | Item | Score | Note |
|---|------|-------|------|
| A1 | RTL correctness | 8/8 | `lang="fa" dir="rtl"` (`index.html:2`); `direction: rtl` on body (`style.css:45`) right-aligns inputs natively; `<main>` (`index.html:46`) precedes `<aside>` (`index.html:241`) so in the row flex the form lands visually right and the summary left — same natural-DOM-order technique as the ref (`style.css:793`). |
| A2 | Persian digits + font features | 5/6 | Zero Latin digits anywhere in displayed text — prices `۴۵,۰۰۰`/`۸۰,۰۰۰`, grand total `۸,۴۵۰,۰۰۰`, durations `۱ تا ۳ روز` all correct. `font-feature-settings` was present but only `"ss01"` (`style.css:35`) — missing `ss02`, `ss03` and `calt` 0 vs ref `style.css:49`. |
| A3 | Vazirmatn font | 1/4 | The font **is** Vazirmatn and self-hosted — but it never loads. Two independent bugs: (a) every `@font-face` `src` pointed at `./assets/fonts/Vazirmatn-*.woff2`, resolving to `style/assets/fonts/` which does not exist — the real files are at `assest/fonts/Vazir/`; (b) `format(woff2)` was unquoted, which is invalid CSS and drops the whole `src` descriptor. `style.css:4` also `@import`ed a nonexistent `./fonts.css` (actual file is `font.css`). No `--font` var — the stack was hardcoded at 5 call sites. |
| A4 | Design tokens / colors | 7/8 | Primary `#CC312D` ✓ (`style.css:62`), grey `#f7f7f7` ✓, border `#ebebeb` ✓, full radius scale sm→pill ✓ (`style.css:104-110`) — plus spacing and type scales beyond what the ref has. Deductions: `--color-bg-page` was `#ffffff` not `#f2f2f2`, `#e6e6e6` border-2 absent, and `--color-text-main` is `#1a1814` vs ref `#151310`. |
| A5 | Responsive breakpoints | 9/12 | All three tiers do structurally the right thing but sit at shifted widths. Mobile single-column base ✓ (3/3). 2-col field rows arrive at `48em`/768px, not 560px, and shipping options stay stacked until 1024px (2/3). Two-col page grid **with a sticky sidebar** ✓ but at `64em`/1024px, not 992px (2/3). Wider 44rem sidebar ✓ but at `80em`/1280px, not 1200px (2/3). |
| A6 | Restyled native controls | 8/8 | `<select>` `appearance:none` + a pure-CSS rotated-border caret positioned on the visual left (`style.css:285-296`) ✓. Radios are genuinely `hidden` (`index.html:195,225`) with the selected state driven by `:has(input:checked)` on the card and the radio (`style.css:434,467`) ✓. |
| A7 | Component completeness | 10/10 | Recipient (name, phone) ✓; address (province + city selects, plaque, postal, textarea) ✓; **two genuinely distinct** shipping options with different prices (`۴۵,۰۰۰` / `۸۰,۰۰۰`), first preselected ✓; 3 product rows with qty controls ✓; totals with subtotal, shipping and grand total `۸,۴۵۰,۰۰۰` ✓; Zibal gateway notice with inline logo + CTA ✓. |
| A8 | Visual polish | 2/4 | Pill radii and card containers all driven by tokens ✓, but `:focus-visible` appeared **zero** times — and the reset does `outline: none` on `*` (`style.css:15`), so keyboard focus was entirely invisible. Only 5 `:hover` rules across the sheet. |

### B. Code structure — 36/40
| # | Item | Score | Note |
|---|------|-------|------|
| B1 | Pure HTML + CSS | 6/6 | Zero `<script>` tags. |
| B2 | BEM naming | 8/8 | Consistent and correct throughout — `checkout__shipping-card--active`, `checkout__grid--cols-2`, `checkout__btn--add-address`, `checkout__field--full`, `checkout__icon--plus`. No deep chains, no malformed separators. |
| B3 | CSS custom properties reused | 8/8 | ~40 `:root` tokens across colors, spacing, typography, radius and layout, and they are genuinely reused at call sites rather than decorative. |
| B4 | Mobile-first responsive | 4/5 | The three layout tiers are all `min-width` and mobile is the base ✓. Docked one point for mixing paradigms: six `max-width` queries also exist (`style.css:26-29` for html font-size, plus 640px/480px adjustment blocks), so the sheet is not purely mobile-first. |
| B5 | Grid/flex overflow guard | 2/4 | 4 occurrences of `min-width: 0`, correctly placed on `.checkout__main` and `.checkout__shipping-card` — but absent from `.checkout__field`, the select wrapper and the native input/select reset, which is where the ref concentrates them (`style.css:229,241,275`). |
| B6 | Semantic markup + labels | 6/6 | `<main>`, `<section>`, `<aside>` all present ✓. All 9 `<label for>` values map 1:1 onto 9 unique matching `id`s with no duplicates — cleanest label binding of any repo graded so far. No `<fieldset>`/`<legend>`, which the checklist Skip list explicitly does not penalize. |
| B7 | Icon reuse (DRY) | 2/3 | 6 inline `<svg>`, no `<symbol>`/`<use>` sprite. Mitigated: most icons are genuinely distinct and the select caret is pure CSS rather than a 7th SVG, so actual duplication is limited to the checkmark appearing twice. |

## Gaps found (fixed in the working tree)
1. `style/font.css` — every `@font-face src` pointed at a nonexistent directory (`./assets/fonts/` from `style/`; real path `../assest/fonts/Vazir/`) → repointed.
2. `style/font.css` — `format(woff2)` unquoted (invalid CSS, drops the `src`) → quoted to `format("woff2")`.
3. `style/font.css` — weight mapping was inverted at the light end (ExtraLight@100, Light@200, Thin@300) → corrected to Thin@100, ExtraLight@200, Light@300.
4. `style/style.css:4` — `@import url("./fonts.css")` referenced a file that does not exist → corrected to `./font.css`.
5. `style/style.css:35` — `font-feature-settings: "ss01"` only → completed to `"ss01" 1, "ss02" 1, "ss03" 1, "calt" 0`.
6. `style/style.css` — font stack hardcoded at 5 call sites → added a `--font` token and replaced all 5.
7. `style/style.css` — missing `:focus-visible` while the reset kills all outlines → added a global keyboard focus ring plus a `:has(input:focus-visible)` rule so the `hidden` shipping radios surface focus on their card.
8. `style/style.css` — `min-width: 0` missing where it matters most → added to `.checkout__field`, `.checkout__select-wrapper`, and the `input/select/textarea` reset (4 → 7).
9. `style/style.css` — `--color-bg-page` was `#ffffff` and unused; `#e6e6e6` absent → set page bg to `#f2f2f2`, applied it to `body`, added `--color-border-2`.
10. `style/style.css:128-129` — hardcoded `2rem` radius and `#ebebeb` border on the container → swapped to `var(--radius-xl)` / `var(--color-border)`.

**Not fixed / left as recommendations:**
- Breakpoints left at `48em/64em/80em` rather than retiered to the ref's `560/992/1200`. All three tiers already apply the correct behaviour (2-col rows → sticky two-col grid → wider sidebar); shifting them is a design-judgment call, not a defect, and would churn three large media blocks. Scored as-is in A5.
- The six `max-width` helper queries were left in place — the fluid `html` font-size ladder is a deliberate, coherent technique, not an accident.
- Icons left as inline `<svg>`; consolidating 6 mostly-distinct icons into a sprite is not worth the markup churn (B7 scored 2/3, not 0).
- The `assest/` folder typo was **not** renamed — it would break every image path in the markup for a cosmetic gain. The font CSS now points at the real folder name.

## Deviations of note (different but acceptable)
- Right-aligned inputs come from `direction: rtl` inheritance rather than an explicit
  `text-align: right`; same rendered result.
- Select caret is a rotated-border pseudo-element rather than an SVG/data-URI — cleaner
  than the reference, and one fewer asset.
- `rem`-based breakpoints (`48em`/`64em`/`80em`) instead of `px`.

## Status

All fixes above are applied and committed on branch `review/T03-Baran-Doosti-fixes`.
The score reflects the **as-submitted** code at commit `b43b923`; a re-grade after these
fixes would score higher on A2, A3, A4, A8 and B5.

**Note:** the webfont fix was verified by confirming the corrected relative paths resolve
to real files on disk (`assest/fonts/Vazir/Vazirmatn-*.woff2`), not by loading the page in
a browser — a visual check that Vazirmatn now renders is still recommended.
