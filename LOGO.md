# Logo — Almendra Cakes

## The Almond Symbol

The central brand element is a **stylized almond** — an elegant, elongated oval shape with internal curved lines representing the ridges/veins of an almond seed. The illustration is:
- Organic and natural — flowing curves, no sharp angles
- Monochrome — rendered entirely in brand blue (`#1A2F5E`)
- Symmetrical — vertically centered, slightly pointed at top and bottom
- Recognizable at any size — works from favicon to signage

The almond directly references the brand name ("Almendra" = almond in Spanish) and connects to the bakery's signature product: the almond cake.

## Logo Variants

### 1. Icon Only (Navbar)
**Files**: `assets/logo-icon.svg`, `assets/logo-icon.png`

**Description**: The almond symbol alone, no text. Clean, minimal.

**Usage**: Navbar (primary navigation). Height: ~48px. Works at small sizes because the shape is distinctive enough without text.

---

### 2. Full Logo — Almond + Text (Primary)
**Files**: `assets/logo-full.svg`, `assets/logo-full.png`

**Description**: Vertical stack:
1. **Almond icon** at top (same as icon variant)
2. **"Almendra"** below in serif typeface (EB Garamond or similar), title case, brand blue
3. **"CAKES"** below "Almendra" in smaller sans-serif, uppercase, wide letter-spacing, brand blue

**Layout**: Centered vertical composition. The serif "Almendra" is significantly larger than the sans-serif "CAKES", creating hierarchy.

**Usage**: Footer, about sections, full brand presentations. This is the primary/complete logo.

---

### 3. Text Only (Alternative)
**Files**: `assets/logo-text.svg`, `assets/logo-text.png`

**Description**: Same as the full logo but without the almond icon on top:
1. **"Almendra"** in serif, title case
2. **"CAKES"** in sans-serif, uppercase, wide letter-spacing

**Usage**: Available for horizontal layouts where the icon would be too tall.

---

### 4. Badge / Stamp (Circular)
**Files**: `assets/logo-badge.svg`, `assets/logo-badge.png`

**Description**: Circular badge/seal format:
- **Outer circle**: Thin stroke in brand blue
- **"ALMENDRA"** curved along the top of the circle in serif uppercase, brand blue
- **Almond icon** centered in the circle
- **"CAKES"** at the bottom flanked by two small stars (★)
- All elements in brand blue on transparent background

**Usage**: Stamps, stickers, packaging seals, watermarks, circular contexts. Evokes a quality certification seal.

---

## Logo Colors

| Variant | Color | On Dark Backgrounds |
|---|---|---|
| All variants | `#1A2F5E` (brand blue) | Inverted to white via CSS filter |

**Footer inversion**: `filter: brightness(0) invert(1) sepia(1) saturate(0.08) brightness(1.02)` — converts to warm white, not pure white.

## Usage Rules

1. The **almond icon is the minimum viable logo** — it works standalone for small contexts (navbar, favicons)
2. For **formal/complete presentations**, use the full logo (icon + text)
3. The **badge variant** is for packaging, stamps, and circular formats only
4. **Never** change the color — always brand blue or inverted white
5. **Never** add gradients, shadows, or effects to the logo
6. **Never** rotate or distort the almond symbol
7. Maintain generous **clear space** around all variants
8. On dark backgrounds, use CSS filter inversion — don't create separate white logo files
9. The logo must always sit on a **clean background** (cream, white, or solid dark) — never over busy images or patterns
