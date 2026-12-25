# 50-Topic CSS Course Verification Report

## Summary

- Total topics: 50
- PASS: 50
- PARTIAL: 0
- FAIL: 0
- NOT APPLICABLE: 0
- PASS + PARTIAL + FAIL + NOT APPLICABLE = 50

## Detailed Verification

| # | Topic | Status | File | Line(s) | Selector / Rule | Course Lesson | Verification Evidence |
|---|---|---|---|---|---|---|---|
| 1 | Your first rule | PASS | style.css | 15-29, 55-70 | `body`, `h1`, `h2` | Module 1, Topic 1 | Rules contain selectors, properties, and values that affect page elements. |
| 2 | Connecting CSS to a page | PASS | index.html, courses.html, contact.html | Head links | `<link rel="stylesheet" href="style.css">` | Module 1, Topic 2 | All three pages link the shared stylesheet; live CSS returns HTTP 200. |
| 3 | Element, class, and id selectors | PASS | style.css | 15, 107, 197 | `body`, `.career-card`, `#career-interests` | Module 1, Topic 3 | Element, class, and id selectors each affect real elements. |
| 4 | Comments | PASS | style.css | 1, 76, 97, 137, 293 | `/* ===== ... ===== */` | Module 1, Topic 4 | Section comments organize the stylesheet and are ignored by the browser. |
| 5 | The cascade | PASS | style.css | 15-29, 55-70, 305-306 | `body`, `h1`, `header h1` | Module 1, Topic 5 | Body font inherits and the more specific heading rule controls the heading. |
| 6 | Colour names | PASS | style.css | 39-42, 58 | `header`, `h1` | Module 2, Topic 6 | Named colors `white` and `linear-gradient` results are used in real elements. |
| 7 | HEX colours | PASS | style.css | 2-9, 39 | `:root`, `header` | Module 2, Topic 7 | Multiple `#RRGGBB` values define the palette and gradient. |
| 8 | RGB colours | PASS | style.css | 9, 171 | `:root`, `.menu a` | Module 2, Topic 8 | RGB text values are declared for the page and navigation. |
| 9 | HSL colours | PASS | style.css | 2-3 | `:root --brand`, `--brand-dark` | Module 2, Topic 9 | Brand variables use `hsl(hue, saturation%, lightness%)`. |
| 10 | Transparency | PASS | style.css | 52, 309-312 | `header::before`, `header h2` | Module 2, Topic 10 | RGBA creates see-through background and text colors. |
| 11 | Gradients | PASS | style.css | 31-42 | `header` | Module 2, Topic 11 | The real header uses a 135-degree linear gradient. |
| 12 | Content: width and height | PASS | style.css | 15-18, 116-123 | `body`, `.cloud-image` | Module 3, Topic 12 | The page width and fixed image-frame height affect actual layout. |
| 13 | Padding: space inside | PASS | style.css | 31-39, 98-104 | `header`, `main` | Module 3, Topic 13 | Padding creates internal space around real header and main content. |
| 14 | Borders | PASS | style.css | 31-39, 107-114 | `header`, `.career-card` | Module 3, Topic 14 | Solid borders and rounded corners are visible on real boxes. |
| 15 | Margin: space outside | PASS | style.css | 15-18, 55-70 | `body`, headings | Module 3, Topic 15 | Margins center the page and separate heading/content space. |
| 16 | Width, height, min and max | PASS | style.css | 116-119, 357-363 | `.cloud-image`, `main`, `p` | Module 3, Topic 16 | Width, height, max-width, min(), and max-width/calc() limit real content. |
| 17 | box-sizing | PASS | style.css | 11-13 | `*` | Module 3, Topic 17 | Border-box sizing is applied to every page element. |
| 18 | The box model, together | PASS | style.css | 31-42, 98-114 | `header`, `main`, `.career-card` | Module 3, Topic 18 | Real boxes combine content, padding, border, and margin. |
| 19 | Fonts: family, size, and weight | PASS | style.css | 15-29, 55-70 | `body`, `h1`, `h2` | Module 4, Topic 19 | Arial fallback, rem/px sizes, and 800/700 weights are active. |
| 20 | Line-height and letter-spacing | PASS | style.css | 55-70, 309-312 | `h1`, `h2`, `header h2` | Module 4, Topic 20 | Heading line-height and 0.08em header-subtitle letter-spacing are applied. |
| 21 | Alignment and decoration | PASS | style.css | 31-42, 55-62, 286-290 | `header`, `h1`, `footer` | Module 4, Topic 21 | Header/footer text aligns, h2 transforms, and h1 is underlined. |
| 22 | Styling links | PASS | style.css | 77-85, 168-178 | `a`, `a:hover`, `a:focus-visible` | Module 4, Topic 22 | Links remove default underlines and show hover/focus underlines. |
| 23 | Styling lists | PASS | style.css | 87-95, 150-165, 184-199 | `.menu`, `.career-list` | Module 4, Topic 23 | Navigation markers are removed; career list uses square markers. |
| 24 | Styling tables | PASS | style.css | 214-237 | `.table-wrap`, `table`, `th`, `td`, `tr:nth-child(even)` | Module 4, Topic 24 | The real courses table collapses borders, pads cells, and stripes rows. |
| 25 | display: block, inline and none | PASS | style.css | 252-266, 168-173, 444-446 | `label`, `.menu a`, `header::before` | Module 5, Topic 25 | Labels are block, links are inline-block, and the mobile decorative dot is display:none. |
| 26 | overflow | PASS | style.css | 116-123, 214-217 | `.cloud-image`, `.table-wrap` | Module 5, Topic 26 | The image clips and the courses table scrolls horizontally when needed. |
| 27 | Positioning | PASS | style.css | 31-34, 44-52, 138-142 | `header`, `header::before`, `nav` | Module 5, Topic 27 | Relative, absolute, and sticky positioning affect real elements. |
| 28 | z-index | PASS | style.css | 138-142 | `nav` | Module 5, Topic 28 | Sticky nav has z-index 10 and is positioned. |
| 29 | Flexbox: the container | PASS | style.css | 150-158 | `.menu` | Module 6, Topic 29 | The real navigation menu uses flex, gap, justification, and alignment. |
| 30 | Flexbox: the items | PASS | style.css | 160-165, 168-173 | `.menu li`, `.menu a` | Module 6, Topic 30 | Menu items and the last item receive flex-layout item styles. |
| 31 | Grid: columns and rows | PASS | style.css | 19-23, 184-207, 390-397 | `body`, `.career-list`, `.course-grid` | Module 6, Topic 31 | Real page, career, and course grids use template columns and gaps. |
| 32 | Grid areas and placement | PASS | style.css | 19-23, 31-32, 98-99, 138-139, 286-287 | `body` grid areas and grid-area rules | Module 6, Topic 32 | Header, nav, main, and footer use named grid areas. |
| 33 | CSS units | PASS | style.css | 15-18, 55-60, 72-73, 429-430 | `px`, `%`, `rem`, `vw` | Module 7, Topic 33 | Pixel, percentage, rem, viewport-width, and 100% values are used. |
| 34 | Media queries | PASS | style.css | 400-459, 461-469 | `@media (max-width: 600px)`, reduced motion | Module 7, Topic 34 | Phone and motion-preference rules activate in the live browser. |
| 35 | Responsive images | PASS | style.css | 126-134 | `img`, `.cloud-image img` | Module 7, Topic 35 | Images have max-width:100%, height:auto, and cropped object-fit behavior. |
| 36 | Mobile-first layouts | PASS | style.css | 184-207, 390-397 | `.career-list`, `.course-grid`, min-width query | Module 7, Topic 36 | Stacked base grids become two columns on 700px+ screens. |
| 37 | Pseudo-classes | PASS | style.css | 82-85, 197-198, 235-236, 269-272 | `:hover`, `:focus-visible`, `:first-child`, `:nth-child(even)` | Module 8, Topic 37 | States and positions affect links, first career item, and even table rows. |
| 38 | Pseudo-elements | PASS | style.css | 44-52, 338-350 | `::before`, `::after`, `::first-letter` | Module 8, Topic 38 | Header dot, current-link dot, and footer first-letter are generated. |
| 39 | Transforms | PASS | style.css | 323-335 | `.menu a:hover`, `.career-card:hover`, `.course-grid section:hover` | Module 8, Topic 39 | Hover rules translate cards and links vertically. |
| 40 | Transitions | PASS | style.css | 315-320 | transition rule | Module 8, Topic 40 | Color, background, and transform changes animate over 0.3 seconds. |
| 41 | Animations with @keyframes | PASS | style.css | 294-306, 461-469 | `@keyframes rise`, `header h1`, reduced-motion media query | Module 8, Topic 41 | Heading fades/rises and animation disables for reduced motion. |
| 42 | Custom properties | PASS | style.css | 2-9, 25, 68 | `:root`, `var(--brand)`, `var(--brand-dark)` | Module 9, Topic 42 | Shared palette variables drive multiple real declarations. |
| 43 | calc, min, max, and clamp | PASS | style.css | 16, 357-363, 429-430 | `min()`, `calc()`, `clamp()` | Module 9, Topic 43 | Page width, main width, paragraph width, and heading size adapt. |
| 44 | Specificity | PASS | style.css | 197-198 | `#career-interests li:first-child` | Module 9, Topic 44 | ID plus element and pseudo-class scores higher than general list rules. |
| 45 | Cascade layers | PASS | style.css | 366-376 | `@layer base, components, theme` | Module 9, Topic 45 | Base and theme layers control footer paragraph color. |
| 46 | Container queries | PASS | style.css | 353-355, 380-387 | `.career-list`, `@container (max-width: 400px)` | Module 9, Topic 46 | Career list adapts padding and item spacing from its container width. |
| 47 | Project: profile card | PASS | style.css, index.html | 107-114, 328-335 | `.career-card` | Module 10, Topic 47 | Career sections use the course card pattern: padding, border, radius, shadow, and hover. |
| 48 | Project: navigation bar | PASS | style.css, all HTML nav sections | 138-180 | `nav`, `.menu`, `.menu .current` | Module 10, Topic 48 | Shared navigation uses flex, spacing, current-state, sticky position, and mobile stacking. |
| 49 | Project: contact form | PASS | style.css, contact.html | 239-283 | `fieldset`, `label`, `input`, `textarea`, button rules | Module 10, Topic 49 | Existing form fields fill available width and show focus and submit/reset states. |
| 50 | Project: responsive webpage | PASS | style.css, all HTML files | 15-29, 390-459 | `body`, `main`, media queries | Module 10, Topic 50 | The shared mobile-first page layout adapts across the live pages. |

## Unsupported CSS Audit

No unsupported CSS declarations were identified. The complete stylesheet was checked against the 50 course lessons. Supported declarations include the course-taught properties in Modules 1-10, including box-shadow and HSL syntax demonstrated in the profile-card and course examples.

## Missing Topics

None.

## NOT APPLICABLE Topics

None.
