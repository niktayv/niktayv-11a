---
name: Niktayv Editorial Vivid
colors:
  surface: '#f5faf8'
  surface-dim: '#d6dbd9'
  surface-bright: '#f5faf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f5f2'
  surface-container: '#eaefed'
  surface-container-high: '#e4e9e7'
  surface-container-highest: '#dee4e1'
  on-surface: '#171d1c'
  on-surface-variant: '#3d4947'
  inverse-surface: '#2c3130'
  inverse-on-surface: '#edf2f0'
  outline: '#6d7a77'
  outline-variant: '#bcc9c6'
  surface-tint: '#006a61'
  primary: '#00685f'
  on-primary: '#ffffff'
  primary-container: '#008378'
  on-primary-container: '#f4fffc'
  inverse-primary: '#6bd8cb'
  secondary: '#545f73'
  on-secondary: '#ffffff'
  secondary-container: '#d5e0f8'
  on-secondary-container: '#586377'
  tertiary: '#924628'
  on-tertiary: '#ffffff'
  tertiary-container: '#b05e3d'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#89f5e7'
  primary-fixed-dim: '#6bd8cb'
  on-primary-fixed: '#00201d'
  on-primary-fixed-variant: '#005049'
  secondary-fixed: '#d8e3fb'
  secondary-fixed-dim: '#bcc7de'
  on-secondary-fixed: '#111c2d'
  on-secondary-fixed-variant: '#3c475a'
  tertiary-fixed: '#ffdbce'
  tertiary-fixed-dim: '#ffb59a'
  on-tertiary-fixed: '#370e00'
  on-tertiary-fixed-variant: '#773215'
  background: '#f5faf8'
  on-background: '#171d1c'
  surface-variant: '#dee4e1'
typography:
  display-2xl:
    fontFamily: Inter
    fontSize: 96px
    fontWeight: '800'
    lineHeight: '1.0'
    letterSpacing: -0.04em
  display-xl:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.03em
  display-xl-mobile:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-caps:
    fontFamily: Inter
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
  container-max: 1280px
  gutter-desktop: 48px
  gutter-mobile: 24px
  section-padding: 120px
  section-padding-mobile: 64px
---

## Brand & Style

This design system is a high-performance evolution of editorial aesthetics, optimized for a personal brand that demands authority and clarity. It blends the structural rigor of modernist Swiss design with a "Vivid Contrast" approach—utilizing deep blacks and saturated teals to create a visual rhythm that feels both cinematic and professional.

The style is **Minimalist-Impactful**. It leverages aggressive whitespace and massive typography to guide the reader's eye, punctuated by moments of intense color. The emotional response is one of confidence and precision; it positions the individual as an expert curator and creator through a "Digital Broadsheet" experience.

## Colors

The palette is built on extreme tonal ranges to ensure maximum legibility and visual punch.

- **Primary Teal (#0D9488):** Used as the brand's heartbeat. It should be applied to primary actions, key highlights, and active states.
- **Secondary Slate (#1E293B):** Provides the "editorial" weight. Used for headers, sub-headings, and structural elements where high contrast is required.
- **Accent Indigo (#4F46E5):** A specialized "utility" color reserved strictly for inline links and interactive text cues.
- **Neutrals:** The background is a stark, crisp white (#FFFFFF), while surfaces for cards or asides use a soft gray (#F8FAFC) to provide subtle depth without breaking the clean aesthetic.
- **Footer (#0F172A):** A heavy, dark anchor that signals the end of the content journey.

## Typography

This design system relies on a single, high-performance sans-serif (Inter) to maintain a systematic and utilitarian feel. The hierarchy is driven by dramatic scale shifts rather than font variations.

- **Display Type:** Massive, bold weights with tight letter-spacing are used for "Hero" statements. These should often bleed across the layout.
- **Editorial Body:** Generous line heights (1.6) ensure long-form readability. Use the `body-lg` for intros and `body-md` for standard prose.
- **Labels:** Small, uppercase labels with increased letter-spacing serve as metadata markers or category tags, providing a structured "data" look.

## Layout & Spacing

The layout philosophy follows a **Fixed-Grid Editorial** model. On desktop, content is contained within a 1280px max-width, but "Hero" images and background surfaces are encouraged to bleed to the edges of the viewport to create a cinematic effect.

- **Spacious Gutters:** 48px gutters on desktop create a premium, "breathable" feel.
- **Section Rhythm:** Vertical rhythm is aggressive; use `section-padding` (120px) to separate different content themes, forcing the user to focus on one idea at a time.
- **Editorial Columns:** Long-form text should ideally occupy a 6-column or 8-column center-aligned span (approx 700-800px) to maintain optimal line length for readability.

## Elevation & Depth

This design system rejects traditional shadows in favor of **Tonal Layering** and **High-Contrast Outlines**.

- **Surfaces:** Use #F8FAFC to differentiate secondary content blocks from the main #FFFFFF background.
- **Borders:** Instead of shadows, use 1px solid borders in the neutral-gray range or the primary teal to define interactive zones.
- **The "Punch-Out":** When an element requires focus (like a modal or a primary CTA), use a solid black or dark slate background to "punch out" from the white canvas, creating immediate depth through contrast rather than lighting.

## Shapes

The design uses a **Soft (0.25rem)** roundedness level. This subtle rounding prevents the interface from feeling "sharp" or "hostile" (like pure Brutalism) while maintaining the architectural structure of the layout.

Larger containers (like cards or hero images) should stay consistent with the `rounded-lg` (0.5rem) token to maintain a modern, app-like polish without becoming playful or bubbly.

## Components

- **Buttons:** Primary buttons should be solid Teal (#0D9488) with white text, no shadows, and 4px rounded corners. Use a 10px horizontal padding scale for an elongated, premium look.
- **Cards:** Background #F8FAFC with a 1px border (#E2E8F0). No shadows. Card titles should use the `headline-md` equivalent.
- **Links:** Inline links must be Indigo (#4F46E5) with a subtle 1px underline that disappears on hover.
- **Input Fields:** Crisp white backgrounds with a 1px Slate (#1E293B) border that thickens to 2px Teal (#0D9488) on focus.
- **Chips/Tags:** Use the `label-caps` style inside a light teal tint or soft gray background for metadata like "Year" or "Category."
- **Editorial Pull-Quotes:** Large-scale Teal text, left-aligned with a thick vertical bar on the left, used to break up long-form articles.
