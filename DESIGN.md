---
name: Professional Utility
colors:
  surface: '#faf8ff'
  surface-dim: '#d9d9e5'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3fe'
  surface-container: '#ededf9'
  surface-container-high: '#e7e7f3'
  surface-container-highest: '#e1e2ed'
  on-surface: '#191b23'
  on-surface-variant: '#434655'
  inverse-surface: '#2e3039'
  inverse-on-surface: '#f0f0fb'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#515f74'
  on-secondary: '#ffffff'
  secondary-container: '#d5e3fc'
  on-secondary-container: '#57657a'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#d5e3fc'
  secondary-fixed-dim: '#b9c7df'
  on-secondary-fixed: '#0d1c2e'
  on-secondary-fixed-variant: '#3a485b'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#faf8ff'
  on-background: '#191b23'
  surface-variant: '#e1e2ed'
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
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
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
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
---

## Brand & Style
The brand personality is authoritative yet approachable, functioning as a high-performance productivity tool. It targets professionals, developers, and students who require reliable file transformations without visual clutter. 

The design style is **Corporate / Modern**, emphasizing utility and precision. It leverages a "Clean Productivity" aesthetic—prioritizing high legibility, logical information architecture, and a sense of technical capability. The interface should feel invisible, allowing the user's workflow to take center stage through a balanced use of white space and a systematic grid.

## Colors
The palette is rooted in "Trust Blue" (#2563eb), used strategically for primary actions and brand presence to evoke security and competence. "Slate Gray" (#475569) serves as the secondary color, providing a professional neutral for icons, secondary text, and borders.

The background uses a very light slate tint (#f8fafc) to provide subtle contrast against white surface cards, reducing eye strain during prolonged use. Success and error states use high-clarity green and red to ensure critical feedback is unmistakable in a utility context.

## Typography
Inter is used across all levels for its exceptional legibility and neutral, modern character. The type scale is designed to create a clear hierarchy between tool headers and instructional content. 

Display and large headlines utilize tighter letter spacing and heavier weights to feel "solid" and professional. Body text maintains a generous line height (1.5x) to ensure readability during complex configuration tasks. Label styles are used for metadata, file extensions, and button text, prioritizing clarity over decoration.

## Layout & Spacing
The design system employs a **Fixed Grid** approach for the main conversion interface to maintain focus, centering the utility within a maximum 1280px container. On desktop, a 12-column grid is used with 24px gutters.

Spacing follows a strict 4px (base) / 8px (step) scale. 
- **Mobile:** Single column, 16px side margins.
- **Tablet:** 8-column grid, 24px side margins.
- **Desktop:** 12-column grid, centered, with high-vertical padding (64px+) between major sections to emphasize the "Premium Productivity" feel through white space.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and **Ambient Shadows**. The application uses three primary elevation levels:
1.  **Flat (Level 0):** Background (#f8fafc), used for the main canvas.
2.  **Surface (Level 1):** Main content cards and tool areas. These use a white background and a very soft, highly diffused shadow (0px 4px 12px rgba(71, 85, 105, 0.08)) and a 1px border (#e2e8f0).
3.  **Raised (Level 2):** Hover states for interactive items and dropdowns. These use a more pronounced shadow (0px 10px 25px rgba(71, 85, 105, 0.12)) to indicate interactivity.

This creates a "stacked" effect where the conversion tools appear to sit cleanly on top of the workspace.

## Shapes
The shape language is "Rounded," utilizing a standard **8px (0.5rem)** radius for primary UI elements like buttons, input fields, and small cards. This radius strikes a balance between professional precision and modern friendliness. 

Large container cards or "drop zones" utilize **16px (1rem)** rounded corners to frame content more softly. Interactive elements like tags or file-type chips may use a fully rounded "pill" shape to distinguish them from functional inputs.

## Components
- **Buttons:** Primary buttons use a solid Trust Blue background with white text and a subtle 1px inner highlight on the top edge. Secondary buttons use a white background with a Slate Gray border.
- **Drop Zone:** The central file upload area features a dashed 2px border (#cbd5e1), a light blue tint on hover, and a clear "Plus" icon or brand-colored cloud icon.
- **Input Fields:** Use 1px #e2e8f0 borders, 8px radius, and a 2px Trust Blue ring on focus. Labels sit 4px above the field in `label-md` Slate Gray.
- **File List Items:** Horizontal rows with file icons, progress bars (Trust Blue), and "X" icons for removal. Use 1px bottom borders for separation.
- **Progress Bars:** Thin 4px height bars with rounded caps. The background is a light slate (#f1f5f9) and the fill is the primary blue.
- **Cards:** White surfaces with 16px padding and 16px rounded corners. Used for grouping tool settings or SEO content below the main app.