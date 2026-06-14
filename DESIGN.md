---
name: Botanist Field Guide
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#424843'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#727973'
  outline-variant: '#c2c8c1'
  surface-tint: '#466553'
  primary: '#163526'
  on-primary: '#ffffff'
  primary-container: '#2d4c3b'
  on-primary-container: '#99bca6'
  inverse-primary: '#accfb8'
  secondary: '#4c644e'
  on-secondary: '#ffffff'
  secondary-container: '#ceeacd'
  on-secondary-container: '#526a53'
  tertiary: '#352f1e'
  on-tertiary: '#ffffff'
  tertiary-container: '#4c4533'
  on-tertiary-container: '#bdb29c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c7ebd4'
  primary-fixed-dim: '#accfb8'
  on-primary-fixed: '#012113'
  on-primary-fixed-variant: '#2e4d3c'
  secondary-fixed: '#ceeacd'
  secondary-fixed-dim: '#b3ceb2'
  on-secondary-fixed: '#0a200e'
  on-secondary-fixed-variant: '#354c37'
  tertiary-fixed: '#ede1c9'
  tertiary-fixed-dim: '#d1c5ae'
  on-tertiary-fixed: '#211b0c'
  on-tertiary-fixed-variant: '#4d4634'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  display:
    fontFamily: Libre Caslon Text
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Libre Caslon Text
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Libre Caslon Text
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
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  caption:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style
The brand personality is that of a modern, digital herbarium—blending scientific rigor with the tactile, inviting warmth of a naturalist's field journal. The design system targets students and biology enthusiasts, evoking a sense of discovery, organic growth, and academic clarity.

The style is **Modern Naturalist**, a hybrid of **Minimalism** and **Tactile** design. It utilizes heavy white space and a structured grid to maintain didactic clarity, while employing soft textures, layered paper-like surfaces, and botanical motifs to create an immersive "scientific notebook" experience. The UI should feel intentional, quiet, and deeply rooted in the natural world.

## Colors
The palette is derived from the lifecycle of an angiosperm. 

- **Primary (Forest Green):** Used for primary navigation, high-level headers, and deep structural elements to provide an authoritative, scientific anchor.
- **Secondary (Sage):** Applied to active states, progress indicators, and subtle structural divisions.
- **Tertiary (Warm Beige):** Serves as the "paper" foundation for cards and notebook-style containers, differentiating them from the main background.
- **Neutral (Parchment):** The main background color, softer than pure white to reduce eye strain during long study sessions.
- **Accent (Sunlight Yellow):** Used sparingly for highlighting key botanical features, call-to-actions, or "New Discovery" badges.
- **Text:** A high-contrast dark charcoal-green to ensure maximum legibility for complex biological terminology.

## Typography
The typography system creates a rhythmic contrast between the historical authority of botany and modern accessibility.

- **Headings:** **Libre Caslon Text** provides an elegant, editorial feel reminiscent of classic botanical textbooks. It is used for taxonomy names (e.g., *Rosaceae*) and major section headers.
- **Body & Labels:** **Plus Jakarta Sans** offers a friendly, soft-geometric counterpoint. Its open counters and modern proportions ensure high legibility for dense scientific descriptions and interactive study tools.
- **Scientific Names:** Always render genus and species in italics within the body text.
- **Hierarchy:** Use the **Label-md** style for metadata like "Kingdom," "Clade," or "Order" to provide a clear systematic scanning experience.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy for desktop to maintain the "page" feel of a notebook, transitioning to a **Fluid Grid** for mobile.

- **Desktop (12-column):** Content is centered within a 1280px container. Use wide margins (40px) to allow for "marginalia"—side notes, small illustrations, or quick facts that sit outside the main text column.
- **Mobile (4-column):** Margins shrink to 16px. Vertical stacking is the priority, ensuring botanical diagrams are never smaller than 50% of the viewport width.
- **Rhythm:** An 8px base unit governs all spacing. Use **stack-lg** between major taxonomic sections and **stack-md** between paragraphs and their related image captions.

## Elevation & Depth
Depth is used to simulate the stacking of paper specimens and study cards.

- **Surface Layers:** The base background is the neutral parchment. Study cards and interactive modules use the Tertiary Beige with a very thin (1px) Forest Green stroke at 10% opacity.
- **Ambient Shadows:** Use soft, multi-layered shadows to give cards a "resting on a table" look. Shadows should have a slight green tint (#2D4C3B at 5% alpha) to keep them organic rather than grey/synthetic.
- **Interactive Depth:** When a user hovers over a plant family card, it should slightly lift (increase shadow spread) to mimic picking up a specimen.
- **Micro-elevation:** Buttons and input fields use a subtle inner-shadow when pressed to simulate a tactile, "squishy" notebook feel.

## Shapes
The shape language is organic and approachable, avoiding harsh 90-degree angles to reflect the curves found in nature.

- **Standard Elements:** Buttons, cards, and input fields use a **0.5rem (8px)** radius.
- **Illustrative Elements:** Image containers for botanical drawings should use **1rem (16px)** radius or occasional asymmetric rounding to feel more like hand-cut paper.
- **Floating Action Buttons:** Use a full pill-shape for navigation triggers or "Back to Top" controls.

## Components
- **Buttons:** Primary buttons are Forest Green with white text and a subtle 1px border. Secondary buttons use a Sage background with Forest Green text.
- **Botanical Cards:** These are the core of the experience. They feature a Tertiary Beige background, a large botanical illustration at the top, and a Label-style header for the family name.
- **Interactive "Field Notes":** Small, side-aligned callout boxes with a light brown "taped" visual effect at the top, used for interesting facts or "Did You Know?" prompts.
- **Lists:** Use custom bullet points shaped like small leaves or seeds in Sage Green.
- **Input Fields:** Search bars should be styled like a traditional label, using the Parchment background and a soft 1px border that darkens on focus.
- **Progress Bars:** For interactive study modules, use a "vine" metaphor where the bar grows with a small leaf icon at the tip.
- **Chips:** Used for "Traits" (e.g., *Dicot*, *Monocot*). These should be pill-shaped with Sage Green backgrounds and dark text.