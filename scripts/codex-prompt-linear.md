# Codex Prompt: Build a Local Business Landing Page (Linear Design)

You are building a local business landing page for "Brighton Plumbing Co." using the **Linear design system**.

## Files to Create
Create a single file: `templates/linear.html`

## Content (same as Stripe reference)
- Business: Brighton Plumbing Co. — Trusted Local Plumbers in Brighton
- Phone: 01273 555 123
- Address: 42 Preston Road, Brighton, BN1 6HN
- Email: hello@brightonplumbing.co.uk
- Rating: 4.9, 280+ Reviews
- Hero headline: "Brighton's most trusted plumbing service"
- Hero subtitle: "Professional plumbing, heating, and emergency repairs for homes and businesses across Brighton & Hove. Available 24/7."
- 6 services: Emergency Repairs, Bathroom Fitting, Boiler Services, Plumbing Repairs, Central Heating, Drainage Solutions
- 4 why-us features: Rapid Response, Transparent Pricing, Guaranteed Work, Local & Trusted
- 3 testimonials from Sarah K (Hove BN3), James M (Brighton BN1), Rachel P (Brighton BN2)
- CTA: "Need a plumber? We're here."
- Footer with "Website by Cloud Hak" credit linking to cloud-hak.com
- Mobile sticky CTA bar at bottom with call button

## Linear Design System — Apply These EXACT Tokens

### Colors
- Page background: `#08090a` (near-black)
- Panel backgrounds: `#0f1011`
- Card/elevated surfaces: `#191a1b`
- Primary text: `#f7f8f8` (NOT pure white)
- Secondary text: `#d0d6e0`
- Muted text: `#8a8f98`
- Brand accent: `#5e6ad2` (CTAs only)
- Accent interactive: `#7170ff`
- Accent hover: `#828fff`
- Borders: `rgba(255,255,255,0.05)` (subtle) to `rgba(255,255,255,0.08)` (standard)
- Button ghost bg: `rgba(255,255,255,0.02)` to `rgba(255,255,255,0.05)`
- Success green: `#27a644`

### Typography
- Font: Inter Variable with Google Fonts CDN: `https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap`
- Font stack: `'Inter', system-ui, -apple-system, sans-serif`
- Mono: `'JetBrains Mono', ui-monospace, monospace`
- OpenType features: `font-feature-settings: "cv01", "ss03"` on ALL text elements
- Signature weight: 510 (map to 500 in Google Fonts)
- Hero headline: 48px, weight 500, letter-spacing -1.056px, line-height 1.1
- Section headings: 32px, weight 400, letter-spacing -0.704px
- Card titles: 20px, weight 590 (use 600), letter-spacing -0.24px
- Body: 16px, weight 400, line-height 1.5
- Small text: 14-15px

### Components
- Buttons: 6px border-radius, ghost style with translucent backgrounds
- Primary CTA: `#5e6ad2` background, white text
- Cards: `rgba(255,255,255,0.02)` bg, `1px solid rgba(255,255,255,0.08)` border, 8px radius
- Hover: increase background opacity slightly
- Nav: dark sticky, subtle bottom border
- Hero: large stats card with the same stats as Stripe (15+ Years, 5k+ Jobs, 4.9 Rating, 24/7)
- Testimonial cards on dark surface
- CTA banner: brand indigo gradient
- Contact section: dark with map embed
- Footer: darkest bg, multi-column

### Layout
- Max-width: 1200px
- 8px spacing grid
- 3-col service grid → 1-col mobile
- 2-col feature grid → 1-col mobile
- 3-col testimonials → 1-col mobile
- Responsive at 768px and 480px

### Sections (in order)
1. Navbar (sticky, dark)
2. Hero (headline + stats card)
3. Trust bar (3 trust items)
4. Services (6 cards in 3-col grid)
5. Why Us (4 features, dark section with `#0f1011` bg)
6. Testimonials (3 cards)
7. CTA Banner (indigo gradient)
8. Contact (info + map)
9. Footer (multi-column)
10. Mobile sticky CTA

### CRITICAL RULES
- This is a DARK theme. The entire page uses dark backgrounds.
- NEVER use pure `#ffffff` as text — always `#f7f8f8`
- ALL borders must be semi-transparent white, never solid dark
- Brand indigo (#5e6ad2) is ONLY for CTAs and interactive elements, NOT decorative
- Apply font-feature-settings "cv01", "ss03" on the body/root so all text inherits it
- Keep button backgrounds translucent (rgba white at 0.02-0.05), not solid
- The hero "why us" section should use a slightly different dark bg than the page bg
- Include fade-in animation via IntersectionObserver (same as Stripe template)
- Include smooth scrolling
- The mobile sticky CTA should have dark bg matching the theme

Build the complete, production-ready HTML file with all CSS and JS inline. Make it beautiful.
