# CSS Course Coverage Report

| COURSE TOPIC | IMPLEMENTATION STATUS | FILE | CSS SELECTOR | COURSE LESSON | VERIFICATION RESULT |
|---|---|---|---|---|---|
| Your first rule | IMPLEMENTED | style.css | body, h1, h2 | Module 1: CSS basics | Selector declarations load on all pages |
| Connecting CSS to a page | IMPLEMENTED | all HTML head sections | link rel="stylesheet" | Module 1: Connecting CSS to a page | CSS returns through GitHub Pages |
| Element, class, and id selectors | IMPLEMENTED | style.css, index.html | body, .career-card, #career-interests | Module 1: Selectors | Element, class, and id rules are used |
| Comments | IMPLEMENTED | style.css | /* ===== ... ===== */ | Module 1: Comments | Comment sections organize the stylesheet |
| The cascade | IMPLEMENTED | style.css | body, h1, header h1 | Module 1: The cascade | Inherited and later rules are demonstrated |
| Colour names | IMPLEMENTED | style.css | header, h1 | Module 2: Colour names | Named white and surface colors are used |
| HEX colours | IMPLEMENTED | style.css | :root, th | Module 2: HEX colours | Hex values control the palette |
| RGB colours | IMPLEMENTED | style.css | .menu a, .career-list | Module 2: RGB colours | RGB and RGBA values are used |
| HSL colours | IMPLEMENTED | style.css | :root | Module 2: HSL colours | Brand variables use HSL values |
| Transparency | IMPLEMENTED | style.css | header::before, header h2 | Module 2: Transparency | RGBA and readable opacity are used |
| Gradients | IMPLEMENTED | style.css | header | Module 2: Gradients | Linear gradient is applied to the header |
| Content width and height | IMPLEMENTED | style.css | body, .cloud-image | Module 3: Width and height | Page and image frame use widths and height |
| Padding | IMPLEMENTED | style.css | header, main, cards | Module 3: Padding | Internal spacing is demonstrated |
| Borders | IMPLEMENTED | style.css | header, main, cards | Module 3: Borders | Solid borders and radii are used |
| Margin | IMPLEMENTED | style.css | body, h1, cards | Module 3: Margin | Outer spacing is demonstrated |
| Min and max widths | IMPLEMENTED | style.css | body, main, p, .cloud-image | Module 3: Min and max | min(), max widths, and paddings are used |
| box-sizing | IMPLEMENTED | style.css | * | Module 3: box-sizing | Every element uses border-box sizing |
| The box model | IMPLEMENTED | style.css | header, main, career-card | Module 3: Box model | Padding, border, margin, and content are combined |
| Font family, size, and weight | IMPLEMENTED | style.css | body, h1, h2 | Module 4: Fonts | Arial fallback and heading weights are used |
| Line and letter spacing | IMPLEMENTED | style.css | body, h1, h2 | Module 4: Spacing | Line-height values improve readability |
| Alignment and decoration | IMPLEMENTED | style.css | header, footer, h2 | Module 4: Alignment | Text alignment and text transformation are used |
| Styling links | IMPLEMENTED | style.css | a, a:hover | Module 4: Styling links | Links have hover and focus feedback |
| Styling lists | IMPLEMENTED | style.css | .menu, .career-list | Module 4: Styling lists | Menu and career lists use list styles |
| Styling tables | IMPLEMENTED | style.css | table, th, td, tr:nth-child(even) | Module 4: Styling tables | Tables collapse borders and have padded, striped rows |
| display block, inline, and inline-block | IMPLEMENTED | style.css | header, .menu a | Module 5: display | Block and inline-block behavior is demonstrated |
| overflow | IMPLEMENTED | style.css | .table-wrap, .cloud-image | Module 5: overflow | Tables scroll horizontally and images clip safely |
| Positioning | IMPLEMENTED | style.css | header, header::before, nav | Module 5: Positioning | Relative, absolute, and sticky positioning are used |
| z-index | IMPLEMENTED | style.css | nav | Module 5: z-index | Sticky navigation uses z-index 10 |
| Flexbox container | IMPLEMENTED | style.css | .menu | Module 6: Flexbox container | Menu uses flex, gap, alignment, and justification |
| Flexbox items | IMPLEMENTED | style.css | .menu li, .menu a | Module 6: Flexbox items | Menu items use flex layout and item spacing |
| Grid columns and rows | IMPLEMENTED | style.css | body, .career-list, .course-grid | Module 6: Grid | Grid templates create the page and card layouts |
| Grid areas | IMPLEMENTED | style.css | body, header, nav, main, footer | Module 6: Grid areas | Page regions use grid-template-areas and grid-area |
| CSS units | IMPLEMENTED | style.css | body, h1, p | Module 7: Units | px, %, rem, vw, and screen-width units are used |
| Media queries | IMPLEMENTED | style.css | @media (max-width: 600px) | Module 7: Media queries | Phone layout rules are applied |
| Responsive images | IMPLEMENTED | style.css | img, .cloud-image img | Module 7: Responsive images | Images shrink and the cloud photo uses object-fit: cover |
| Mobile-first layouts | IMPLEMENTED | style.css | .course-grid, @media (min-width: 700px) | Module 7: Mobile-first layouts | Base layout stacks and wide layout adds columns |
| Pseudo-classes | IMPLEMENTED | style.css | a:hover, a:focus-visible, tr:nth-child(even) | Module 8: Pseudo-classes | Hover, focus, even rows, and first items are styled |
| Pseudo-elements | IMPLEMENTED | style.css | header::before, .menu .current::after, footer p::first-letter | Module 8: Pseudo-elements | Decorative content and first-letter styling are used |
| Transforms | IMPLEMENTED | style.css | .menu a, .career-card | Module 8: Transforms | Cards and links use translateY transforms |
| Transitions | IMPLEMENTED | style.css | .menu a, .career-card, form buttons | Module 8: Transitions | State changes animate smoothly |
| Animations and keyframes | IMPLEMENTED | style.css | @keyframes rise, header h1 | Module 8: Animations | Heading rises in and fade/transform keyframes are attached |
| Custom properties | IMPLEMENTED | style.css | :root, var(--brand) | Module 9: Custom properties | The shared brand and surface palette use variables |
| calc, min, and clamp | IMPLEMENTED | style.css | body, main, h1, p | Module 9: CSS functions | min(), calc(), and clamp() adapt sizes |
| Specificity | IMPLEMENTED | style.css | #career-interests li:first-child | Module 9: Specificity | An id plus class and element demonstrates specificity |
| Cascade layers | IMPLEMENTED | style.css | @layer base, @layer theme | Module 9: Cascade layers | Theme layer follows base in the declared cascade |
| Container queries | IMPLEMENTED | style.css | .career-list, @container | Module 9: Container queries | Career list adapts to its own container width |
| Profile card project | IMPLEMENTED | style.css, index.html | .career-card | Module 10: Profile card | Existing career content is presented as boxed cards |
| Navigation bar project | IMPLEMENTED | style.css, all HTML nav sections | .menu, .menu .current | Module 10: Navigation bar | Shared nav, sticky behavior, and current-page state are used |
| Contact form project | IMPLEMENTED | style.css, contact.html | fieldset, input, textarea | Module 10: Contact form | Existing form fields are styled with focus feedback |
| Responsive webpage project | IMPLEMENTED | style.css, all HTML pages | body, main, .course-grid | Module 10: Responsive page | The complete shared layout adapts for desktop and mobile |

## NOT APPLICABLE Items

No topic was marked NOT APPLICABLE. Every lesson is demonstrated through a meaningful existing element or responsive layout behavior.
