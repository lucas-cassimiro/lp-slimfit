---
name: SlimFit Pro
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#bccbb9'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#869585'
  outline-variant: '#3d4a3d'
  surface-tint: '#4ae176'
  primary: '#4be277'
  on-primary: '#003915'
  primary-container: '#22c55e'
  on-primary-container: '#004b1e'
  inverse-primary: '#006e2f'
  secondary: '#bdc7db'
  on-secondary: '#273140'
  secondary-container: '#404a5a'
  on-secondary-container: '#afb9cc'
  tertiary: '#bcc7df'
  on-tertiary: '#263143'
  tertiary-container: '#a1acc3'
  on-tertiary-container: '#354053'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6bff8f'
  primary-fixed-dim: '#4ae176'
  on-primary-fixed: '#002109'
  on-primary-fixed-variant: '#005321'
  secondary-fixed: '#d9e3f7'
  secondary-fixed-dim: '#bdc7db'
  on-secondary-fixed: '#121c2a'
  on-secondary-fixed-variant: '#3e4757'
  tertiary-fixed: '#d8e3fb'
  tertiary-fixed-dim: '#bcc7de'
  on-tertiary-fixed: '#111c2d'
  on-tertiary-fixed-variant: '#3c475a'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-xs:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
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
  margin-desktop: 48px
---

## Brand & Style
This design system embodies a "Clinical-Futurism" aesthetic—fusing the precision of high-end medical technology with the sleek, high-performance feel of modern athletic brands. It is designed to evoke deep trust, authority, and the feeling of data-driven progress.

The visual direction utilizes a **Modern-Minimalist** foundation enhanced by **Glassmorphism** and subtle **Futuristic** accents. We prioritize high-contrast readability and "breathable" layouts to reduce cognitive load while maintaining an elite, premium atmosphere. The interface should feel like a high-end dashboard found in a luxury longevity clinic: dark, focused, and intelligently reactive.

## Colors
The palette is built on a "Deep Night" foundation to emphasize data clarity and reduce eye strain.

- **Primary (#22C55E):** A vibrant "Bio-Green" used exclusively for success states, primary CTAs, and vital health indicators. It represents vitality and growth.
- **Background (#07111F):** A deep, rich navy-black that provides the canvas for glass effects and light-based hierarchy.
- **Secondary/Surface (#1E293B):** Used for card backgrounds and elevated surfaces to create depth without relying on harsh borders.
- **Text (White / Slate Gray):** Pure white is reserved for headers and primary content. Slate Gray (#94A3B8) is used for metadata, labels, and secondary information to maintain a clear visual hierarchy.

## Typography
We utilize **Inter** for its exceptional legibility and systematic, neutral character. This ensures that complex health data remains easy to parse.

- **Headlines:** Use Bold or Semi-Bold weights with slight negative letter-spacing to create a "dense," professional look.
- **Body Text:** Always maintain a line height of at least 1.5x the font size to ensure readability against the dark background.
- **Labels:** Use Medium weights and uppercase styling for small metadata labels to differentiate them from body copy.

## Layout & Spacing
The layout follows a **Fluid Grid** system based on an 8px rhythmic scale. 

- **Desktop:** 12-column grid with 24px gutters. Use wide 48px outer margins to create a "contained" and premium feel.
- **Tablet:** 8-column grid with 20px gutters.
- **Mobile:** 4-column grid with 16px gutters and margins.
- **Philosophy:** Emphasize negative space around key health metrics. Content should be grouped in clear modular cards, creating a dashboard-like structure even on editorial pages.

## Elevation & Depth
Depth is created through **Tonal Layering** and **Glassmorphism**, rather than traditional heavy shadows.

- **Surface 1 (Base):** #07111F.
- **Surface 2 (Cards):** Use a semi-transparent fill (`rgba(30, 41, 59, 0.5)`) with a `backdrop-filter: blur(12px)`.
- **Surface 3 (Modals/Overlays):** A lighter slate with a subtle 1px stroke (`rgba(255, 255, 255, 0.1)`) to define edges.
- **Shadows:** Use large, ultra-soft shadows with 0% offset (e.g., `0 20px 40px rgba(0,0,0,0.4)`).
- **Glows:** Primary elements (like active progress rings or primary buttons) should have a soft, 20% opacity green outer glow to simulate a light-emitting screen.

## Shapes
The shape language is **Rounded**, conveying a friendly yet disciplined character.

- **Standard Radius:** 0.5rem (8px) for buttons and inputs.
- **Large Radius:** 1rem (16px) for main content containers and cards.
- **Extra Large Radius:** 1.5rem (24px) for prominent feature sections or "Hero" banners.
- **Progress Indicators:** Use fully rounded (pill-shaped) ends for bars and trackers to emphasize fluidity.

## Components
- **Buttons:** 
  - *Primary:* Solid Bio-Green (#22C55E) with white or black text. Include a subtle green drop-shadow/glow.
  - *Secondary:* Ghost style with a 1px slate border and glass background.
- **Cards:** Use the glassmorphism style defined in Elevation. Borders should be 1px, top-weighted to simulate a light source from above.
- **Input Fields:** Dark, recessed backgrounds with a subtle border that glows green on focus. Labels should sit above the field in Slate Gray.
- **Chips:** Small, pill-shaped indicators with low-opacity green backgrounds (`rgba(34, 197, 94, 0.1)`) and green text for "Live" or "Normal" health statuses.
- **Data Visualization:** Line charts should use a vibrant green gradient stroke with a soft glow effect. Use Slate Gray for grid lines at 10% opacity.
- **Checkboxes/Radios:** Circular for both to maintain the "organic" health feel, using the primary green for active states.