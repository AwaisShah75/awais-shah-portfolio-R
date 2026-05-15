---
name: Obsidian Technical Portfolio
colors:
  surface: '#131314'
  surface-dim: '#131314'
  surface-bright: '#3a393a'
  surface-container-lowest: '#0e0e0f'
  surface-container-low: '#1c1b1c'
  surface-container: '#201f20'
  surface-container-high: '#2a2a2b'
  surface-container-highest: '#353436'
  on-surface: '#e5e2e3'
  on-surface-variant: '#c3c6d7'
  inverse-surface: '#e5e2e3'
  inverse-on-surface: '#313031'
  outline: '#8d90a0'
  outline-variant: '#434655'
  surface-tint: '#b4c5ff'
  primary: '#b4c5ff'
  on-primary: '#002a78'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#0053db'
  secondary: '#d2bbff'
  on-secondary: '#3f008e'
  secondary-container: '#6001d1'
  on-secondary-container: '#c9aeff'
  tertiary: '#ffb596'
  on-tertiary: '#581e00'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d2bbff'
  on-secondary-fixed: '#25005a'
  on-secondary-fixed-variant: '#5a00c6'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#131314'
  on-background: '#e5e2e3'
  surface-variant: '#353436'
  surface-card: '#121214'
  border-subtle: '#262626'
  text-muted: '#94A3B8'
  accent-glow: rgba(37, 99, 235, 0.15)
typography:
  display:
    fontFamily: Geist
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  technical-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.5'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1200px
  gutter: 32px
  section-padding: 120px
  grid-columns: '12'
---

## Brand & Style
The brand personality is authoritative, precise, and sophisticated, reflecting an expert in embedded systems and high-performance engineering. The design system targets technical recruiters, CTOs, and peer engineers who value clarity and technical depth over decorative fluff.

The aesthetic follows a **Minimalist-Technic** movement. It utilizes high-contrast typography, an ink-dark canvas, and restrained glassmorphic effects to create a sense of focused intelligence. By prioritizing intentional whitespace and structural alignment, the system avoids the "AI slop" aesthetic, opting instead for a "code-first" luxury feel that is both cutting-edge and timeless.

## Colors
The palette is built on a foundation of deep charcoals and rich blacks to reduce eye strain and provide a premium backdrop for technical content. 

- **Primary & Secondary:** Royal Blue (#2563EB) and Violet (#7C3AED) are used exclusively for interaction points, active states, and data visualization. They should never be used as large background fills.
- **Surface Strategy:** The deepest black (#0A0A0B) serves as the base layer, while the secondary charcoal (#121214) creates elevation for cards and modal elements.
- **Accents:** Use the blue-violet spectrum sparingly to highlight "Embedded Systems" logic or specific technical achievements.

## Typography
Typography is the primary vehicle for the "High-End Developer" identity. 

- **Headings:** Use **Geist** with tight tracking for a modern, architectural look. The "Display" style is reserved for the hero section and major project titles.
- **Body:** **Inter** provides high legibility for long-form project descriptions and technical documentation.
- **Technical/Mono:** **JetBrains Mono** is used for all code snippets, hardware specifications, and system architecture labels. This reinforces the "Embedded Systems" expertise.
- **Labels:** Use uppercase monospaced labels for metadata (e.g., "DATE // 2024") to lean into the technical engineering aesthetic.

## Layout & Spacing
The layout follows a strict **Fixed Grid** system for desktop to ensure a curated, editorial feel, transitioning to a fluid model for tablet and mobile.

- **Rhythm:** Use a base 8px spacing system. Section vertical padding should be generous (120px+) to allow the content to "breathe" and signal premium quality.
- **Technical Alignments:** Align labels and technical details to the grid lines. Use asymmetrical layouts (e.g., content spanning 8 columns with a 4-column sidebar for metadata) to create visual interest in a minimalist framework.
- **Mobile:** Collapse into a single-column layout with 24px horizontal margins. Reduce section padding to 64px.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Subtle Glassmorphism** rather than traditional drop shadows.

- **Surfaces:** Use `#121214` for elevated surfaces. Add a 1px solid border using `#262626` to define edges clearly against the deep black background.
- **Glassmorphism:** For floating cards or navigation bars, use a backdrop blur (20px) with a semi-transparent fill (`rgba(18, 18, 20, 0.8)`). 
- **The "Glow":** Instead of shadows, use extremely faint, large-radius radial gradients (blobs) of primary blue at 5% opacity tucked behind major cards to suggest a subtle "power" light source from the system hardware.

## Shapes
Shapes are disciplined and "Soft" (0.25rem - 0.75rem). While circular shapes may be used for status indicators or avatars, the majority of the UI (cards, buttons, inputs) uses subtle rounding. This creates a professional, industrial look that feels engineered rather than "bubbly" or consumer-grade.

## Components
- **Buttons:** Primary buttons use a solid `#2563EB` fill with white text. Secondary buttons are "Ghost" style: a `#262626` border that transitions to the primary color on hover.
- **Chips/Tags:** Small, monospaced text within a dark grey pill with a 1px border. Use these for tech stacks (e.g., `C++`, `RTOS`, `ARM`).
- **Cards:** No shadows. Use a 1px border (`#262626`). On hover, the border color should shift to the primary blue to indicate interactivity.
- **Input Fields:** Darker than the background (`#050505`), with a focus state that glows slightly with the primary blue border.
- **Code Blocks:** High-contrast syntax highlighting using the violet and blue palette. Use JetBrains Mono exclusively.
- **Project Timeline:** A vertical 1px line in `#262626` with primary blue nodes to represent career progression or system development lifecycles.