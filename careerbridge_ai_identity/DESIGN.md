---
name: CareerBridge AI Identity
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#464555'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#777587'
  outline-variant: '#c7c4d8'
  surface-tint: '#4d44e3'
  primary: '#3525cd'
  on-primary: '#ffffff'
  primary-container: '#4f46e5'
  on-primary-container: '#dad7ff'
  inverse-primary: '#c3c0ff'
  secondary: '#831ada'
  on-secondary: '#ffffff'
  secondary-container: '#9e41f5'
  on-secondary-container: '#fffbff'
  tertiary: '#00524b'
  on-tertiary: '#ffffff'
  tertiary-container: '#006c63'
  on-tertiary-container: '#81eddf'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#3323cc'
  secondary-fixed: '#f0dbff'
  secondary-fixed-dim: '#ddb8ff'
  on-secondary-fixed: '#2c0051'
  on-secondary-fixed-variant: '#6800b4'
  tertiary-fixed: '#89f5e7'
  tertiary-fixed-dim: '#6bd8cb'
  on-tertiary-fixed: '#00201d'
  on-tertiary-fixed-variant: '#005049'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  body-base:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  ai-score:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
    letterSpacing: -0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-max-width: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is built on a **Modern SaaS** aesthetic with **Glassmorphic** influences, specifically tailored for a high-stakes professional environment. It avoids the typical "educational" tropes in favor of a sophisticated, AI-driven executive feel. 

The visual narrative centers on "The Guided Path"—using subtle gradients and translucent layers to represent the clarity AI provides to a student's career trajectory. The emotional response is one of **calculated confidence** and **technological edge**. Surfaces are clean and expansive, utilizing high-quality whitespace to reduce cognitive load during complex career planning tasks.

## Colors

The palette is anchored by **Deep Indigo**, signaling stability and corporate readiness. **Purple** and **Teal** are used strategically as "Intelligence Accents" to highlight AI-driven data points, such as match scores or career recommendations.

For light mode, use `#F8FAFC` as the base canvas with white (`#FFFFFF`) surfaces to create subtle layered depth. In dark mode, transitions to `#0F172A` use elevation overlays to maintain contrast. AI-specific insights should always utilize a subtle indigo-to-purple gradient to distinguish machine-generated content from static data.

## Typography

This design system employs a dual-font strategy. **Geist** is used for headings, labels, and data visualizations to provide a precise, technical feel. **Inter** is used for all body copy and long-form descriptions to ensure maximum readability and a friendly, accessible tone for student users.

- Use **Display-LG** for primary dashboard greetings and hero sections.
- Use **AI-Score** specifically for the "Readiness Score" and "Match Score" numerical values.
- **Label-Caps** should be reserved for small metadata tags like "SKILL LEVEL" or "ESTIMATED TIME."

## Layout & Spacing

The design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. A 4px baseline shift ensures that all elements—especially AI data cards—align to a consistent rhythmic scale.

Layouts should favor high-density information centers (like career roadmaps) surrounded by generous outer margins. Use "Stack" variables to maintain vertical rhythm: `stack-md` for related elements within a card, and `stack-lg` to separate distinct sections of the dashboard.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** and **Glassmorphism**. 

1. **The Base:** The primary background layer.
2. **The Surface:** Pure white (light) or 5% lighter navy (dark) cards with a subtle 1px border (`#E2E8F0` or `#1E293B`).
3. **The AI Layer:** Elements containing machine-learning insights use a `backdrop-filter: blur(12px)` and a semi-transparent white/navy background (80% opacity).

Shadows should be "Ambient"—extremely diffused with a 10% primary color tint (Indigo) to make cards feel like they are floating on a bed of light rather than casting a heavy shadow.

## Shapes

The shape language is sophisticated and modern. While the system uses a standard `rounded-md` (8px) for inputs and small elements, **Main Cards** use an exaggerated `2xl` radius (24px) to create a distinct, friendly container for complex AI data.

Buttons use a medium "Soft" radius to appear clickable yet professional. Badges (Match Scores, Skills) are strictly pill-shaped to differentiate them from interactive buttons or navigational cards.

## Components

### AI Readiness & Match Scores
Visualized as circular progress rings using the Secondary Teal for high matches and Primary Indigo for moderate ones. The score value inside uses the `ai-score` typography token.

### AI Insight Boxes
Specialized containers for mentorship advice. These feature a left-hand "glow" border (2px width) using the Purple gradient and a subtle Glassmorphic background blur.

### Buttons
- **Primary:** Solid Indigo background with white text; slight scale-up on hover (1.02x).
- **Secondary:** Transparent with Indigo border; Teal text for "Success-oriented" actions.

### Skill Badges
Small, pill-shaped chips. If a skill is "AI-Verified," include a small 12px sparkle icon next to the text.

### Progress Indicators
Used for career path completion. A thin 4px track with a gradient fill. The completed segment should glow slightly using an outer shadow of the same color.

### Input Fields
Minimalist with 1px borders. On focus, the border transitions to Primary Indigo with a 4px soft outer glow (ring).