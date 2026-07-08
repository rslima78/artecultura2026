---
name: Chronos Cultural 88
colors:
  surface: '#121416'
  surface-dim: '#121416'
  surface-bright: '#37393b'
  surface-container-lowest: '#0c0e10'
  surface-container-low: '#1a1c1e'
  surface-container: '#1e2022'
  surface-container-high: '#282a2c'
  surface-container-highest: '#333537'
  on-surface: '#e2e2e5'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e2e2e5'
  inverse-on-surface: '#2f3133'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#ffc080'
  on-secondary: '#4a2800'
  secondary-container: '#fe9800'
  on-secondary-container: '#643900'
  tertiary: '#fff5f4'
  on-tertiary: '#690006'
  tertiary-container: '#ffd0cb'
  on-tertiary-container: '#c20014'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#ffdcbd'
  secondary-fixed-dim: '#ffb86f'
  on-secondary-fixed: '#2c1600'
  on-secondary-fixed-variant: '#693c00'
  tertiary-fixed: '#ffdad6'
  tertiary-fixed-dim: '#ffb4ab'
  on-tertiary-fixed: '#410002'
  on-tertiary-fixed-variant: '#93000c'
  background: '#121416'
  on-background: '#e2e2e5'
  surface-variant: '#333537'
typography:
  headline-lg:
    fontFamily: Anybody
    fontSize: 48px
    fontWeight: '900'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Anybody
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Anybody
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  digital-display:
    fontFamily: Space Mono
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Anybody
    fontSize: 36px
    fontWeight: '900'
    lineHeight: '1.1'
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The design system captures the electric energy of 1980s retro-futurism, specifically tailored for the "Semana de Arte e Cultura" at Colégio Maria Anita. The aesthetic is a high-octane blend of **80s Synthwave** and **Futuristic Technology**, themed around "Time Travel." 

The UI evokes the feeling of a high-tech dashboard from a time-traveling vehicle: dark, metallic, and punctuated by vibrant neon light. We employ a **Retro-Futuristic** style characterized by:
- **Chrome & Gunmetal:** Deep, reflective dark surfaces that provide a grounded, mechanical feel.
- **Luminous Grids:** Perspective-based grid patterns that suggest digital landscapes and temporal dimensions.
- **Electric Glows:** UI elements that appear to be powered by high-voltage neon, using outer glows and "light-leak" effects.
- **Kinetic Energy:** Slanted lines and italicized typography to simulate the feeling of 88mph acceleration.

## Colors
The palette is built on a high-contrast relationship between deep "Gunmetal" voids and "Plutonium" glows.

- **Primary (Flux Cyan):** `#00F2FF` — Used for active states, primary actions, and the "digital" interface elements. It should always have a subtle outer glow.
- **Secondary (Circuit Orange):** `#FF9900` — Represents heat, energy, and warning states. Used for highlights and secondary call-to-outs.
- **Tertiary (Temporal Red):** `#FF3131` — Used for critical alerts, "STOP" functions, and accents within the time-display components.
- **Background (Chrome Void):** `#1A1C1E` — A dark, metallic grey that serves as the base.
- **Surface (Industrial Steel):** `#2D3035` — Used for cards and containers to create a layered, mechanical look.

## Typography
The typographic hierarchy creates a tension between aggressive speed and technical precision.

- **Headlines (Anybody):** Rendered in Black (900) weight and **Italicized**. This mimics the iconic "Back to the Future" speed-leaning aesthetic. Use high-contrast color gradients (Cyan to White) on these for maximum impact.
- **Body (Hanken Grotesk):** A clean, modern sans-serif that ensures readability against dark, busy backgrounds.
- **Technical Accents (Space Mono):** Used for "Time Circuits," metadata, and small labels. This monospaced font provides the "NASA-spec" or "80s computer" feel required for the theme.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a heavy emphasis on structural outlines.

- **Grid System:** 12-column layout for desktop with 24px gutters. Elements should often be "boxed" in visible borders.
- **Section Breaks:** Use horizontal "circuit lines" (1px lines with a primary color glow) to separate sections instead of simple white space.
- **Asymmetry:** Occasionally break the grid with 1.21-degree diagonal slashes or "clipped" corners to mimic the geometry of the DeLorean.
- **Responsive Behavior:** On mobile, margins shrink to 16px, and the layout collapses to a single-column stack, maintaining the neon borders as the primary structural element.

## Elevation & Depth
In this design system, depth is not created with soft shadows, but with **Light and Glass**.

- **Glow over Shadow:** Instead of `box-shadow: black`, use `box-shadow: 0 0 15px [color]`. Light is the primary indicator of height.
- **Glassmorphism:** Use semi-transparent surface backgrounds (80% opacity) with a heavy `backdrop-filter: blur(12px)`. This creates the effect of a glass dashboard overlaying a mechanical background.
- **Scanlines:** Apply a very subtle, fixed-position overlay of horizontal 1px lines (5% opacity) across the entire UI to simulate a CRT monitor.
- **Metallic Strokes:** Components use 1px or 2px solid borders in Cyan or Orange to define their boundaries, rather than elevation.

## Shapes
The shape language is strictly **Geometric and Sharp**. 

- **Sharp Edges:** Use a `0px` radius for most components to maintain a technical, industrial feel.
- **Angled Cuts:** Utilize CSS `clip-path` to create "chamfered" or "clipped" corners (dog-eared corners) on cards and buttons.
- **The "Flux" Button:** Primary buttons should feature a 45-degree angled cut on the top-right and bottom-left corners.

## Components

### Buttons
- **Primary:** Sharp-edged, solid Cyan background with black text. On hover, it emits a massive cyan glow and shifts 2px up and left.
- **Secondary:** Transparent background with a 2px Cyan border and Cyan text. Use an "inner glow" effect on hover.

### Cards & Containers
- Backgrounds are deep `#2D3035` with 80% opacity.
- Every card must have a visible 1px border.
- Add a "Header Bar" to cards in a contrasting color (e.g., Orange) with monospaced text to act as a "Module Label."

### Input Fields
- Dark backgrounds with a bottom-only border (Cyan).
- Text enters in `Space Mono` font to look like a digital readout.
- Focus state: The bottom border glows and a subtle "scanline" animation plays inside the field.

### Chips & Tags
- Pill-shaped is rejected here; use small, rectangular blocks.
- Backgrounds use the "Temporal Red" or "Circuit Orange" with white `Space Mono` text.

### Time Display (Unique Component)
- A specialized component for the "Semana de Arte" schedule.
- Uses large, "Digital Display" (Space Mono) numbers in a high-intensity Green, Orange, or Red, mimicking the DeLorean's destination time display.