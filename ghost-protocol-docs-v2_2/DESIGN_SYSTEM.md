# GHOST Protocol — Design System
## Master reference for all UI generation (Google Stitch / Figma / v0 / Cursor)

---

## HOW TO USE THIS DOCUMENT

This file is the single source of truth for every visual decision in GHOST. Before generating any screen or component, read the relevant section. When prompting an AI design tool, paste Section 11 (prompt template) first, then your screen-specific prompt from PAGE_DESIGNS.md.

**Quick reference order:**
1. Section 2 — Mascot (Boo appears on almost every screen)
2. Section 3 — Colors (never guess a hex, always use these)
3. Section 4 — Typography (Georgia headlines, Calibri body, always)
4. Section 7 — Screen Moods (which background/palette per screen)
5. Section 11 — Prompt template (copy this before every Stitch prompt)

---

## 1. Brand Identity

**App name:** GHOST
**Full name:** GHOST Protocol
**Tagline:** "Dating apps solved matching. GHOST solves commitment."
**Tone:** Playful premium. Romantic but mischievous. Victorian ghost energy meets modern fintech. Never clinical. Never cold. Never corporate. Always a little mysterious and a little warm.
**Target feeling:** A charming Victorian antique shop that happens to have a Bloomberg terminal in the back room.

---

## 2. The Mascot — Boo

Boo is a warm ivory ghost with a deep crimson red top hat, a monocle on his right eye with a small dotted chain, and soft blush marks on his cheeks. His body is slightly rounded and pudgy. Victorian gentleman meets Casper. Not spooky — definitely cute.

Boo appears in corners, tooltips, empty states, loading states, celebration moments, and error states. Always small, charming, and contextual. He reacts to what is happening on screen.

### Boo's Four Expressions

**Expression 1 — Boo Neutral** (source image 1 — lavender background)
- Calm, observant, slightly curious
- Eyes: solid dark red oval shapes
- Mouth: none (closed, neutral)
- Monocle: positioned normally over right eye with dotted chain
- One small cream heart floating upper right
- Blush: two soft marks each cheek
- Source bg: dusty lavender #B99AB6
- USE ON: loading states, idle moments, profile browsing, discovery feed header, navigation

**Expression 2 — Boo Love** (source image 2 — blue-gray background)
- Smitten, joyful, heart-eyed
- Eyes: replaced with deep red heart shapes
- Monocle: has a tiny heart inside the lens
- Mouth: small happy curved smile
- Blush: pronounced, four marks visible
- Multiple small hearts floating around body
- Source bg: muted blue-gray #9FB4C7
- USE ON: successful match, bond honored, Blackjack 21 hit, signal returned, reputation milestone, Shield credit earned

**Expression 3 — Boo Thinking** (source image 3 — teal-gray background)
- Contemplative, slightly quizzical, strategic
- Eyes: normal ovals, one eyebrow slightly raised
- Monocle: small glint sparkle near the lens
- Mouth: small curved pondering line
- Source bg: deep teal-gray #4A7A7A
- USE ON: Risk Ladder climbing, Roulette spinning, waiting for bond acceptance, loading DeFi data, calculating score

**Expression 4 — Boo Surprised** (source image 4 — pale mint background)
- Wide-eyed shock or delight — ambiguously positive
- Eyes: large wide circles with white catch-light dots
- Eyebrows: raised up
- Monocle: slightly askew
- Mouth: small open O shape
- Raised eyebrow blush marks visible
- Source bg: pale mint #D7E8DF
- USE ON: Blackjack card deal, Bond Proposal received, Ghost payout reveal, any reveal moment

### Boo Sizing

| Context | Size |
|---------|------|
| Corner accent / nav decoration | 28–32px |
| Inline with chat or system message | 24px |
| Card corner | 36–40px |
| Empty state illustration | 80–100px |
| Celebration / hero moment | 120–140px |
| Landing page hero only | 160px |

### Boo Rendering Rules

- Always circular crop — never hard rectangle
- Shadow: `box-shadow: 0 4px 16px rgba(74, 16, 24, 0.18)`
- Source image backgrounds ARE part of the mascot circular frame — they are the fill color
- Never stretch or distort aspect ratio
- On dark wine backgrounds: Boo Love or Boo Surprised (source bgs show better)
- On light lavender/ivory backgrounds: all four expressions work

### Describing Boo in AI Prompts

> "A small cute ghost character with a warm cream/ivory body, deep crimson red top hat, monocle on his right eye with a small dotted chain, soft blush marks on his cheeks, slightly pudgy and rounded shape. Victorian gentleman but adorable. Not scary at all. [Add expression: heart-shaped eyes / wide surprised eyes / contemplative raised eyebrow / calm neutral expression]"

---

## 3. Color Palette

### Primary Brand Colors

| Token | Hex | Use |
|-------|-----|-----|
| `ghost-ivory` | `#FFF6E8` | Ghost body. Primary card bg. Text on dark. |
| `deep-red` | `#A5162A` | Primary accent. CTAs. Badges. Active states. |
| `red-button` | `#B91E32` | Button hover. Important highlights. |
| `wine-dark` | `#4A1018` | Dark screen backgrounds. Premium sections. |

### Background Colors

| Token | Hex | Mood | Use On |
|-------|-----|------|--------|
| `lavender-bg` | `#B99AB6` | Social, warm, romantic | Discovery feed, home screen, default app bg |
| `mauve-secondary` | `#C7A9C5` | Soft, playful | Secondary bg, game screens, cards on lavender |
| `pale-mint` | `#D7E8DF` | Calm, positive, success | Honor screen, positive outcomes |
| `blue-gray` | `#9FB4C7` | Data, finance, neutral | Bond screens, DeFi data, wallet info |
| `deep-teal` | `#3A5060` | Premium, serious | Treasury, advanced DeFi |
| `near-black-wine` | `#2A0D12` | Dramatic, final, consequential | Ghost resolution, dark payout screens |
| `dark-wine-card` | `#1F0A0E` | Dark card on dark bg | Cards inside wine-dark or near-black screens |
| `dark-navy` | `#1A1A2E` | Tech, deep DeFi | Treasury interior, advanced bond screens |

### Accent Colors

| Token | Hex | Use |
|-------|-----|-----|
| `blush-pink` | `#F28B8F` | Hearts, small decorative accents, floating elements |
| `peach-beige` | `#F2D9CB` | Subtle borders, card edges, dividers, input borders |
| `warm-cream` | `#FAF0E0` | Content cards, text areas, input fields, form backgrounds |
| `heart-white` | `#FFF9EE` | Heart accents, ghost body highlights |

### Semantic Colors

| Token | Hex | Use |
|-------|-----|-----|
| `honor-green` | `#1D9E75` | Successful dates, positive reputation, honor outcomes |
| `honor-green-bg` | `#D7E8DF` | Honor screen background, success state card fills |
| `ghost-red` | `#E24B4A` | Ghost events, failure, warning, loss states |
| `ghost-red-bg` | `#FCEBEB` | Ghost event card backgrounds |
| `shield-amber` | `#EF9F27` | Shield credits, pending states, timers, warnings |
| `shield-amber-bg` | `#FAEEDA` | Shield-related card fills |
| `bond-blue` | `#378ADD` | Bond value display, USDC amounts, Explorer links |
| `bond-blue-bg` | `#E6F1FB` | Bond data cards, wallet info areas |

### Text Colors

| Context | Hex | When |
|---------|-----|------|
| On any light bg (ivory/lavender/mint) | `#3A1A20` | Primary body copy, headings |
| Muted on light bg | `#6B3040` | Secondary info, timestamps, captions |
| On any dark bg (wine/near-black) | `#FFF6E8` | All text |
| Muted on dark bg | `#F2D9CB` | Secondary info on dark screens |
| On colored bg (blue-gray, teal) | `#4A1018` | Headings |
| USDC positive (money in) | `#1D9E75` | Honor green |
| USDC negative (money out) | `#E24B4A` | Ghost red |
| USDC neutral (display) | `#378ADD` | Bond blue |
| On-chain data, addresses | `#378ADD` | Bond blue, mono font |

### Forbidden Combinations

Never: red bg + red text. Never: lavender bg + lavender muted text. Never: wine-dark bg + dark text. Never: ivory text + ivory bg.

---

## 4. Typography

### Font Stack

```
Display / Headers: Georgia, Times New Roman, serif
Body / UI: Calibri, system-ui, -apple-system, sans-serif
Monospace: Consolas, Courier New, monospace
```

Georgia = all headlines, display numbers, USDC amounts, multipliers, stat numbers
Calibri = all body copy, labels, descriptions, captions, badge text, button text
Consolas = wallet addresses, transaction hashes, on-chain data only

### Type Scale

| Role | Font | Size | Weight | Color default |
|------|------|------|--------|--------------|
| Hero (landing only) | Georgia | 60–68px | 700 | `#FFF6E8` |
| Page Title | Georgia | 32–40px | 700 | `#4A1018` or `#FFF6E8` on dark |
| Section Title | Georgia | 22–26px | 700 | `#4A1018` |
| Card Title | Georgia | 18–20px | 700 | `#4A1018` |
| Tagline italic | Georgia | 13–15px | 400 italic | `#6B3040` |
| Body primary | Calibri | 15–16px | 400 | `#3A1A20` |
| Body secondary | Calibri | 13–14px | 400 | `#6B3040` |
| Caption | Calibri | 11–12px | 400 | `#B99AB6` |
| Badge text | Calibri | 9–11px | 700 | varies by badge |
| Button text | Calibri | 14–15px | 700 | `#FFF6E8` |
| USDC large display | Georgia | 36–52px | 700 | varies by state |
| USDC inline | Georgia | 18–22px | 700 | varies by state |
| Multiplier / stat | Georgia | 24–48px | 700 | `#A5162A` |
| Wallet address | Consolas | 11px | 400 | `#378ADD` |

### Typography Rules

- Headlines: sentence case only. Never ALL CAPS in display text.
- ALL CAPS only in very small badge labels (9–11px).
- USDC amounts: always 2 decimal places. Always +/– prefix for transactions.
- Wallet addresses: always truncate "XXXX...XXXX" (first 4, last 4). Never full address visible.
- Never center body paragraphs. Center only single-line labels and headings.
- Multipliers: always use × character (not x). "2.5×" in Georgia bold.

---

## 5. Spacing

Base unit: 8px.

| Token | Value | Use |
|-------|-------|-----|
| space-1 | 4px | Tight internal gaps, icon-to-label |
| space-2 | 8px | Between small elements |
| space-3 | 12px | Component internal, list gaps |
| space-4 | 16px | Card padding, standard gaps |
| space-5 | 20px | Section padding |
| space-6 | 24px | Large card padding, section headers |
| space-8 | 32px | Major section separation |
| space-10 | 40px | Between major content blocks |
| space-12 | 48px | Hero sections, celebration spacing |

### Border Radius

| Token | Value | Use |
|-------|-------|-----|
| radius-sm | 8px | Buttons, badges, inputs, small chips |
| radius-md | 12px | Small cards, tags, pills |
| radius-lg | 16px | Standard cards, modals, game cards |
| radius-xl | 20–24px | Large feature cards, profile cards |
| radius-2xl | 28–32px | Modal top corners, hero sections |
| radius-full | 9999px | Pill / circle — avatars, progress pills |

### Mobile Layout

Safe zones: Top 48px (status bar), Bottom 80px (nav + OS area), Sides 16px minimum.
Grid: Single column default. Max 2 columns on mobile. Never 3 columns.
Game screens: NO scroll — everything fits in viewport. This is a hard requirement.

---

## 6. Components

### Buttons

**Primary Red CTA:** bg `#A5162A`, text `#FFF6E8` Calibri 15px 700, no border, radius 8px, padding 14px 24px, height 52px. Hover: `#B91E32`. Active: scale(0.97).

**Secondary Outline:** bg transparent, text `#A5162A` Calibri 15px 600, border 1.5px `#A5162A`, radius 8px. Hover: bg `#FFF6E8`.

**Dark Button (wine-dark screens):** bg `#2A0D12`, text `#FFF6E8`, border 1px `#A5162A`, radius 8px.

**Danger:** bg `#FCEBEB`, text `#A32D2D`, border 1px `#E24B4A`, radius 8px.

**Circular icon button:** 48px (standard) or 56px (hero action). Primary: bg `#A5162A`, icon `#FFF6E8`. Secondary: outline `#A5162A`. Skip: outline `#E24B4A`. All: border-radius 50%.

### Inputs

bg `#FAF0E0`, border 1px `#F2D9CB`, radius 8px, padding 12px 16px, Calibri 15px `#3A1A20`, placeholder `#B99AB6`, height 48px. Focus: border 2px `#A5162A`. Label above: Calibri 12px `#6B3040`.

### Tier Badges (exact colors)

- Ghost Apprentice: bg `#F2D9CB`, text `#6B3040`
- Trusted Dater ✓: bg `#D7E8DF`, text `#085041`
- Verified Ghost: bg `#E1F5EE`, text `#0F6E56`
- Phantom Elite ✦: bg `#FAEEDA`, text `#633806`
All: Calibri 10–11px 700, padding 4px 10px, radius 999px.

### Bond Status Badges

- Proposed: bg `#F1EFE8`, text `#2C2C2A`
- Active: bg `#E6F1FB`, text `#042C53`
- Honored: bg `#E1F5EE`, text `#085041`
- Ghosted: bg `#FCEBEB`, text `#501313`

### Bottom Navigation

Height 64px + OS safe area. bg `#FFF6E8`, border-top 0.5px `#F2D9CB`. 4 tabs: Discover (ti-compass), Matches (ti-message-circle), Bonds (ti-lock), Profile (ti-user-circle). Active: `#A5162A` icon + label + 3px dot indicator. Inactive: `#B99AB6`.

### Bottom Sheet Modal

Slides up from bottom. bg `#FFF6E8` (light) or `#1F0A0E` (dark). Border-radius top 24px. Handle bar: 36×4px `#F2D9CB` centered. Max height 85vh. Backdrop: `rgba(74, 16, 24, 0.65)`.

---

## 7. Screen Mood Palette

| Screen | Background | Card bg | Primary text | Boo |
|--------|-----------|---------|-------------|-----|
| Landing page | `#4A1018` | `#FFF6E8` | `#FFF6E8` | Love |
| Onboarding / wallet connect | `#B99AB6` | `#FAF0E0` | `#3A1A20` | Surprised |
| Profile creation | `#FFF6E8` | `#FAF0E0` | `#3A1A20` | Neutral |
| Discovery feed | `#B99AB6` | `#FAF0E0` | `#3A1A20` | Neutral |
| Roulette reveal | `#4A1018` | `#FAF0E0` | `#FFF6E8` | Thinking |
| Risk Ladder | `#C7A9C5` | `#FAF0E0` | `#3A1A20` | Thinking |
| Blackjack finalists | `#B99AB6` | dark green table + `#FAF0E0` cards | `#3A1A20` | Surprised |
| Match celebration | dim overlay | `#FFF6E8` sheet | `#3A1A20` | Love |
| Chat screen | `#FFF6E8` | message bubbles vary | `#3A1A20` | Neutral |
| This or That game | `#D7E8DF` | `#FAF0E0` | `#3A1A20` | Love |
| Two Truths game | `#FFF6E8` | `#FAF0E0` | `#3A1A20` | Surprised |
| Date Planner game | `#9FB4C7` | `#FAF0E0` | `#4A1018` | Thinking |
| Bond Proposal | `#9FB4C7` | `#FAF0E0` + `#1F0A0E` | varies | Thinking |
| Active Bond / Timer | `#FFF6E8` | lavender→ivory gradient | `#3A1A20` | Neutral |
| Check-In (window open) | `#FFF6E8` | `#FAF0E0` | `#3A1A20` | Surprised |
| Honor resolution | `#D7E8DF` | `#FAF0E0` | `#085041` | Love (large) |
| Ghost resolution | `#2A0D12` | `#1F0A0E` | `#FFF6E8` | Surprised (large) |
| User profile | `#FFF6E8` | header `#4A1018` | header `#FFF6E8` | Neutral |
| Story feed | `#B99AB6` light | `#FAF0E0` | `#3A1A20` | Neutral |
| Ghost Shield subscription | `#4A1018` | `#FAF0E0` | `#FFF6E8` | Love |
| Treasury / DeFi | `#1A1A2E` | `#1F0A0E` | `#FFF6E8` | Thinking |

---

## 8. Animation Principles

Soft float. Organic and romantic. Never harsh, mechanical, or corporate.

| Element | Duration | Easing |
|---------|----------|--------|
| Boo idle float | 3s loop | ease-in-out, 4px travel |
| Screen entrance | 280ms | ease-out, slide 16px up + fade |
| Card entrance (stagger) | 300ms each, 40ms delay | ease-out, 12px up + fade |
| Bottom sheet open | 320ms | spring cubic-bezier(0.34, 1.56, 0.64, 1) |
| Roulette decelerate to stop | 1.5s | cubic-bezier(0.1, 0.7, 0.3, 1) |
| Ladder token rise per rung | 800ms | ease-in-out |
| Ladder crash fall | 400ms | ease-in (fast) |
| Blackjack card deal | 180ms per card | ease-out from right |
| Bond confirmed pulse ring | 600ms | ease-out, ring expands and fades |
| Payout count-up | 800ms | ease-out, 0 to final value |
| Match heart float | 1.2s | ease-out, rise 40px + drift + fade |

All animations must respect `prefers-reduced-motion: reduce` — instant state change fallback.

---

## 9. Iconography

Tabler Icons outline only. Never filled variants.

| Element | Icon | Color |
|---------|------|-------|
| Bond / Lock | ti-lock | `#378ADD` |
| Ghost event | ti-ghost | `#E24B4A` |
| Honor | ti-circle-check | `#1D9E75` |
| Shield | ti-shield | `#EF9F27` |
| Chat | ti-message-circle | `#A5162A` |
| Reputation | ti-star | `#EF9F27` |
| USDC | ti-coin | `#378ADD` |
| Timer | ti-clock | `#EF9F27` |
| Location | ti-map-pin | `#A5162A` |
| Discover (nav) | ti-compass | `#B99AB6` |
| Profile (nav) | ti-user-circle | `#B99AB6` |
| Wallet | ti-wallet | `#378ADD` |
| Warning | ti-alert-triangle | `#EF9F27` |
| External link | ti-external-link | `#378ADD` |
| Back | ti-arrow-left | `#4A1018` |
| Signal/flame | ti-flame | `#EF9F27` |
| Calendar | ti-calendar | `#A5162A` |
| Skip | ti-x | `#E24B4A` |
| Heart signal | ti-heart | `#1D9E75` |
| Game | ti-device-gamepad | `#A5162A` |

---

## 10. Decorative Elements

**Oval blobs:** Soft oval shapes at 15–25% opacity, bleeding from screen corners. Colors: `#B99AB6` lavender or `#A5162A` red (very transparent). Size 200–400px. Never centered — always corner-bleed.

**Floating hearts:** 8–16px hearts in `#F28B8F` blush and `#FFF9EE` ivory. Used on match celebration, honor resolution, landing page.

**Dot row:** 5 dots × 6px, 8px gaps, `#F28B8F` blush. Used as visual separator under GHOST title on landing.

**Dividers:** 0.5px `#F2D9CB` peach-beige. Always gossamer thin — never thick visible dividers.

**Ghost outline texture:** Very subtle ghost outline shapes at 4–5% opacity as background texture on game screens. Not visible as dominant element.

---

## 11. Standard Prompt Header for Google Stitch

Copy this exact block at the START of every Google Stitch prompt, then add the screen-specific prompt from PAGE_DESIGNS.md:

```
GHOST PROTOCOL DESIGN SYSTEM CONTEXT — read before generating:

This is a mobile dating app called GHOST (390px wide, iPhone 14 height 844px).
Visual style: playful premium, romantic, Victorian ghost theme meets modern fintech.

COLORS:
- Main accent/CTA: #A5162A (deep red)
- Primary card bg: #FAF0E0 (warm cream)
- Ghost ivory: #FFF6E8
- Dark premium bg: #4A1018 (wine dark)
- Text on light: #3A1A20
- Text on dark: #FFF6E8
- Honor/success: #1D9E75 (green)
- Ghost/failure: #E24B4A (red)
- USDC/bonds: #378ADD (blue)
- Shield/timer: #EF9F27 (amber)
- [BACKGROUND FOR THIS SCREEN: specify from design system]

TYPOGRAPHY:
- Headlines: Georgia serif, bold
- Body: Calibri sans-serif
- Crypto data: Consolas monospace
- USDC amounts always show 2 decimals with +/- sign

BUTTONS:
- Primary: #A5162A background, #FFF6E8 text, 8px radius, 52px height full-width
- Secondary: transparent bg, #A5162A border 1.5px and text

MASCOT:
- Small cute ivory ghost with deep red top hat and monocle (right eye, dotted chain)
- Soft blush cheek marks, pudgy rounded body, Victorian but adorable
- [EXPRESSION: specify from design system — neutral/love/thinking/surprised]
- Always circular crop, subtle shadow

CARDS: rounded 16–20px, warm cream #FAF0E0 background, peach-beige #F2D9CB border 0.5px
BOTTOM NAV: 4 tabs (Discover, Matches, Bonds, Profile), ivory bg, active tab in red

END DESIGN CONTEXT — specific screen prompt follows:
```
