---
name: Kinetic Precision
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
  on-surface-variant: '#c6c6cd'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#909097'
  outline-variant: '#45464d'
  surface-tint: '#bec6e0'
  primary: '#bec6e0'
  on-primary: '#283044'
  primary-container: '#0f172a'
  on-primary-container: '#798098'
  inverse-primary: '#565e74'
  secondary: '#7bd0ff'
  on-secondary: '#00354a'
  secondary-container: '#00a6e0'
  on-secondary-container: '#00374d'
  tertiary: '#3cddc7'
  on-tertiary: '#003731'
  tertiary-container: '#001c18'
  on-tertiary-container: '#009182'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7bd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#62fae3'
  tertiary-fixed-dim: '#3cddc7'
  on-tertiary-fixed: '#00201c'
  on-tertiary-fixed-variant: '#005047'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  display-lg:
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
    lineHeight: 34px
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  mono-data:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 20px
  gutter: 12px
  card-gap: 16px
  section-margin: 32px
---

## Brand & Style
The design system is engineered for FORM AI, a premium health and performance platform. The brand personality is **Intelligent, Athletic, and Supportive**. It moves away from the aggressive "hustle" culture of traditional fitness apps toward a more refined, data-driven, and holistic high-performance aesthetic.

The visual style is **Modern Minimalism with Tactile Precision**. It utilizes a sophisticated dark-mode-first approach for high-performance contexts, balanced by warm, breathable light modes for recovery and reflection. The UI leverages subtle glassmorphism and depth to create a sense of focused immersion, ensuring the user feels coached rather than monitored.

## Colors
The palette is rooted in a "Deep Slate" foundation to provide a premium, high-contrast environment that reduces eye strain during workouts. 

- **Primary Actions:** Electric Blue (`#38BDF8`) represents momentum and high-performance energy.
- **Coach Logic:** An indigo-leaning "Coach Accent" differentiates AI-generated insights from manual inputs.
- **Macronutrients:** Standardized functional colors allow for instant recognition of nutritional data without reading labels.
- **Light Mode Transition:** When in light mode, the background shifts to a "Warm Bone" (`#FBFBF9`) to maintain a premium, editorial feel rather than a sterile white.

## Typography
This design system utilizes **Inter** for its clean, Swiss-style legibility and neutral tone, mimicking the functional clarity of SF Pro. **Geist** is introduced for labels and data points to provide a technical, high-performance edge that feels precise and engineered.

- **Headlines:** Use tight letter-spacing and semi-bold weights to convey strength.
- **Body:** Open line-height (1.5x) ensures readability during physical activity.
- **Data Points:** Use the monospaced Geist font for numerical values (weights, reps, macros) to ensure columns of numbers align perfectly in lists.

## Layout & Spacing
The layout follows a **Fluid iOS Logic**. The system is built on a 4px baseline grid to ensure mathematical harmony.

- **Safe Zones:** Adhere to a 20px horizontal margin for all primary content containers to ensure comfort on modern iPhone displays.
- **Grouping:** Use 12px gutters for nested elements within cards and 16px vertical spacing between distinct cards.
- **Mobile Reflow:** On mobile, complex data tables should horizontal-scroll within their containers rather than shrinking text, maintaining legibility at a glance.

## Elevation & Depth
Elevation is expressed through **Tonal Layering and Glassmorphism** rather than traditional drop shadows.

- **Base Level:** The deep charcoal background (`#0F172A`).
- **Surface Level:** Content cards use a slightly lighter slate (`#1E293B`) with a subtle 1px inner border (10% white) to define edges.
- **Overlays:** Navigation bars and floating action menus use a high-density background blur (30px) with a 60% opacity fill of the background color.
- **Interactive Depth:** When pressed, buttons and cards should slightly scale down (0.98x) and increase in saturation rather than changing elevation height.

## Shapes
The shape language is "Optimized Organic." It balances the friendliness of rounded corners with the structure of a professional tool.

- **Primary Cards:** 16px radius for large containers.
- **Secondary Buttons:** 10px radius to create a distinct interactive signature from the containers they sit within.
- **Progress Bars:** Fully pill-shaped (capsule) to represent fluid movement and completion.

## Components

### Buttons
- **Primary:** High-performance Electric Blue background, white text, 10px radius.
- **Secondary:** Transparent background with a 1px border of the brand-accent, Geist Mono text.
- **Ghost:** Minimal padding, subtle hover state, used for "Skip" or "Back" actions.

### Cards
Cards are the primary organizational unit. They must have a 16px radius and no outer shadow. Use a 1px stroke of `white/0.05` to create separation from the background. Large cards should have a subtle top-to-bottom gradient (2% lighter at the top).

### Inputs & Selection
- **Input Fields:** 12px radius, filled with a darker shade than the surface color to create an "inset" feel.
- **Chips:** Used for filtering workouts or tagging meals. Use a 12px radius and a secondary-text color for inactive states, shifting to brand-accent for active states.
- **Checkboxes:** Circular (Apple Health style) rather than square, emphasizing the "holistic" nature of the app.

### Specialized Components
- **Macro-Ring:** A multi-layered circular progress indicator using the Protein/Carbs/Fat tokens.
- **Performance Graph:** Vector-based line charts using the Recovery Teal with a soft glow (drop-shadow) behind the stroke to indicate "energy."