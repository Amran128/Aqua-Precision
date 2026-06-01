---
name: Hydro-Tech Elite
colors:
  surface: '#10131a'
  surface-dim: '#10131a'
  surface-bright: '#363940'
  surface-container-lowest: '#0b0e14'
  surface-container-low: '#191c22'
  surface-container: '#1d2026'
  surface-container-high: '#272a31'
  surface-container-highest: '#32353c'
  on-surface: '#e1e2eb'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e1e2eb'
  inverse-on-surface: '#2e3037'
  outline: '#8b90a0'
  outline-variant: '#414755'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e69'
  primary-container: '#4b8eff'
  on-primary-container: '#00285c'
  inverse-primary: '#005bc1'
  secondary: '#aac7ff'
  on-secondary: '#003064'
  secondary-container: '#3e90ff'
  on-secondary-container: '#002957'
  tertiary: '#c2c1ff'
  on-tertiary: '#1800a7'
  tertiary-container: '#8382ff'
  on-tertiary-container: '#140094'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#d6e3ff'
  secondary-fixed-dim: '#aac7ff'
  on-secondary-fixed: '#001b3e'
  on-secondary-fixed-variant: '#00468d'
  tertiary-fixed: '#e2dfff'
  tertiary-fixed-dim: '#c2c1ff'
  on-tertiary-fixed: '#0c006b'
  on-tertiary-fixed-variant: '#332dbc'
  background: '#10131a'
  on-background: '#e1e2eb'
  surface-variant: '#32353c'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.03em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 44px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.15em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
  bento-gap: 16px
---

## Brand & Style

The design system establishes a "Precision Engineering" aesthetic for the high-end residential plumbing sector. It moves away from traditional trade tropes—distressed textures and heavy tool imagery—in favor of a **SaaS-inspired, hyper-modern interface** that signals innovation and reliability.

The visual direction is **Futuristic Minimalism**, utilizing a dark-mode-first environment to evoke a sense of premium service and exclusivity. The interface relies on depth created through light-refraction, subtle glows, and atmospheric gradients that mimic the clarity of water and the precision of modern infrastructure. This approach positions the brand as a 2026 technology company that happens to specialize in luxury plumbing.

## Colors

The palette is anchored by **Deep Midnight Navy (#0B0E14)**, providing a sophisticated, low-fatigue backdrop that allows high-contrast elements to pop. 

- **Primary Electric Blue:** Used exclusively for interactive elements, "Smart" indicators, and critical calls to action.
- **Atmospheric Accents:** Subtle shifts between sapphire and cobalt gradients represent flowing water and modern technology.
- **Typography & UI Lines:** We utilize a pure White for headlines and high-opacity greys for secondary text, ensuring maximum legibility against the dark canvas.
- **AI Glows:** A 20% opacity Electric Blue is used for soft background blurs behind bento containers to guide the eye toward "Smart Home" features.

## Typography

This design system utilizes a tiered typography strategy to balance "High-Tech" with "High-Touch."

**Sora** is the display choice—a geometric sans-serif with a futuristic rhythm, perfect for conveying precision and premium value. **Inter** handles the functional heavy-lifting for descriptions and body copy, ensuring the experience remains grounded and professional. Finally, **JetBrains Mono** is used sparingly for technical labels, measurements, and "System Status" indicators (e.g., pipe pressure, diagnostic alerts), reinforcing the smart-home expertise of the brand.

Tracking should be kept tight on large headlines to maintain a cinematic feel, while body copy requires standard tracking for effortless readability.

## Layout & Spacing

The layout follows a **Hybrid Bento-Box System** within a 12-column grid. Services and case studies are housed in modular, asymmetrical containers that reflow intelligently based on screen size.

- **Desktop:** Generous 80px side margins provide a "gallery" feel. Use an 8px baseline grid to ensure consistent vertical rhythm between glass containers.
- **Bento Logic:** Content should be grouped into cards with a standard 16px gap. Large cards span 8 columns, while supporting data cards span 4 columns.
- **Mobile:** Elements collapse into a single column, but maintain the "floating card" aesthetic with 20px side margins and increased vertical padding to emphasize depth.

## Elevation & Depth

Depth is the primary differentiator of this design system. It is achieved through **Glassmorphism** and multi-layered shadows:

1.  **Base Layer:** The Deep Midnight background.
2.  **Atmospheric Layer:** Soft, large-radius radial gradients (#007AFF at 5% opacity) that sit behind the bento grid.
3.  **The Glass Layer:** Cards use a semi-transparent background (`rgba(255, 255, 255, 0.03)`) with a `40px` backdrop blur. 
4.  **The Stroke:** Every card has a 1px subtle border. Use a linear gradient for the stroke (top-left: white at 15% opacity, bottom-right: white at 5% opacity) to simulate light hitting the edge of a glass pane.
5.  **3D Effect:** On hover, cards should subtly scale (1.02x) and increase their drop-shadow spread, with a faint blue outer glow to simulate an active electronic state.

## Shapes

The shape language is sophisticated and controlled. We use **Rounded (0.5rem / 8px)** as the base radius for standard inputs and small buttons. Larger bento-box containers and hero imagery use **rounded-xl (1.5rem / 24px)** to soften the tech-heavy aesthetic and make the UI feel approachable and modern.

Buttons are never fully pill-shaped; they remain "Soft-Rectangles" to maintain a professional, architectural tone. Icons should follow a 2px stroke weight with rounded terminals to match the typography.

## Components

### Buttons
- **Primary:** Solid Electric Blue with white text. Apply a very subtle inner-glow (1px) to the top edge for a 3D effect.
- **Secondary:** Glass-button style. Transparent background with a 1px white border (10% opacity) and heavy backdrop-blur.

### Bento Cards
- Each card must feature a "Technical Label" in the top-left corner using the JetBrains Mono font.
- Content should be vertically centered. Use high-quality, cinematic photography with a desaturated blue tint to maintain visual harmony.

### Input Fields
- Dark backgrounds (`#14171D`) with a 1px border that glows Primary Blue when focused. Labels should be floating and use the `label-caps` style.

### Status Indicators
- Used for "Emergency Availability." A pulsing neon blue dot with a three-tier shadow ring to create a "breathing" light effect.

### 3D Visuals
- Use high-fidelity renders of plumbing hardware (faucets, pipes, smart meters) floating within the glass cards, utilizing actual 3D shadows that cast onto the background layer of the card.