---
version: alpha
name: Clicky Factory — Website
description: The public home of an industrial idle game by TMJ Games, using its gunmetal, brass, cream and teal identity.
colors:
  primary: "#46B9B1"
  secondary: "#D89E32"
  neutral: "#0C1110"
  surface: "#171B1B"
  surface-light: "#202525"
  on-surface: "#EEE4C5"
  muted: "#B7AF97"
  action-background: "#123D3B"
  action-hover: "#1B605B"
  line: "#625838"
typography:
  headline-display:
    fontFamily: Impact, Arial Narrow, sans-serif
    fontSize: 136px
    lineHeight: 0.82
    letterSpacing: 0.02em
  headline-mobile:
    fontFamily: Impact, Arial Narrow, sans-serif
    fontSize: 64px
    lineHeight: 0.82
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Impact, Arial Narrow, sans-serif
    fontSize: 38px
    letterSpacing: 0.02em
  headline-md:
    fontFamily: Impact, Arial Narrow, sans-serif
    fontSize: 30px
    letterSpacing: 0.02em
  body-lg:
    fontFamily: Arial Narrow, Roboto Condensed, Arial, sans-serif
    fontSize: 29px
    fontWeight: 400
    lineHeight: 1.35
  body-md:
    fontFamily: Arial Narrow, Roboto Condensed, Arial, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
  body-sm:
    fontFamily: Arial Narrow, Roboto Condensed, Arial, sans-serif
    fontSize: 16px
    fontWeight: 400
  label-md:
    fontFamily: Impact, Arial Narrow, sans-serif
    fontSize: 18px
    letterSpacing: 0.04em
  nav:
    fontFamily: Arial Narrow, Roboto Condensed, Arial, sans-serif
    fontSize: 14px
    letterSpacing: 0.08em
rounded:
  none: 0px
spacing:
  gutter: 20px
  feature-gap: 18px
  header-gap: 24px
  hero-gap: 40px
  feature-padding: 26px
  panel-padding: 38px
  section: 72px
  feature-section: 48px
  tablet-section: 36px
  mobile-section: 28px
  mobile-panel: 24px
  mobile-feature-padding: 20px
  navigation-target: 44px
  max-content: 1120px
  max-legal: 800px
components:
  page-canvas:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
  feature-panel:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.muted}"
    rounded: "{rounded.none}"
    padding: "{spacing.feature-padding}"
  status-panel:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.muted}"
    rounded: "{rounded.none}"
    padding: "{spacing.panel-padding}"
  contact-button:
    backgroundColor: "{colors.action-background}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
  contact-button-hover:
    backgroundColor: "{colors.action-hover}"
    textColor: "{colors.on-surface}"
  navigation-link:
    textColor: "{colors.muted}"
    typography: "{typography.nav}"
    height: "{spacing.navigation-target}"
omitted:
  - section: motion
    reason: Existing static pages have no animated transitions or motion timing tokens.
---

# Clicky Factory

## Overview

The website is the public introduction to the Clicky Factory industrial idle game. The visual identity is a retro factory control panel with gunmetal, cream lettering, brass detailing and teal emphasis. TMJ Games is the maker. The shared factory mark in `@clicky-factory-icon.png` is the real game icon. Its simple factory silhouette and metal border connect the web identity to the native game.

The site is a lightweight static introduction, support channel and privacy reference. The homepage establishes the production-chain premise, describes actual gameplay and communicates verified release availability. Current design values come from `@styles.css`, `@index.html`, `@support.html` and `@privacy.html`.

## Colors

- Gunmetal forms the canvas and raised panels. Warm cream is the main readable foreground, with muted warm text reserved for supporting information.
- Teal is the distinctive product accent, used for the second word of the game title and actionable controls. Brass marks industrial trim and brand emphasis.
- Existing layered background gradients and restrained metallic texture evoke the factory-console atmosphere. Use those finishes only where they serve the brand.
- Maintain readable text against the actual rendered surfaces, including gradient areas. Preserve the visibility of focus, hover and link states.
- The line token is intentionally kept for divider and panel borders; the current component schema has no border colour property.

## Typography

Impact and Arial Narrow provide the current compact, heavy display typography. Body text falls back through Arial Narrow, Roboto Condensed, Arial and sans-serif. The game title uses a two-line treatment with cream CLICKY and teal FACTORY, with a responsive 64–136px clamp; the title's hierarchy is part of the visual identity. The site uses a 18px base body size, with a larger responsive lead paragraph and shorter metadata. Keep legal and support content easy to read and retain clear heading hierarchy. A font change should be tested across platforms before adoption.

## Layout

The site uses a 1120px maximum-width column with 20px nominal side gutters. Desktop navigation sits beside the TMJ Games mark. The desktop hero uses a two-column grid containing the title, compact factory icon and production-chain introduction alongside a real gameplay capture. Three feature panels follow, then development status and support. At 900px and below, feature panels stack, with paired heading and copy within each tablet feature panel from 681px to 900px. The hero remains two columns on tablets with smaller lettering. At 680px and below, the hero stacks, navigation wraps and compact mobile spacing brings the gameplay capture and feature content earlier into view. Legal and support content uses a narrower 800px column. Keep the mobile text, icon and main call to action in a deliberate reading order. Avoid excessive whitespace that delays useful information. Check 320px through tablet and desktop widths, keyboard navigation, zoom and wrapping of headings, links and email addresses.

## Elevation & Depth

Subtle diagonal gradients, dark metal layers, thin brass-tinted borders and inset trim establish depth. The gameplay capture has a thin industrial frame and subtle dark shadow. Preserve the physical quality of a factory control surface while keeping surrounding pages restrained and content legible. Avoid decorative glow effects, floating glass surfaces and unnecessary layers.

## Shapes

Panels, buttons and layout dividers use sharp corners and thin lines. The actual app icon retains its existing 20% rounded treatment. Do not transfer that rounded icon silhouette to generic feature or text panels.

## Motion & Micro-interaction

The current website is static. Links and controls provide simple state changes, including teal navigation hover and a lighter teal contact button. Keyboard focus has an explicit 2px brass outline with a 3px offset, and navigation and footer links have a minimum 44px touch target height. Avoid requiring hover on touch devices. Use motion only if it directly supports orientation or interaction, with reduced-motion support.

## Voice & Content Strategy

Use concise, grounded language about the game. The player builds production chains, upgrades and automates factories, and earns permanent Blueprint Points. Keep verified availability, developer contact and privacy facts accurate. Use clear navigation names and actionable link labels. Remove decorative numbers or secondary descriptors only where they add no meaning. Never invent testimonials, company logos, player counts, store metrics or other proof. Support and policy pages follow familiar readable headings and direct contact information.

## Components

- The header links to the game, privacy policy and support. Preserve accessible navigation and the TMJ Games mark.
- The hero uses the real factory icon and distinctive wordmark, with a compact brand mark beside release availability, genre integrated into the introductory copy, and a responsive gameplay capture from the actual Android-sized Godot baseline (`@gameplay-early.webp`). The image has descriptive alternative text.
- Feature panels describe the production chain, automation and resetting stronger. Their industrial border and surface treatment are documented in the tokens. Feature headings and copy stand on their own without decorative ordinals.
- The development-status panel communicates actual release information and links to support with a single informative heading. Its contact button uses a dark teal surface and teal border.
- Support and privacy pages use ordinary semantic headings, lists and links within a narrower column. Keep their content and accessibility intact.

## Do's and Don'ts

- Do preserve the industrial palette, factory mark, factual messaging and three-page website functionality.
- Do use the real game imagery where it adds context and maintain a relationship with the native UI.
- Do audit rendered pages with the pinned Design Slop Cop CLI and review desktop and mobile screenshots, keyboard focus, contrast and overflow.
- Do document legitimate findings and intentional exceptions, including brand-related dark surfaces and two-colour title treatment.
- Don't add generic badges, testimonials, statistics, decorative numbering, gratuitous gradients or unrelated accent colours.
- Don't sacrifice readability, navigation, support access or Clicky Factory identity to improve an automated score.
