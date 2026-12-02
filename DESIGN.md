# MURMÉ demo site: design

The direction comes from the brand's own logo and photos: dusty mauve, plum ink, a fairy cat, and amethyst on grey paper with book pages. Two foreign sites were studied live:
- **Catbird** (catbirdnyc.com): a row of category names in a large script serif, plus small «ready to ship» badges on product cards.
- **Sophie Buhai** (sophiebuhai.com): a calm neutral background, small uppercase navigation, a centred wordmark and large photos in pairs.

## Color
| token | value | role |
|---|---|---|
| --paper | #EEE8EF | page background |
| --blush | #D9CDCD | hero panel, the exact logo backdrop |
| --surface | #F8F5F8 | cards, header on scroll |
| --ink | #3B3048 | text, logo plum |
| --muted | #6E6480 | secondary text (5.2:1 on paper) |
| --line | #D9CFDC | borders, dividers |
| --plum | #4A3A5E | primary buttons and links |
| --lavender | #B9A8DB | single accent: badges, underline, focus ring |
| --rose | #E9C3D0 | sold or preorder badge only |

## Type
- Display: Cormorant Garamond 500, plus italic for product names and the category row. Sizes 64/48/34/26.
- Body: Manrope 400/600 at 16px with line-height 1.6. Labels use 12px uppercase with letter-spacing .14em.

## Spacing and shape
- An 8px scale. Sections are 120px apart on desktop and 72px on mobile. Content is at most 1200px wide.
- Radius is 2px (the look is paper and jewellery, not app cards). There are no shadows, only 1px lines.

## Motion
- Images reveal with clip-path from the bottom (0.9s, cubic-bezier(.2,.7,.1,1)).
- Text rises 16px and fades in, with a 70ms stagger.
- Card photos crossfade to a second photo on hover.
- Scrolling is smooth through Lenis.
- Everything is turned off under prefers-reduced-motion.

## Imagery
Only real MURMÉ photos from the public channel are used. The fairy cat logo serves as the hero illustration. There are no icons apart from small hand-drawn star glyphs (✦).
