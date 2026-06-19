# Visual Style — Almendra Cakes

## Design Philosophy

**Patisserie-editorial elegance on a warm canvas.** The design merges the sophistication of a French pastry shop with the warmth of Argentine artisanal culture. Deep navy blue provides unexpected elegance for a bakery, while cream backgrounds and serif typography create an inviting, handcrafted feeling.

Visual reference: [Betular](https://www.betular.com/) — premium Argentine pastry branding.

## Border Radius Scale

| Token | Value | Usage |
|---|---|---|
| `--radius-sm` | `4px` | Quantity buttons, small inputs |
| `--radius-md` | `8px` | Inner cards, inputs, gallery items, forms |
| `--radius-lg` | `16px` | Main cards, catalog CTA, contact form |
| `999px` (pill) | — | Buttons, navbar pill, size selectors, filters |
| `50%` (circle) | — | Hero cake image, navigation dots |
| `1.25rem` (20px) | — | Dropdown panel |

**Design rule**: Buttons are **always pill-shaped** (999px). Cards use **medium rounding** (16px). The pill navbar is a signature element — it floats above the page as a rounded, translucent capsule.

## Shadows (Blue-Tinted)

All shadows use the brand blue (`#1A2F5E`) at varying opacities — never neutral gray:

| Element | Shadow | Character |
|---|---|---|
| Card hover | `0 12px 32px -16px rgba(26,47,94, 0.24)` | Gentle lift |
| Navbar pill | `0 1px 2px ..., 0 4px 20px rgba(26,47,94, 0.08)` | Floating above page |
| Navbar scrolled | `0 2px 4px ..., 0 8px 28px rgba(26,47,94, 0.12)` | More prominent float |
| Dropdown | `0 4px 6px ..., 0 12px 32px rgba(26,47,94, 0.12)` | Elevated panel |
| Hero image | `0 28px 72px rgba(26,47,94, 0.16), 0 0 0 6px rgba(168,192,224, 0.25)` | Dramatic circular image with celeste ring |
| FAB (order button) | `0 4px 20px rgba(26,47,94, 0.35)` | Strong float |
| FAB hover | `0 8px 28px rgba(26,47,94, 0.45)` | Elevated on hover |
| Order drawer | `-8px 0 40px rgba(26,47,94, 0.14)` | Side panel shadow |
| Focus ring | `0 0 0 3px rgba(58,95,160, 0.14)` | Subtle blue focus |

## Animations

### Hero Sequence (Page Load)
A choreographed entrance in 5 stages:

1. **`hero-eyebrow-in`** — Eyebrow text slides in from the side
2. **`hero-line-up`** — Title lines reveal via clip-path, one by one
3. **`hero-rule-draw`** — Decorative divider line draws itself
4. **`hero-foot-in`** — Subtitle and meta fade up
5. **`hero-cake-float`** — Cake image begins gentle floating animation (7s infinite cycle)

### Hero Slider
- **`hero-kb`** — Ken Burns effect: slow zoom out over 10 seconds per slide
- **`hero-fade-a/b`** — Crossfade between background images (8s + 16s cycle)

### Scroll Reveal
```css
/* Elements start hidden and offset */
opacity: 0;
transform: translateY(28px);
/* Revealed by IntersectionObserver */
opacity: 1;
transform: translateY(0);
transition: var(--dur-slow) var(--ease); /* 700ms */
/* Staggered per element */
```

### Interaction
- **Cards hover**: `translateY(-4px)` + shadow expansion
- **Buttons hover**: `translateY(-1px)` + shadow glow
- **Gallery items**: Slight scale + caption overlay appears
- **FAQ accordion**: Smooth height transition + chevron rotation

### Motion Tokens
| Token | Value |
|---|---|
| `--ease` | `cubic-bezier(0.22, 0.61, 0.36, 1)` |
| `--dur-fast` | `200ms` |
| `--dur` | `360ms` |
| `--dur-slow` | `700ms` |

## Layout & Spacing

### Container
```css
max-width: 1280px; /* --container */
margin: 0 auto;
padding: 0 clamp(1.25rem, 3vw, 3.5rem); /* responsive gutters */
```

### Spacing Scale (8pt grid)
| Token | Value |
|---|---|
| `--s-1` | `0.25rem` (4px) |
| `--s-2` | `0.5rem` (8px) |
| `--s-3` | `0.75rem` (12px) |
| `--s-4` | `1rem` (16px) |
| `--s-5` | `1.5rem` (24px) |
| `--s-6` | `2rem` (32px) |
| `--s-7` | `3rem` (48px) |
| `--s-8` | `4rem` (64px) |
| `--s-9` | `6rem` (96px) |
| `--s-10` | `8rem` (128px) |

### Breakpoints
- Mobile-first
- `600px` — Small tablet
- `768px` — Tablet
- `1024px` — Desktop
- `1280px` — Wide desktop

### Grid Patterns
- **Catalog teaser (home)**: 3-column grid
- **Full catalog**: Responsive grid with sidebar filters
- **Gallery**: Masonry-like grid (CSS grid with varying spans)
- **Contact**: 2-column (info + form)
- **FAQ**: Single column accordion
- **Footer**: 4-column grid

## Navbar — Floating Pill

The navbar is a **signature element** — a rounded pill that floats above the page:

```css
border-radius: 999px;
backdrop-filter: saturate(150%) blur(14px);
box-shadow: 0 1px 2px ..., 0 4px 20px rgba(26,47,94, 0.08);
/* Contains: logo icon + nav links + "Reservar" CTA pill */
```

On scroll, it gains more shadow and opacity for contrast.

## Decorative Elements

### Hero Cake Image
- Displayed in a **perfect circle** (`border-radius: 50%`)
- Has a subtle **celeste ring**: `box-shadow: ... 0 0 0 6px rgba(168,192,224, 0.25)`
- Floats gently with `hero-cake-float` animation (7s cycle, ±8px vertical)
- Has a lateral fade gradient on the left edge

### Product Size Selector
- Three pill buttons: **16cm**, **20cm**, **24cm**
- Active state uses brand blue background with white text
- Inactive uses cream background with blue text

### Category Filters (Catalog)
- Horizontal scrollable pill buttons: Todos, Tortas, Cuchareables, Chocolate, Frutales, Cheesecake, Cremosas
- Active: brand blue background
- Inactive: transparent with blue border

### Order Drawer
- Slides in from the right
- Contains product selections with quantity controls
- "Pedir por WhatsApp" CTA generates a pre-formatted WhatsApp message

## Button Variants

### Primary (Brand Blue Pill)
```css
background: var(--c-azul-marca);  /* #1A2F5E */
color: #fff;
border-radius: 999px;
padding: 0.85rem 2rem;
font: Lato 600, 0.82rem, 0.08em letter-spacing, UPPERCASE;
box-shadow: blue-tinted;
/* Hover: slight lift + shadow expansion */
```

### Secondary (Outline Pill)
```css
background: transparent;
color: var(--c-azul-marca);
border: 1.5px solid var(--c-azul-marca-24);
border-radius: 999px;
/* Hover: fill with brand blue, text to white */
```

### Ghost (Text Only)
```css
background: transparent;
color: var(--c-azul-medio);
/* Hover: underline or color shift */
```

## Image Treatment

- **Hero background**: Full-bleed images with dark navy overlay gradient (angled, 165deg)
- **Hero product**: Circular crop with celeste ring shadow, floating animation
- **Product cards**: SVG illustrations on warm cream (`#EFE9DE`) backgrounds
- **Gallery**: Brand-color gradient placeholders (will be replaced with real photos)
- **No stock photography** — only real products and custom illustrations
