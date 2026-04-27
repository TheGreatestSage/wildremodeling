---
name: Heritage Craftsman
colors:
  surface: '#faf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#faf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4f0'
  surface-container: '#efeeea'
  surface-container-high: '#e9e8e4'
  surface-container-highest: '#e3e2df'
  on-surface: '#1b1c1a'
  on-surface-variant: '#44474e'
  inverse-surface: '#2f312e'
  inverse-on-surface: '#f2f1ed'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#475f85'
  primary: '#001531'
  on-primary: '#ffffff'
  primary-container: '#0e2a4d'
  on-primary-container: '#7a92bb'
  inverse-primary: '#afc8f3'
  secondary: '#bb0314'
  on-secondary: '#ffffff'
  secondary-container: '#e02a29'
  on-secondary-container: '#fffbff'
  tertiary: '#1e1400'
  on-tertiary: '#ffffff'
  tertiary-container: '#372800'
  on-tertiary-container: '#a98e4d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d5e3ff'
  primary-fixed-dim: '#afc8f3'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#2f476c'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb4ab'
  on-secondary-fixed: '#410002'
  on-secondary-fixed-variant: '#93000c'
  tertiary-fixed: '#ffdf98'
  tertiary-fixed-dim: '#e2c37c'
  on-tertiary-fixed: '#251a00'
  on-tertiary-fixed-variant: '#594408'
  background: '#faf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e3e2df'
typography:
  display-xl:
    fontFamily: Fraunces
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Fraunces
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Fraunces
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Instrument Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Instrument Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-page: 48px
  section-gap: 120px
---

## Brand & Style

This design system embodies the intersection of architectural strength and interior refinement. It positions the brand as a premier authority in luxury renovation—balancing the structural reliability of a master builder with the aesthetic precision of a high-end designer. 

The visual style is **Craftsman-Minimalism**. It leverages heavy whitespace and structured layouts to convey organization, while incorporating tactile elements like fine paper grains and thin, technical borders to evoke the feeling of blueprints and physical materials. The goal is to evoke a sense of heritage and "built-to-last" quality, ensuring the user feels they are in the hands of a seasoned professional.

## Colors

The palette is rooted in tradition and prestige. 

- **Deep Navy (#0e2a4d):** Used as the primary anchor for text, navigation, and primary UI elements to instill trust and depth.
- **Rich Red (#dd2828):** Reserved for strategic accents, call-to-actions, and heritage markers. It provides a nod to the strength of the sister roofing company while maintaining a premium energy.
- **Gold/Cream (#f0d088):** A highlight color for decorative accents, dividers, and premium status indicators. 
- **Warm Off-white (#fbfaf6):** The primary canvas. This color should have a subtle, monochromatic grain texture applied as a background overlay to prevent the interface from feeling "digitally cold."

## Typography

The typographic hierarchy balances editorial elegance with technical precision. 

**Fraunces** is used for headlines to provide a high-end, bespoke character. Its variable weights should be used to create dramatic scale shifts on landing pages. **Instrument Sans** provides a neutral, modern clarity for long-form reading and interface descriptions. **JetBrains Mono** acts as the "craftsman's stamp," used for technical details, metadata, and labels to suggest the precision of an architect’s measurements.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model to maintain a sense of structured composition. The layout is built on a 12-column grid with generous 24px gutters.

Large section gaps (120px+) are encouraged to give high-end imagery room to breathe. Components should follow a strict 8px rhythmic scale. Margins are intentionally wide to frame the content like a piece of fine art or a high-end architectural portfolio.

## Elevation & Depth

Depth is achieved through **Low-Contrast Outlines** and **Tonal Layers** rather than heavy shadows. 

- **Structural Borders:** Elements are defined by 1px borders in a muted version of the Navy or Gold (#f0d088 at 30% opacity). This creates a "blueprint" aesthetic.
- **Surface Tiering:** Use subtle shifts in background tone (e.g., a slightly darker cream or a very light navy tint) to distinguish between the background and foreground containers.
- **Subtle Texture:** Apply a global noise/grain filter (approx. 2-3% opacity) to all surfaces to give the UI a tactile, material feel.

## Shapes

The shape language is **Soft (0.25rem)**. 

Corners are slightly blunted to feel approachable and refined, but they maintain a predominantly sharp, geometric profile to reflect the precision of construction and carpentry. Circular elements should be used sparingly and only for specific UI markers like iconography backdrops or specialized badges to avoid making the system feel too "bubbly."

## Components

### Buttons
Primary buttons use the Deep Navy background with Gold text. On hover, the border remains sharp while the background shifts slightly. Secondary buttons use a Rich Red outline with a transparent center, conveying heritage and action without overwhelming the composition.

### Input Fields
Inputs are defined by a bottom-border only or a very light 4-sided border, emphasizing a clean, architectural look. Labels use JetBrains Mono in a small, all-caps format positioned above the field.

### Cards
Cards feature a subtle grain texture and a refined 1px border. They should avoid heavy drop shadows, instead using a slight color lift on hover to indicate interactivity.

### Chips & Tags
Used for project categories (e.g., "Kitchen," "Historic"). These should be styled as "Technical Labels" using JetBrains Mono, enclosed in a thin Gold border.

### Progress Indicators
For renovation timelines, use a linear, thin-stroke indicator that feels like a measuring tool or a ruler, reinforcing the craftsman theme.