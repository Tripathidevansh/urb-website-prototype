# URB ENGINEERING — DESIGN BIBLE v1.0
# AI-READABLE MASTER REFERENCE
# Source: DESIGN.md + homepage build (urb-engineering-homepage.html)
# Scope: Every future page inherits this system exactly.

---

## 1. IDENTITY

brand_name: URB Engineering Private Limited
tagline: "Precision-Built. Industrial-Grade."
philosophy: Industrial Brutalism + Futuristic Minimalism
target_feel: Konecranes / ABB / Siemens Industrial — NOT Tesla / crypto / SaaS
audience: Factory owners, Procurement managers, Plant heads, EPC contractors, Govt buyers
tone: Confident, technical, specific, no hyperbole

---

## 2. COLOR PALETTE

### Primary
electric-orange:       #FF5C00   — CTAs, active states, key brand highlights ONLY. Use sparingly.
orange-dim:            #CC4900   — Button borders, hover darken state
orange-glow:           rgba(255,92,0,0.3)  — Focused button outer glow only

### Backgrounds (darkest to lightest)
deep-charcoal:         #0A0A0A   — Page background, hero, major dark sections
surface:               #131313   — Alternate section background
surface-low:           #181818   — Cards, panels, sidebars
surface-mid:           #212121   — Nested elements inside cards
surface-high:          #2A2A2A   — Highest elevation surface (modals, dropdowns)
surface-code:          #111111   — Inputs, code blocks, spec boxes

### Text
on-surface:            #E5E2E1   — Primary body text, headings
on-surface-dim:        #9A9693   — Secondary text, captions, labels, placeholders
stark-white:           #FFFFFF   — Max-contrast headings, hero H1 only

### Borders
glass-border:          rgba(255,255,255,0.08)  — Default card/container border
glass-border-hover:    rgba(255,92,0,0.30)     — Card hover border
glass-border-bright:   rgba(255,255,255,0.12)  — Elevated surface border
orange-border:         rgba(255,92,0,0.25)     — Orange-themed container borders

### Status / Semantic
success:               #27AE60
error:                 #C0392B
warning:               #E67E22
info:                  #2980B9

### RULES
- Never use white backgrounds anywhere.
- Never use gradients except: hero overlay (linear black fade), CTA section (radial orange tint).
- Orange used on max 10% of any screen area.
- No drop-shadows. Depth via border color + background tonal difference only.

---

## 3. TYPOGRAPHY

### Fonts
primary:    Manrope       — All headings, body, UI labels
mono:       JetBrains Mono — Technical specs, data points, badges, form labels, eyebrow tags

### Scale (use exactly these — no deviation)
display:    72px / weight 800 / lh 1.05 / ls -0.04em   — Hero H1 only
h1:         60px / weight 800 / lh 1.1  / ls -0.03em   — Page titles
h2:         44px / weight 700 / lh 1.2  / ls -0.02em   — Section headings
h3:         28px / weight 700 / lh 1.3  / ls -0.01em   — Card headings
h4:         18px / weight 700 / lh 1.4                 — Sub-headings, feature titles
body-lg:    18px / weight 400 / lh 1.7                 — Hero subtext, intro paragraphs
body:       16px / weight 400 / lh 1.7                 — Default body copy
body-sm:    14px / weight 400 / lh 1.6                 — Card descriptions
caption:    13px / weight 400 / lh 1.6                 — Secondary info, metadata
label:      12px / weight 500 / lh 1.0                 — Manrope UI labels
mono-label: 11px / weight 600 / lh 1.0 / ls 0.12em / uppercase — JetBrains Mono eyebrows, form labels
mono-data:  13px / weight 500                          — JetBrains Mono spec values
mono-badge: 10px / weight 600 / ls 0.1em / uppercase   — JetBrains Mono inside chips/badges

### Responsive scaling (clamp pattern)
display: clamp(44px, 6vw, 80px)
h1:      clamp(36px, 4.5vw, 60px)
h2:      clamp(28px, 3vw, 44px)
h3:      clamp(20px, 2vw, 28px)

### RULES
- Headlines: Manrope 700-800, tight letter-spacing
- Body: Manrope 400, standard tracking
- Anything technical (specs, capacities, certifications, form labels): JetBrains Mono
- Never mix more than 2 font families in one component
- Color hierarchy: stark-white > on-surface > on-surface-dim

---

## 4. GRID & LAYOUT

max-width:        1440px (centered, auto margins)
desktop-padding:  0 64px
tablet-padding:   0 32px
mobile-padding:   0 20px

grid-system:      12-column
gutter:           24px
breakpoints:
  mobile:  < 640px
  tablet:  640px – 1024px
  desktop: > 1024px

### Common column patterns
full-width:          grid-cols-1
two-equal:           grid-cols-2, gap-20 (1280px+), collapses to 1 on tablet
hero-split:          grid-cols[1fr, 440px], collapses to 1 on tablet
three-equal:         grid-cols-3, gap-20, collapses to 1 on mobile
four-equal:          grid-cols-4, gap-16, collapses to 2 on tablet, 1 on mobile
bento-featured:      grid-cols[1fr, 380px] + two-equal below
sidebar-content:     grid-cols[1fr, 2fr], gap-80

### RULES
- Always use max-width 1440px wrapper
- Never break out of grid on desktop
- Horizontal scroll only for marquee components (masked at edges)

---

## 5. SPACING

base-unit: 8px

### Section vertical padding
hero:           pt-0 pb-100px (full-vh)
major-section:  100px top + bottom
minor-section:  72px top + bottom
cta-band:       80px top + bottom

### Internal component spacing
section-header-to-content:  56px
card-padding:                24px (standard), 32px (feature card)
card-gap:                    16px (tight grid), 20px (standard grid)
inline-icon-to-text:         10–12px
stack-gap (features list):   20px
form-field-gap:              16px
button-padding:              14px 28px (standard), 10px 20px (small)

### Eyebrow-to-heading:   20px
### Heading-to-body:      16–24px
### Body-to-CTA:          32–40px

---

## 6. BUTTONS

### Primary
background:    #FF5C00
color:         #000000
font:          Manrope 14px weight 800
border:        1px solid #CC4900
border-radius: 4px
padding:       14px 28px
display:       inline-flex, align-items center, gap 10px
hover:         background #FF7A2E, translateY(-1px)
focus:         outline none, box-shadow 0 0 0 3px rgba(255,92,0,0.4)
active:        translateY(0)
icon:          Material Symbols Outlined, 18px, inline left

### Secondary
background:    transparent
color:         #FFFFFF
border:        1px solid rgba(255,255,255,0.20)
border-radius: 4px
padding:       14px 28px
font:          Manrope 14px weight 700
hover:         border-color rgba(255,255,255,0.5), background rgba(255,255,255,0.05)

### Small variant (nav CTA, card CTA)
same as primary/secondary but padding: 10px 20px, font-size 13px

### Text link CTA
color:         #FF5C00
font:          13px weight 700
icon:          arrow_forward 16px inline right
hover:         underline

### RULES
- One primary CTA per viewport view. Never two orange buttons side-by-side.
- All forms: primary submit button full-width.
- Success state: background #27AE60, border #27AE60, text "Submitted ✓"

---

## 7. CARDS

### Standard card
background:    #181818
border:        1px solid rgba(255,255,255,0.07)
border-radius: 6px
hover-border:  rgba(255,92,0,0.35)
hover:         translateY(-3px), transition 0.2s
padding:       24px (body only — images bleed full)
overflow:      hidden

### Feature card (Why URB, process steps)
same as standard + padding 32px all sides

### Orange-accent card (CTA card inside grid)
background:    rgba(255,92,0,0.06)
border:        1px solid rgba(255,92,0,0.20)
Same radius/padding as standard

### Stat float badge (over images)
background:    #FF5C00
color:         #000
padding:       20px 24px
border-radius: 4px
position:      absolute, bottom-right of parent image
font:          stat-num 28px weight 800, label JetBrains Mono 10px

### Location badge (over images)
background:    rgba(10,10,10,0.9)
border:        1px solid rgba(255,255,255,0.1)
backdrop-filter: blur(12px)
border-radius: 4px
padding:       12px 16px
position:      absolute top-left of parent image

### Image overlay gradient (product/project cards)
background: linear-gradient(to top, rgba(0,0,0,0.85) 0%, transparent 55%)
position: absolute, inset 0

### RULES
- No card drop-shadows ever.
- Images always aspect-ratio defined (16/10 product, 4/3 project, 16/9 featured).
- Object-fit: cover always.
- Card image sections: position relative, gradient overlay always present when text overlaps image.

---

## 8. PRODUCT/SPEC COMPONENTS

### Spec box (inside product cards)
background:    #111111
border:        1px solid rgba(255,255,255,0.06)
border-radius: 4px
padding:       14px
value:         JetBrains Mono 12px #FF5C00
label:         11px on-surface-dim, uppercase, letter-spacing 0.08em
grid:          3-column inside product card body

### Spec row (table-style inside sidebar cards)
display:       flex, space-between
padding:       8px 0
border-bottom: 1px solid rgba(255,255,255,0.05)
key:           color #9A9693, 12px
value:         JetBrains Mono #FF5C00, 12px
last row:      border-bottom none

### Tag/Badge (product category label)
font:          JetBrains Mono 10px weight 600, uppercase, letter-spacing 0.12em
color:         #FF5C00
border:        1px solid rgba(255,92,0,0.30)
border-radius: 2px
padding:       3px 8px
margin-bottom: 12px

### Feature chip (inside product card)
background:    rgba(255,92,0,0.08)
border:        1px solid rgba(255,92,0,0.20)
border-radius: 2px
padding:       4px 10px
font:          JetBrains Mono 11px #FF5C00, uppercase, letter-spacing 0.06em

### Standard chip (neutral, e.g. "PORT MOUNTED")
background:    #111111
border:        1px solid rgba(255,255,255,0.07)
border-radius: 2px
padding:       3px 8px
font:          11px #9A9693

---

## 9. ICONS

library:       Material Symbols Outlined (Google Fonts)
import:        https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@400,0

### Sizes
nav-icon:         20px
body-inline:      16–18px
feature-icon:     20px (inside 44x44 icon box)
contact-inline:   16px

### Icon box (feature icons)
width:         44px
height:        44px
border-radius: 4px
background:    rgba(255,92,0,0.10)
border:        1px solid rgba(255,92,0,0.20)
display:       flex, center center
icon-color:    #FF5C00

### RULES
- Never use icon libraries other than Material Symbols Outlined.
- Icons in body copy: always inline, color inherits or explicitly #FF5C00.
- Never use icon alone without label when meaning is ambiguous (B2B audience, not consumer app).

---

## 10. EYEBROW / SECTION LABELS

pattern:
  display:        inline-flex, align-items center, gap 8px
  pseudo ::before: width 20px, height 1px, background #FF5C00
  font:           JetBrains Mono 11px weight 600, uppercase, letter-spacing 0.12em
  color:          #FF5C00
  margin-bottom:  20px

usage: Every section heading must be preceded by an eyebrow label.
examples: "OUR CAPABILITIES", "INDUSTRIES SERVED", "WHY URB ENGINEERING", "FEATURED PROJECTS"

---

## 11. TEXTURE / BACKGROUND TREATMENT

### Blueprint dot-grid (signature element)
type:       radial-gradient dots
use on:     hero, industries, manufacturing, why-URB, final CTA sections
primary:    radial-gradient(circle, rgba(255,92,0,0.18) 1px, transparent 1px), size 32x32px
subtle:     radial-gradient(circle, rgba(255,255,255,0.04) 1px, transparent 1px), size 28x28px
purpose:    grounds digital UI in engineering/drafting context. Subtle — never visible as first thing noticed.

### Hero overlay
linear-gradient(120deg, rgba(10,10,10,0.96) 45%, rgba(10,10,10,0.55) 100%)
applied over hero background image (z-index above img, below content)

### CTA section overlay
background: linear-gradient(135deg, rgba(255,92,0,0.12) 0%, transparent 60%)
applied over blueprint-grid background

### Orange corner accent (hero)
position: absolute bottom-right
radial-gradient(circle at bottom right, rgba(255,92,0,0.18), transparent 70%)
width/height: 320px

### RULES
- Textures never compete with content. If readability drops, remove texture.
- Section alternation: #0A0A0A → #0E0E0E → #0A0A0A (never same bg twice in sequence)

---

## 12. IMAGE TREATMENT

format:        Real industrial photography preferred. Cranes, factories, engineers, installation sites.
avoid:         Generic stock (people shaking hands, laptop on desk, lightbulbs).
aspect ratios:
  hero-background:      16/9 or wider, full-bleed
  product-featured:     16/9
  product-standard:     16/10
  project-card:         4/3
  sidebar-card:         16/10
  manufacturing-main:   free, full-width of column
  horizontal-card-img:  200px wide, full-height of card, left-aligned

object-fit: cover always
border-radius: inherits parent card (6px)
border: none on images — parent container provides border

### Overlay requirement
All images with text overlaid MUST have a gradient overlay:
  linear-gradient(to top, rgba(0,0,0,0.85) 0%, transparent 55%)
  position: absolute inset-0

### Cool tone preference
Industrial photography should lean cool/desaturated to contrast with warm orange UI.
CSS filter: saturate(0.85) brightness(0.9) on hero background image is acceptable.

---

## 13. ANIMATION RULES

### Principle: Functional motion only. No decorative animations.

### Allowed animations
scroll-progress-bar:
  element: fixed top 0, height 2px, background #FF5C00
  driven by: window.scrollY / document.scrollHeight

counter-up (stat numbers):
  trigger: IntersectionObserver threshold 0.5
  duration: ~1200ms total (60 steps × 20ms interval)
  easing: linear step increments
  once: true (dataset.counted flag)

marquee (client logos):
  animation: translateX(0) → translateX(-50%)
  duration: 28s linear infinite
  pause on hover: animation-play-state paused
  mask: linear-gradient(to right, transparent, black 10%, black 90%, transparent)

card hover:
  transform: translateY(-3px)
  border-color: rgba(255,92,0,0.35)
  transition: 0.2s ease

button hover:
  background shift + translateY(-1px)
  transition: 0.15s

FAQ accordion:
  max-height: 0 → 300px
  transition: max-height 0.3s ease
  padding-bottom: 0 → 24px

scroll-line (hero):
  height 40px gradient line
  static decoration, no animation

### Forbidden
- Parallax effects
- Entrance animations (fade-in-on-scroll, slide-in)
- Auto-playing video
- Loader/splash screens
- Any animation that delays content visibility

---

## 14. NAVIGATION

### Desktop nav
position:       fixed, top 0, z-index 100
height:         72px
background:     rgba(10,10,10,0.92)
border-bottom:  1px solid rgba(255,255,255,0.07)
backdrop-filter: blur(16px)
max-width:      1440px inner wrapper
padding:        0 64px

logo:
  font: Manrope 16px weight 800, letter-spacing -0.02em, color #fff
  prefix: 8px orange dot (visual brand mark)

nav-links:
  font: 13px weight 600, color #9A9693
  gap: 32px
  hover: color #fff
  active: color #fff

CTA button (nav):
  btn-primary small (10px 20px, 13px font)
  always visible, rightmost element

### Mobile nav
hamburger: 22px wide, 3 bars, color #fff, shown < 1024px
mobile-menu:
  position: fixed, top 72px
  background: rgba(10,10,10,0.97)
  border-bottom: 1px solid rgba(255,255,255,0.07)
  padding: 24px 32px
  links: 15px weight 600, color #9A9693, gap 20px

### Scroll behavior
sticky: always fixed (never hides on scroll-down)
no nav-shrink animation on scroll

### Smooth scroll
all internal anchor links: scrollIntoView({behavior:'smooth', block:'start'})

---

## 15. SECTION ORDER (HOMEPAGE CANONICAL)

01. Hero              bg: #0A0A0A + blueprint-grid (orange)
02. Trust Metrics Bar bg: #131313
03. Clients Marquee   bg: #0E0E0E
04. Industries Served bg: #0A0A0A + blueprint-grid (subtle)
05. Product Categories bg: #0E0E0E
06. Manufacturing     bg: #0A0A0A + blueprint-grid (subtle)
07. Featured Projects bg: #0E0E0E
08. Why Choose URB    bg: #0A0A0A + blueprint-grid (subtle)
09. Engineering Process bg: #0E0E0E
10. Testimonials      bg: #0A0A0A + blueprint-grid (subtle)
11. FAQ               bg: #0E0E0E
12. Final CTA + Form  bg: #0A0A0A + blueprint-grid (orange) + CTA overlay
13. Footer            bg: #060606

alternation rule: #0A0A0A and #0E0E0E strictly alternate for visual section separation without hard borders.

---

## 16. TRUST METRICS BAR (component spec)

display: grid, 6 equal columns, 1px gap, bg rgba(255,255,255,0.06)
overflow: hidden, border-radius 4px
each cell: bg #131313, padding 28px 20px, text-center
last cell: bg #FF5C00 (ISO badge), text #000

stat-num: 32px weight 800, color #fff
stat-suffix: color #FF5C00
stat-label: JetBrains Mono 11px weight 600, uppercase, letter-spacing 0.1em, color #9A9693

mobile: grid 3-col or 2-col

---

## 17. FORMS

field background:  #111111
border:            1px solid rgba(255,255,255,0.10)
border-radius:     4px
padding:           10px 14px
font:              Manrope 14px color #fff
placeholder-color: #9A9693
focus-border:      #FF5C00 (JS: onfocus/onblur)
label:             JetBrains Mono 10px weight 600 uppercase letter-spacing 0.1em, color #9A9693
label-margin-bottom: 6px

select: same as input + appearance none

textarea: same as input, resize vertical

form container: bg #181818, border glass-border, border-radius 8px, padding 36px

submit button: btn-primary full-width, justify-content center

---

## 18. FOOTER

background: #060606
border-top: 1px solid rgba(255,255,255,0.07)
padding: 64px 64px 0

grid: 4 columns [2fr 1fr 1fr 1fr], gap 48px
section-label: JetBrains Mono 10px weight 600 uppercase letter-spacing 0.12em, color #fff
links: 13px color #9A9693, hover color #FF5C00, no underline, transition 0.15s
padding-bottom: 56px, border-bottom glass-border before copyright bar

copyright bar:
  padding: 24px 0
  flex space-between
  font: JetBrains Mono 10px color #9A9693 uppercase letter-spacing 0.08em

social icon buttons:
  36x36px, border glass-border, border-radius 4px
  icon: Material Symbols 16px, color #9A9693
  hover: color #FF5C00

cert badges in footer:
  ISO: bg rgba(255,92,0,0.10) border rgba(255,92,0,0.25)
  MSME: bg rgba(255,255,255,0.04) border rgba(255,255,255,0.08)
  font: JetBrains Mono 9px uppercase, letter-spacing 0.1em

---

## 19. WHATSAPP FAB

position: fixed bottom-right 28px z-index 90
size: 56x56px, border-radius 50%
background: #25D366
box-shadow: 0 4px 20px rgba(37,211,102,0.35)
hover: scale(1.08)
icon: WhatsApp SVG white fill 28px

---

## 20. PROCESS STEPS (component)

background: #181818, border glass-border, border-radius 6px, padding 32px
pseudo ::before: content attr(data-num), font JetBrains Mono 64px weight 600, color rgba(255,255,255,0.04), position absolute top-right
step label: JetBrains Mono 11px #FF5C00 uppercase letter-spacing 0.1em
heading: h4 #fff
body: 14px #9A9693

final step: bg rgba(255,92,0,0.05), border rgba(255,92,0,0.20) — signals completion

---

## 21. FAQ ACCORDION (component)

container: border-bottom 1px solid rgba(255,255,255,0.07) per item
question button: full-width, flex space-between, padding 24px 0, Manrope 16px weight 700, color #E5E2E1
icon element: 24x24px, ::before horizontal bar, ::after vertical bar, both #FF5C00 1.5px
open state: ::after rotates 90deg + opacity 0 (becomes minus)
answer: max-height 0 → 300px on open, padding-bottom 0 → 24px, p tag color #9A9693 15px lh 1.7

JS: toggle class 'open' on .faq-item, close all others first

---

## 22. TESTIMONIAL CARDS

background: #181818, border glass-border, border-radius 6px, padding 32px
stars: color #FF5C00, letter-spacing 2px, 14px, margin-bottom 16px
quote: color #E5E2E1, 15px italic, lh 1.7, margin-bottom 24px
attribution separator: border-top glass-border, padding-top 20px
avatar: 40x40px circle, bg #FF5C00, color #000, weight 800, 14px (initials)
name: 14px weight 700 #fff
title: 12px #9A9693

---

## 23. INDUSTRY CARDS

display: flex column, align flex-start
padding: 28px 24px, gap 12px
background: #181818, border glass-border, border-radius 6px
hover: border rgba(255,92,0,0.35), background #1E1E1E
icon box: 44x44px (spec in section 9)
heading: h4 #fff
desc: 13px #9A9693 lh 1.6
CTA link: flex row, gap 6px, color #FF5C00, 13px weight 600, arrow_forward icon 16px

---

## 24. SCROLL INDICATOR (hero bottom)

display: flex column, align center, gap 6px
label: JetBrains Mono 10px uppercase #9A9693
line: width 1px, height 40px, background linear-gradient(to bottom, rgba(255,92,0,0.6), transparent)
position: absolute bottom-32px left-50% translateX(-50%)

---

## 25. IMPLEMENTATION NOTES FOR AI AGENTS

stack: HTML + Tailwind CDN + vanilla JS (no framework required for landing page)
font-import: Google Fonts — Manrope 400,500,600,700,800 + JetBrains Mono 500,600
icon-import: Material Symbols Outlined from Google Fonts
tailwind-config: extend colors with exact hex values above
responsive-strategy: mobile-first with desktop overrides via grid class swaps
JS-requirements: scroll-bar, counter-up (IntersectionObserver), FAQ toggle, mobile menu toggle, smooth scroll
no-dependencies: no React, no Vue, no build step required
images: Unsplash industrial photography acceptable as placeholder (industrial/factory/crane queries)

### Token quick-reference for CSS variables
--col-orange:      #FF5C00
--col-bg:          #0A0A0A
--col-surface:     #181818
--col-text:        #E5E2E1
--col-text-dim:    #9A9693
--col-border:      rgba(255,255,255,0.08)
--col-orange-border: rgba(255,92,0,0.25)
--font-sans:       'Manrope', sans-serif
--font-mono:       'JetBrains Mono', monospace
--radius-card:     6px
--radius-btn:      4px
--radius-badge:    2px

---
END OF DESIGN BIBLE v1.0
