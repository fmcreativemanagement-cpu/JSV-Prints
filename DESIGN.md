---
name: JSV Prints Design System
colors:
  surface: '#f9f9fc'
  surface-dim: '#dadadc'
  surface-bright: '#f9f9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f6'
  surface-container: '#eeeef0'
  surface-container-high: '#e8e8ea'
  surface-container-highest: '#e2e2e5'
  on-surface: '#1a1c1e'
  on-surface-variant: '#3e4850'
  inverse-surface: '#2f3133'
  inverse-on-surface: '#f0f0f3'
  outline: '#6e7881'
  outline-variant: '#bdc8d1'
  surface-tint: '#00658d'
  primary: '#00658d'
  on-primary: '#ffffff'
  primary-container: '#00aeef'
  on-primary-container: '#003e58'
  inverse-primary: '#82cfff'
  secondary: '#b30069'
  on-secondary: '#ffffff'
  secondary-container: '#e00085'
  on-secondary-container: '#fffbff'
  tertiary: '#666000'
  on-tertiary: '#ffffff'
  tertiary-container: '#afa600'
  on-tertiary-container: '#3e3a00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c6e7ff'
  primary-fixed-dim: '#82cfff'
  on-primary-fixed: '#001e2d'
  on-primary-fixed-variant: '#004c6b'
  secondary-fixed: '#ffd9e4'
  secondary-fixed-dim: '#ffb0cc'
  on-secondary-fixed: '#3e0021'
  on-secondary-fixed-variant: '#8d0051'
  tertiary-fixed: '#f3e700'
  tertiary-fixed-dim: '#d5ca00'
  on-tertiary-fixed: '#1e1c00'
  on-tertiary-fixed-variant: '#4d4800'
  background: '#f9f9fc'
  on-background: '#1a1c1e'
  surface-variant: '#e2e2e5'
typography:
  headline-xl:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

The design system is built to position the brand as a premium, reliable printing partner that bridges the gap between digital precision and physical craft. The brand personality is **Professional, Creative, and Meticulous**, targeting both corporate clients and independent creators. 

The aesthetic follows a **Corporate / Modern** style with a focus on high-quality production values. It utilizes generous whitespace to mimic the "blank canvas" of high-grade paper, paired with technical accents that nod to the printing industry. The emotional response should be one of confidence and clarity—reassuring the user that their creative vision is in expert hands.

## Colors

The color palette is rooted in the **CMYK process**, the foundation of professional printing. 

- **Primary (Process Cyan):** Used for primary actions, links, and key brand moments. It represents precision and technology.
- **Secondary (Process Magenta):** Used for secondary accents, notifications, or call-to-action highlights to inject creativity and energy.
- **Tertiary (Process Yellow):** Used sparingly as a "hit" color for warnings or specialized badges.
- **Neutral (Carbon Black):** A deep charcoal (#1A1C1E) used for typography and high-contrast UI elements to ensure maximum legibility and a grounded feel.
- **Surface Palette:** A range of cool grays (Slate 50 to 200) provides the base for containers, keeping the UI feeling clean and professional without the harshness of pure white on every surface.

## Typography

This design system uses a dual-font strategy to balance character with utility. 

**Sora** is the headline face. Its geometric structure and unique apertures reflect a tech-forward, modern printing sensibility. Use it for all major headings to establish brand authority.

**Hanken Grotesk** serves as the primary typeface for body copy and interface elements. It is a clean, sharp neo-grotesque that ensures high readability for technical specifications and service descriptions.

For mobile, scale large headlines down by approximately 15% to maintain visual balance. All labels should use uppercase sparingly, primarily for small navigation elements or category tags.

## Layout & Spacing

The layout philosophy uses a **Fluid Grid** based on an 8px square rhythm. This ensures all components scale mathematically and remain aligned to a consistent vertical beat.

- **Desktop:** 12-column grid with 24px gutters. Use wide margins (40px+) to emphasize the "premium" nature of the brand.
- **Tablet:** 8-column grid with 20px gutters.
- **Mobile:** 4-column grid with 16px gutters and 16px side margins.

Spacing between major sections should be generous (80px to 120px) to allow the professional photography of printed products to breathe.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** and **Ambient Shadows**. The goal is to make digital elements feel like physical paper or cardstock samples resting on a studio table.

- **Level 0 (Base):** Flat background, used for the main canvas (#FCFCFD).
- **Level 1 (Subtle):** Low-contrast outlines (1px solid #E2E8F0) with no shadow. Used for input fields and static cards.
- **Level 2 (Interactive):** Diffused, low-opacity shadows (Y: 4, Blur: 12, Spread: 0, Opacity: 6% Black). Used for service cards and hover states.
- **Level 3 (Overlay):** Stronger depth for modals and dropdowns (Y: 12, Blur: 24, Spread: -4, Opacity: 10% Black). 

Avoid heavy gradients; rely on clean stacking and subtle color shifts in background fills to indicate hierarchy.

## Shapes

The shape language is **Rounded**, reflecting a modern and approachable brand. 

- **Standard Radius (8px):** Used for buttons, input fields, and small UI components.
- **Large Radius (16px):** Used for service cards and product grid items to create a softer, more inviting container.
- **Extra Large (24px):** Used for hero sections or prominent call-outs.

Consistent corner radii across all elements are essential to maintain a "unified suite" feeling, mirroring the precision of a die-cut print job.

## Components

### Buttons
- **Primary:** Solid Cyan fill with White text. 8px radius. High-contrast hover state (slight darken).
- **Secondary:** Solid Magenta fill for creative-led actions (e.g., "Design Now").
- **Ghost:** 1px Carbon Black border with matching text for administrative or low-priority actions.

### Service Cards
Cards should feature a 1:1 aspect ratio image at the top with a 16px internal padding for text below. The background should be White with a Level 2 shadow on hover to simulate "lifting" a print sample.

### Product Grids
Standardize on a 3 or 4-column layout. Each item includes a high-resolution product shot, a "Sora" bold title, and a "Hanken Grotesk" price/specification label in a muted neutral tone.

### Contact Forms
Input fields use a Level 1 outline. On focus, the border transitions to 2px Cyan. Labels are always positioned above the input in "label-md" style for clarity.

### Chips & Badges
Small, rounded-pill indicators for "In Stock," "Eco-Friendly," or "Bulk Discount." These should use low-opacity versions of the CMYK palette (e.g., 10% Cyan background with 100% Cyan text).