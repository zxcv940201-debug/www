---
name: Calligraphy Greenway Lifestyle System
colors:
  surface: '#fafaf5'
  surface-dim: '#dadad5'
  surface-bright: '#fafaf5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4ef'
  surface-container: '#eeeee9'
  surface-container-high: '#e8e8e3'
  surface-container-highest: '#e3e3de'
  on-surface: '#1a1c19'
  on-surface-variant: '#414941'
  inverse-surface: '#2f312e'
  inverse-on-surface: '#f1f1ec'
  outline: '#717971'
  outline-variant: '#c1c9bf'
  surface-tint: '#3a6847'
  primary: '#325f3f'
  on-primary: '#ffffff'
  primary-container: '#4a7856'
  on-primary-container: '#cbfed4'
  inverse-primary: '#a1d2aa'
  secondary: '#705d00'
  on-secondary: '#ffffff'
  secondary-container: '#fcd400'
  on-secondary-container: '#6e5c00'
  tertiary: '#565656'
  on-tertiary: '#ffffff'
  tertiary-container: '#6e6e6e'
  on-tertiary-container: '#f2f2f2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bcefc5'
  primary-fixed-dim: '#a1d2aa'
  on-primary-fixed: '#00210d'
  on-primary-fixed-variant: '#225031'
  secondary-fixed: '#ffe16d'
  secondary-fixed-dim: '#e9c400'
  on-secondary-fixed: '#221b00'
  on-secondary-fixed-variant: '#544600'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#fafaf5'
  on-background: '#1a1c19'
  surface-variant: '#e3e3de'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.08em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
  margin: 24px
---

## Brand & Style

This design system captures the intersection of nature and urban culture found in Taichung’s Park Lane area. The brand personality is **welcoming, curated, and vibrantly artistic**. It targets a demographic of locals and travelers who appreciate high-quality food, outdoor leisure, and modern aesthetics.

The visual style is a blend of **Minimalism and Contemporary Editorial**. It utilizes generous whitespace (the "Urban Sand" canvas) to allow photography and typography to breathe, while using bold blocks of "Park Green" and "Sunny Yellow" to create energy. The "slightly artistic" vibe is achieved through a deliberate mix of structured layouts and expressive typographic scales, mimicking the layout of a premium lifestyle magazine.

## Colors

The color palette is grounded in the natural and architectural environment of the Calligraphy Greenway. 

- **Primary (Park Green):** Represents the lush greenery of the park. It is used for primary actions, navigation headers, and as a strong structural anchor.
- **Secondary (Sunny Yellow):** Inspired by the sun-drenched paths and the vibrant energy of the neighborhood. This is an accent color used sparingly for high-visibility highlights, badges, and call-to-actions.
- **Tertiary (Black):** Sourced from the brand profile to provide high-contrast grounding for typography and decorative strokes.
- **Neutral (Urban Sand):** Used as the primary background color instead of pure white to give the interface a warmer, more tactile, and sophisticated feel.

## Typography

This design system uses a dual-typeface approach to balance character with readability. 

**Epilogue** is used for headlines to provide a geometric, editorial, and slightly artistic flair. It should be set with tight letter-spacing for large displays to create a bold, modern look. 

**Plus Jakarta Sans** is used for body text and labels. Its friendly, rounded terminals provide a welcoming and contemporary feel that ensures high legibility for restaurant menus and lifestyle articles. For a cohesive localized experience in Taichung, pair these with Noto Sans TC for Traditional Chinese characters, maintaining the weight relationships defined above.

## Layout & Spacing

The layout follows a **Fixed Grid** model for desktop and a fluid model for mobile. A 12-column grid is utilized to create diverse layouts that mimic magazine spreads—allowing for asymmetrical placement of images and text blocks to enhance the "artistic" feel.

Spacing is based on an 8px rhythmic scale. Large "xl" vertical spacing should be used between major sections to emphasize the clean, minimalist aesthetic. Content should be centered within a 1280px container on large screens to maintain a curated, boutique browsing experience.

## Elevation & Depth

To maintain a "modern and clean" feel, this design system avoids heavy, muddy shadows. Depth is communicated through **Tonal Layers** and **Low-contrast Outlines**.

- **Surface Levels:** The base level is "Urban Sand." Elevated elements like cards or modals use pure white (#FFFFFF). 
- **Outlines:** Instead of shadows, use 1px solid borders in #000000 at 10% opacity or "Park Green" at 15% opacity to define boundaries.
- **Interactive Depth:** Only the most critical interactive elements (like primary buttons) may use a very soft, diffused ambient shadow tinted with "Park Green" to suggest a subtle lift from the page.

## Shapes

The shape language is **Rounded**, reflecting the organic paths of the Greenway and the friendly nature of the food and lifestyle industry. 

Standard components (inputs, cards, small buttons) use a 0.5rem (8px) radius. Larger layout containers or prominent image cards use "rounded-xl" (1.5rem / 24px) to create a soft, inviting frame. This consistency in curvature balances the sharp geometric typography of the headlines.

## Components

- **Buttons:** Primary buttons are solid "Park Green" with white text. Secondary buttons use a "Park Green" outline. Floating Action Buttons (FABs) or special highlights use "Sunny Yellow" with black text for maximum vibrance.
- **Chips & Tags:** Small, pill-shaped markers used for food categories or neighborhood spots. Use "Park Green" at 10% opacity for the background with a solid "Park Green" label.
- **Cards:** Cards use a pure white background with a "rounded-xl" corner radius. They should feature a 1px soft border rather than a shadow. Use "Urban Sand" for the card footer or meta-information area.
- **Input Fields:** Clean, minimal fields with an "Urban Sand" background and a bottom-border that transitions to "Park Green" on focus.
- **Lists:** Use generous vertical padding (16px+) between list items with a 1px "Urban Sand" divider to maintain the clean, airy aesthetic.
- **Specialized Components:**
    - **Greenway Maps:** Custom styled map markers using the "Sunny Yellow" accent.
    - **Lifestyle Gallery:** A masonry-style grid for local photography to enhance the artistic vibe.