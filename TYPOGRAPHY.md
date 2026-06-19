# Typography — Almendra Cakes

## Font Families

### EB Garamond — Serif Display
- **Source**: Google Fonts
- **Weights loaded**: 400, 500, 600 (regular, medium, semibold) + italics 400, 500
- **CSS Variable**: `--f-serif: "EB Garamond", Garamond, Georgia, serif`
- **Character**: An elegant, classical serif with beautiful italic forms. High contrast between thick and thin strokes. Feels literary, refined, and timeless — like the typography on a French patisserie box or a wedding invitation.
- **Used for**: All headings (H1-H4), hero title, eyebrows, footer tagline, contact values, prices, brand marks, navigation links, drawer links

### Lato — Sans-Serif Body
- **Source**: Google Fonts
- **Weights loaded**: 300 (light), 400 (regular), 700 (bold)
- **CSS Variable**: `--f-sans: "Lato", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`
- **Character**: A warm, humanist sans-serif. Friendly and highly readable at small sizes. The light weight (300) for body text gives the design an airy, elegant feel.
- **Used for**: Body paragraphs (weight 300), labels, buttons (weight 600/700), captions, FAQ buttons, H5-H6, form labels and inputs

## Why This Pairing Works

- **EB Garamond** provides **timeless elegance** — it says "this is special, this is crafted" without being stuffy
- **Lato Light (300)** for body text is airy and modern — it prevents the serif headings from feeling old-fashioned
- Together they create a **patisserie-editorial** feel: refined enough for a premium bakery, readable enough for a product catalog
- The pairing references the visual style of [Betular](https://www.betular.com/) — premium Argentine pastry branding

## Text Hierarchy

### Hero Title (H1)
- **Font**: EB Garamond
- **Weight**: 500 (Medium)
- **Size**: `clamp(2.6rem, 5.5vw, 4.5rem)` — 41.6px → 72px
- **Line-height**: 1.06
- **Letter-spacing**: -0.015em
- **Color**: White (over dark hero overlay)

### Section Titles (H2)
- **Font**: EB Garamond
- **Weight**: 500 (Medium)
- **Size**: `clamp(1.8rem, 3.2vw, 2.6rem)` — 28.8px → 41.6px
- **Line-height**: 1.12
- **Letter-spacing**: -0.01em
- **Color**: `--c-azul-marca` (`#1A2F5E`)

### Sub-Headings (H3)
- **Font**: EB Garamond
- **Weight**: 600 (SemiBold)
- **Size**: `clamp(1.2rem, 1.6vw, 1.4rem)` — 19.2px → 22.4px
- **Line-height**: 1.2
- **Color**: `--c-azul-marca`

### Card Titles (H4)
- **Font**: EB Garamond
- **Weight**: 500
- **Size**: `clamp(1.1rem, 1.3vw, 1.25rem)` — 17.6px → 20px
- **Line-height**: 1.25

### Eyebrows / Tags
- **Font**: Lato
- **Weight**: 600
- **Size**: 0.7rem (11.2px)
- **Letter-spacing**: 0.16em
- **Transform**: UPPERCASE
- **Color**: `--c-azul-medio` (`#3A5FA0`)

### Body Text
- **Font**: Lato
- **Weight**: 300 (Light)
- **Size**: 0.97rem (15.5px)
- **Line-height**: 1.72
- **Color**: `--c-azul-marca-60` (brand blue at 60% opacity)

### Buttons
- **Font**: Lato
- **Weight**: 600-700
- **Size**: 0.82rem (13.1px)
- **Letter-spacing**: 0.08em
- **Transform**: UPPERCASE

### Small / Captions
- **Font**: Lato
- **Weight**: 400
- **Size**: 0.82rem (13.1px)
- **Color**: `--c-azul-marca-60`

### Prices
- **Font**: EB Garamond
- **Weight**: 500
- **Style**: Italic
- **Usage**: Product prices use the serif italic for an elegant touch

## Typographic Patterns

### Section Header Pattern
```
[EYEBROW: Lato 600, 0.7rem, 0.16em spacing, UPPERCASE, azul-medio]
↓ 8px
[H2: EB Garamond 500, clamp(1.8-2.6rem), -0.01em tracking, azul-marca]
↓ 16px
[LEAD: Lato 300, 0.97rem, line-height 1.72, azul-marca-60]
```

### Product Card Pattern
```
[CATEGORY: Lato 600, tiny, UPPERCASE, azul-medio]
[NAME: EB Garamond 500, 1.1-1.25rem, azul-marca]
[DESCRIPTION: Lato 300, 0.85rem, azul-marca-60]
```

### Hero Pattern
```
[EYEBROW: Lato 600, animated entrance]
[H1: EB Garamond 500, clamp(2.6-4.5rem), white, line-by-line reveal]
[DIVIDER LINE: animated draw]
[SUBTITLE: Lato 300, white/70%]
```
