# Color Palette — Almendra Cakes

## Design Philosophy

A **blue-and-cream palette** that feels unusual for a bakery — deliberately so. Instead of expected pinks and pastels, Almendra uses deep navy blue as its primary color, creating an **elegant, editorial, almost French-patisserie** aesthetic. The warm cream background prevents it from feeling cold, anchoring the brand in artisanal warmth.

## Core Palette

### Azul Marca (Brand Blue — Primary)
- **HEX**: `#1A2F5E`
- **CSS Variable**: `--c-azul-marca`
- **Usage**: Primary text color, headings, footer background, navbar, primary buttons, logo color. The dominant brand color.
- **Represents**: Elegance, trust, sophistication, depth

### Azul Medio (Medium Blue — Secondary)
- **HEX**: `#3A5FA0`
- **CSS Variable**: `--c-azul-medio`
- **Usage**: Secondary accent, labels, hover states, links, active filter states, eyebrow text, focus rings
- **Represents**: Approachability, a lighter touch of the brand identity

### Celeste (Light Blue — Tertiary)
- **HEX**: `#A8C0E0`
- **CSS Variable**: `--c-celeste`
- **Usage**: Footer tags, decorative icons, gallery gradients, hero image ring accent, subtle UI elements
- **Represents**: Softness, lightness, the airy quality of meringue and cream

### Crema (Cream — Background)
- **HEX**: `#F7F4EF`
- **CSS Variable**: `--c-crema`
- **Usage**: Main page background, input backgrounds, pill elements, card surfaces. NOT white — it's a warm parchment that gives everything an artisanal feel.
- **Represents**: Warmth, handmade quality, vanilla, batter

### Crema Warm (Warm Cream — Secondary Background)
- **HEX**: `#EFE9DE`
- **CSS Variable**: `--c-crema-warm`
- **Usage**: Product image backgrounds, alternative section backgrounds, slightly darker cream for depth

### Blanco (White)
- **HEX**: `#FFFFFF`
- **CSS Variable**: `--c-blanco`
- **Usage**: Card surfaces, form backgrounds, modal/drawer backgrounds. Used for elevated surfaces that sit above the cream background.

## Derived Opacity Colors

| Token | Value | Usage |
|---|---|---|
| `--c-azul-marca-12` | `rgba(26, 47, 94, 0.12)` | Subtle backgrounds, hover states |
| `--c-azul-marca-24` | `rgba(26, 47, 94, 0.24)` | Borders, shadows |
| `--c-azul-marca-60` | `rgba(26, 47, 94, 0.60)` | Body text paragraphs, secondary text |
| `--c-line` | `rgba(26, 47, 94, 0.14)` | Dividers, subtle borders |

## Utility Colors

| Color | HEX | Usage |
|---|---|---|
| Error Red | `#c0392b` | Form validation errors, invalid input borders |
| Error Badge | `#e74c3c` | Order count badge on FAB |
| Success Text | `#2d6a2d` | Success feedback text |
| Success Background | `#eaf5ea` | Success feedback background |
| Success Border | `#b8ddb8` | Success feedback border |
| Error Background | `#fdf0ef` | Error feedback background |
| Error Border | `#f5bdb7` | Error feedback border |

## Product Illustration Colors

SVG product illustrations use a secondary palette for food representation:

| Color | HEX | Represents |
|---|---|---|
| Dark Chocolate | `#2A1F1A` | Rich chocolate backgrounds |
| Milk Chocolate | `#3D2B1F` | Medium chocolate details |
| Cocoa | `#5C3D2E` | Lighter chocolate accents |
| Deep Brown | `#1A0F0A` | Chocolate shadows |
| Dulce de Leche | `#C8A060` | Golden caramel tones |
| Lime Green | `#D4E060` | Citrus/frutal elements |
| Light Green | `#E8F080` | Fresh fruit highlights |

## Gallery Gradient Pairs

The gallery uses brand-color gradients as placeholder backgrounds:

```css
#1A2F5E → #3A5FA0  /* Navy to medium blue */
#3A5FA0 → #A8C0E0  /* Medium blue to light blue */
#A8C0E0 → #EFE9DE  /* Light blue to warm cream */
#EFE9DE → #3A5FA0  /* Cream to medium blue */
#1A2F5E → #A8C0E0  /* Navy to light blue */
```

## Hero Overlay

```css
/* Multi-layer dark overlay for text legibility */
linear-gradient(165deg, rgba(10,18,42,0.40) 0%, rgba(10,18,42,0.65) 50%, rgba(10,18,42,0.88) 100%)
/* Bottom fade */
linear-gradient(to top, rgba(10,18,42,0.30) 0%, transparent 35%)
```

## Shadows (Brand-Tinted)

All shadows use the brand blue at low opacity — not neutral gray:

| Element | Shadow |
|---|---|
| Cards hover | `0 12px 32px -16px rgba(26,47,94, 0.24)` |
| Navbar pill | `0 4px 20px rgba(26,47,94, 0.08)` |
| Navbar scrolled | `0 8px 28px rgba(26,47,94, 0.12)` |
| Hero image | `0 28px 72px rgba(26,47,94, 0.16)` |
| FAB button | `0 4px 20px rgba(26,47,94, 0.35)` |
| Order drawer | `-8px 0 40px rgba(26,47,94, 0.14)` |
| Focus ring | `0 0 0 3px rgba(58,95,160, 0.14)` |

## Color Usage Rules

1. **Blue is the primary** — not a typical bakery color, and that's intentional. It creates distinction.
2. **Cream is the canvas** (`#F7F4EF`) — never use pure white as a page background
3. **White (`#FFFFFF`)** is reserved for elevated surfaces (cards, forms, drawers) that float above cream
4. **Body text** uses brand blue at 60% opacity for comfortable reading
5. **All shadows are blue-tinted**, never neutral gray — this keeps the palette cohesive
6. **The gradient system** uses only brand palette colors — no external colors in decorative elements
7. **Food illustrations** are the only exception — they use realistic chocolate/caramel/fruit colors
