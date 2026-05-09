# GHOST Protocol — Page & Game Designs
## Ready-to-paste prompts for Google Stitch, v0, Figma AI, or Cursor

---

## HOW TO USE THIS FILE

Every section below is a self-contained screen prompt.

**Step 1:** Copy the Standard Prompt Header from DESIGN_SYSTEM.md Section 11.
**Step 2:** Fill in the [BACKGROUND] and [EXPRESSION] placeholders in that header.
**Step 3:** Paste the full "STITCH PROMPT" from the screen you want below the header.
**Step 4:** Submit to Google Stitch.

For best results, add at the end of every prompt:
> "Render as a clean mobile UI mockup with realistic content. No placeholder lorem ipsum. Use the actual copy and numbers shown. Make it feel like a real app screenshot, not a wireframe."

---

## SCREEN 1 — Landing Page (Marketing)

**Background for header:** `#4A1018` wine-dark
**Boo expression:** Love (heart eyes)

### STITCH PROMPT:

Design a mobile marketing landing page (390×844px) for GHOST — a dating app where both people post a commitment deposit before a date.

FULL SCREEN BACKGROUND: Deep wine #4A1018.

DECORATIVE BLOBS: Soft dusty lavender oval #B99AB6 at 20% opacity bleeding from top-left corner. Soft red oval #A5162A at 15% opacity bleeding from bottom-right corner.

HERO SECTION (top 55% of screen):
- Ghost mascot centered: warm ivory ghost with red top hat, heart-shaped eyes (love expression), monocle, blush marks. Size 160px circular. Gentle soft glow behind it: radial gradient rgba(165,22,42,0.3) 120px radius.
- Tiny cream hearts (4–5 total, 10–16px) floating scattered around the mascot.
- Below mascot, 5 small blush-pink dots in a row (6px each, 8px apart) as a decorative separator.
- Large headline: "GHOST" in Georgia bold 64px warm ivory #FFF6E8, letter-spacing 12px.
- Below headline: Georgia italic 18px peach #F2D9CB, two lines centered:
  "Dating apps solved matching."
  "GHOST solves commitment."

FEATURES ROW (3 rounded cards side-by-side, each 108px wide, 80px tall):
- Card bg: #FFF6E8, rounded 12px.
- Card 1: lock icon (blue #378ADD, 22px) top center + "Mutual Bond" Calibri 11px bold #3A1A20 bottom.
- Card 2: shield icon (amber #EF9F27, 22px) + "Ghost Shield".
- Card 3: star icon (green #1D9E75, 22px) + "On-Chain Rep".
- 12px gaps between cards.

CTA SECTION:
- Primary button: full width minus 32px margins, height 56px, radius 28px (pill), background #A5162A. Text "Start Playing →" Calibri 16px 700 ivory.
- Below (12px gap): secondary outline button same width, 48px height, radius 24px, border 1.5px #FFF6E8, text #FFF6E8 "How it works →".
- Below (16px gap): caption Calibri 11px #B99AB6 centered "No credit card. Connect a Solana wallet in 30 seconds."

FOOTER: Thin line 0.5px #A5162A across bottom. Text centered: "👻 GHOST Protocol · Solana" Calibri 9px #B99AB6.

---

## SCREEN 2 — Onboarding: Wallet Connect

**Background:** `#B99AB6` lavender
**Boo expression:** Surprised (wide eyes)

### STITCH PROMPT:

Design mobile onboarding step 2 of 3 for GHOST dating app: connecting a Solana wallet. 390×844px.

BACKGROUND: Dusty lavender #B99AB6. Soft ivory oval blob at 15% opacity bleeding from top-right.

PROGRESS INDICATOR: Row of 3 dots centered, 12px each, 10px gaps. Dot 1: outline only, peach #F2D9CB. Dot 2: filled deep red #A5162A (current step). Dot 3: outline only. Below dots: tiny text Calibri 10px #6B3040 "Step 2 of 3".

MASCOT SECTION: Ghost mascot with wide surprised eyes (heart-eyed if possible, else wide open), 96px circular, centered. Frame: pale mint #D7E8DF background inside circle, thin red border 1.5px. Below mascot: 4 small sparkle lines radiating outward in peach #F2D9CB (decorative, subtle, 12px length each).

HEADLINE + BODY: Georgia bold 28px #4A1018 centered: "Your wallet is your identity."
Body Calibri 15px #6B3040 centered max 300px: "GHOST uses your Solana wallet to post bonds, earn reputation, and receive payouts. We never hold your keys."

WALLET OPTION CARDS (stacked, 16px side margins, 12px gaps between):

Card 1 (Privy — recommended):
- bg #FAF0E0, border 0.5px #F2D9CB, rounded 16px, padding 16px, shadow 0 2px 12px rgba(74,16,24,0.08).
- Left: purple circle 44px bg #6366F1, "P" white Calibri 18px bold inside (Privy placeholder).
- Center: "Privy Embedded Wallet" Georgia 14px bold #3A1A20 + below it "Best for new users — ready in 10 seconds" Calibri 12px #6B3040.
- Right: "RECOMMENDED" badge — green #1D9E75 bg, white Calibri 9px 700, rounded pill.

Card 2 (Phantom):
- Same card style. Left: purple gradient circle, phantom logo placeholder.
- "Phantom" Georgia 14px bold + "Already have a Solana wallet" Calibri 12px.
- No recommendation badge.

Card 3 (Backpack):
- Same style. "Backpack" + "Solana's mobile-first wallet."

SKIP: Bottom, centered. Calibri 13px #6B3040 underlined: "I'll connect later →"

---

## SCREEN 3 — Profile Creation

**Background:** `#FFF6E8` ivory
**Boo expression:** Neutral

### STITCH PROMPT:

Design the profile setup screen for GHOST dating app. 390×844px. This is where a new user fills in their dating profile.

BACKGROUND: Warm ivory #FFF6E8.

HEADER: Back arrow left (ti-arrow-left 20px #4A1018). Centered: "Create your profile" Georgia bold 22px #4A1018. Right: "3 of 4" Calibri 12px #B99AB6.

PHOTO UPLOAD SECTION (centered):
- Large rounded square 160×160px, dashed border 2px #F2D9CB, rounded 24px, bg white.
- Inside: ghost outline icon 36px #B99AB6 centered + below it "Add photo" Calibri 13px #B99AB6.
- Below large square: two smaller squares side-by-side, 72×72px each, same dashed style, 8px gap.
- Caption below: Calibri 11px #B99AB6 centered "Your best photo goes first".

FORM FIELDS (stacked, 12px gaps, 16px side margins):
- Field: label "What should we call you?" Calibri 12px #6B3040 above. Input field cream bg #FAF0E0, border #F2D9CB, rounded 8px, height 48px. Placeholder "Display name" Calibri 15px #B99AB6.
- Field: label "Age". Input, number keyboard, same style.
- Textarea: label "Something true about yourself (optional)". 4 lines tall. Character counter "0/300" bottom-right inside, 11px #B99AB6.

INTEREST TAGS: Section label "Your vibe" Calibri 12px #6B3040. Tag grid wrapping layout. Each tag: pill shape, rounded 999px, padding 8px 16px, Calibri 13px. Unselected: bg transparent, border 1.5px #A5162A, text #A5162A. Selected: bg #A5162A, text #FFF6E8. Tags: Coffee lover, Night owl, Foodie, Adventure, Homebody, Gym, Art, Books, Music, Travel.

BOTTOM: Fixed above safe area. Primary red button full width "Continue →" 52px.

---

## SCREEN 4 — Discovery Feed (Main Home)

**Background:** `#B99AB6` lavender
**Boo expression:** Neutral (32px, header right corner)

### STITCH PROMPT:

Design the main discovery feed for GHOST dating app after daily Roulette has been completed. 390×844px.

BACKGROUND: Dusty lavender #B99AB6.

STATUS BAR TOP (inside safe zone): Right-aligned chip — bg #FFF6E8, border 1px #A5162A, rounded pill, padding 5px 12px. Content: wallet icon (ti-wallet 14px blue #378ADD) + " 24.50 USDC" Calibri 12px 700 #3A1A20.

APP HEADER (below status bar): Left: "GHOST" Georgia bold 24px #4A1018. Right: Boo Neutral mascot 32px circular, subtle shadow.

TODAY'S POOL BANNER: Centered pill, bg #FFF6E8 at 60% opacity, rounded 999px, padding 6px 16px. Text: Calibri 12px #4A1018 "👻 Today's pool · 12 profiles · resets in 4h 23m".

MAIN PROFILE CARD (16px side margins, rounded 20px, shadow 0 4px 24px rgba(74,16,24,0.12)):
- Card bg: #FAF0E0.
- PHOTO AREA: 280px tall, rounded top 20px. Show a young woman's blurred portrait photo. Over photo, bottom-left: name "Sofia, 26" Georgia bold 18px white with text shadow. Over photo, bottom-right: "Risk Taker" archetype badge (#A5162A bg, #FFF6E8 text, 10px 700, pill). Over photo, top-right: "Trusted Dater ✓" tier badge (#D7E8DF bg, #085041 text, pill).
- CARD BODY (16px padding):
  - Bio excerpt: "Certified overthinker, salsa dancer, and firm believer that coffee should be taken seriously." Calibri 14px #3A1A20, 2 lines max.
  - Divider: 0.5px #F2D9CB.
  - Location row: ti-map-pin 14px #A5162A + "Santurce · 2.1 km" Calibri 13px #6B3040.
  - Reputation bar: thin 6px bar full-width. Fill #1D9E75 at 87% width. "Score 87" right-aligned Calibri 11px #6B3040.

ACTION ROW (below card, centered, 16px gap between):
- Left: circular 48px outline button, border 1.5px #E24B4A. X icon (ti-x) #E24B4A 20px. (Skip)
- Center: circular 56px filled button, bg #A5162A. Up-arrow icon #FFF6E8 24px. (Play Risk Ladder — primary action)
- Right: circular 48px outline button, border 1.5px #1D9E75. Heart icon (ti-heart) #1D9E75 20px. (Send signal)

SECOND CARD (partial): Just the top 32px of the next card peeking below — shows photo top edge and name, indicating scroll.

BOTTOM NAV: ivory #FFF6E8 bar, 4 tabs, Discover active (red icon + red dot indicator).

---

## SCREEN 5 — Date Roulette (Daily Reveal)

**Background:** `#4A1018` wine-dark
**Boo expression:** Thinking (inside the wheel center)

### STITCH PROMPT:

Design the daily Date Roulette screen for GHOST dating app. This screen appears once every 12 hours as a ritual to reveal today's match pool. 390×844px.

FULL SCREEN BACKGROUND: Deep wine #4A1018. Soft dusty lavender oval #B99AB6 at 20% opacity bleeding from top-right. Soft red oval at 15% opacity bleeding from bottom-left.

TOP SECTION:
- "Your daily pool" Calibri 11px #B99AB6 italic centered, below status bar.
- Georgia bold 32px #FFF6E8 centered: "Spin to reveal today's matches."
- Calibri 13px #F2D9CB italic centered: "Every 12 hours. Who showed up today?"

ROULETTE WHEEL (dominant element, 280px diameter, centered):
- Circular wheel divided into 18 sections, alternating: 8 sections deep red #A5162A, 9 sections near-black #2A0D12, 1 section small green #1D9E75.
- Thin ivory #FFF6E8 lines (0.5px) separating each section.
- Outer ring: ivory #FFF6E8 border 2px. Small diamond shapes at 12, 3, 6, 9 o'clock positions.
- The wheel appears mid-spin: slight motion blur rendered on outer 20px of wheel (smeared colors indicating rotation).
- Center hub: circular disc 44px diameter, bg #FFF6E8. Inside: Boo Thinking mascot 28px.
- Above wheel at 12 o'clock: small ivory triangle pointer 8px wide pointing downward.

SPIN BUTTON (40px below wheel):
- Circular button 72px, bg #A5162A. Box shadow: 0 6px 24px rgba(165,22,42,0.5).
- Inside: text "SPIN" Georgia bold 16px #FFF6E8.
- Below button: "Tap to reveal" Calibri 13px #B99AB6.

LEGEND (bottom of screen, 24px above safe area):
- 3 small colored dots with labels, centered with 20px gaps.
- Red dot #A5162A + "Red = 12 profiles" Calibri 11px #F2D9CB.
- Black dot #2A0D12 (outlined ivory) + "Black = 18 profiles".
- Green dot #1D9E75 + "Green = 24 premium".

---

## SCREEN 5B — Date Roulette (After Spin — Result State)

### STITCH PROMPT:

Design the post-spin result state for GHOST Date Roulette. Same background as Screen 5 but the wheel has stopped and the result is shown. 390×844px.

Wheel is now STOPPED. The pointer is aligned to a BLACK section. No motion blur.

RESULT REVEAL SECTION (replaces spin button):
- Large result chip centered: bg #2A0D12, border 1.5px #FFF6E8, rounded 16px, padding 16px 24px.
- Inside: "BLACK" Georgia bold 32px #FFF6E8 + below "18 profiles unlocked" Calibri 14px #F2D9CB.
- Below chip: Boo Love mascot 48px floating.

COUNTDOWN CHIP: Below Boo. Ivory chip: Calibri 12px #4A1018 "Next spin in 4h 23m" with small clock icon.

CTA BUTTON: Full width red button "See today's matches →" 52px, slides in from bottom.

---

## SCREEN 6 — Risk Ladder Game

**Background:** `#C7A9C5` mauve
**Boo expression:** Thinking (small, card corner)

### STITCH PROMPT:

Design the Risk Ladder game screen for GHOST dating app. The user is actively playing Risk Ladder to pursue a specific profile. 390×844px.

BACKGROUND: Muted mauve #C7A9C5. Soft wine-dark oval at 15% opacity bottom-left.

TOP BAR:
- Left: ti-arrow-left back button.
- Center: circular profile photo 32px (blurred young woman) + "Sofia, 26" Georgia 15px bold #4A1018.
- Right: "GAME 2" badge — #A5162A bg, #FFF6E8 text, pill.

PROFILE PREVIEW CARD (top section, 100px tall, rounded 16px, bg #FAF0E0, 16px side margins):
- Left half: blurred portrait photo, 50% opacity frosted effect. Lock icon (ti-lock 20px #378ADD) centered over the photo.
- Right half: name "Sofia, 26" Georgia 14px bold #3A1A20. Below: "Trusted Dater ✓" tier badge. Below: "Risk Taker" archetype badge.
- Label above right section: Calibri 10px #B99AB6 "Cash out to unlock →".

THE LADDER (center of screen, dominant element, 52px top margin below profile card):
Vertical ladder structure, centered. Total height 240px. 3 rungs from bottom to top.

Each rung: horizontal ivory #FAF0E0 bar, 220px wide, 8px tall, rounded 4px. Rungs separated by 64px gaps.

Rung labels (right side of each rung):
- Rung 1 (bottom): "1.5×" Georgia bold 18px #4A1018
- Rung 2: "3.0×" Georgia bold 18px #4A1018
- Rung 3 (top): "5.0×" Georgia bold 18px #4A1018

Unlock labels (left side of each rung), Calibri 10px #6B3040:
- 1.5×: "Standard signal"
- 3.0×: "Priority signal"
- 5.0×: "Platinum access"

Crash labels (tiny, below each rung above 1.5×, right-aligned, Calibri 9px #E24B4A):
- 3.0× rung: "15% crash"
- 5.0× rung: "50% crash"

THE CLIMBING TOKEN (positioned at 3.0× — rung 2, mid-climb):
- Round token 30px. Ivory #FFF6E8 background. Border 2px #A5162A. Inside: Boo Thinking expression 18px.
- Glow ring: 8px blur shadow rgba(165,22,42,0.35) around the token.
- Dashed dotted trail below token showing path climbed: vertical dotted line #F2D9CB from bottom rung up to current position.

ACTION AREA (fixed bottom, above nav):
- Amber warning bar (thin 28px): bg #FAEEDA, border-top 1px #EF9F27. ti-alert-triangle 14px amber + "Crash risk is increasing" Calibri 11px #633806.
- Primary button full width 52px: #A5162A bg "Cash Out at 3.0×" Calibri 15px bold #FFF6E8. (Updates dynamically)
- Secondary outline button below: "Risk Up → (50% crash)" Calibri 13px #A5162A.

BOTTOM NAV: standard.

---

## SCREEN 7 — Blackjack Finalists

**Background:** `#B99AB6` lavender
**Boo expression:** Surprised (small, card table corner)

### STITCH PROMPT:

Design the Blackjack Finalists screen for GHOST dating app. The user plays one Blackjack hand per finalist to determine who gets Bond Proposal priority. 390×844px.

BACKGROUND: Dusty lavender #B99AB6. Very faint ghost outline pattern at 4% opacity scattered as texture.

HEADER (centered):
- "GAME 3" badge top-right, red pill.
- Georgia bold 26px #4A1018: "Your Top 3 Finalists"
- Calibri 13px #6B3040 italic: "Best hand wins priority. Hit 21 and win a free Shield credit."

FINALIST CARDS ROW (horizontal, 3 cards, 16px side margins, 10px gaps):

Each finalist card (104px wide, 148px tall, rounded 16px, bg #FAF0E0):
- Profile photo circular 52px, centered top, border 1.5px #A5162A.
- Name Georgia 13px bold #3A1A20 below photo.
- Tier badge tiny pill below name.
- Bottom: "94% match" Calibri 11px #1D9E75.
- Bottom section (below card body divider): card display area. Show: two face-down playing card backs (dark wine #4A1018 with tiny ghost outline pattern). 20px wide each, 28px tall, overlapping slightly.

ACTIVE HAND INDICATOR: Card 2 (Sofia) has red glow border: box-shadow 0 0 0 2px #A5162A. Small "PLAYING NOW" Calibri 9px #A5162A centered below it.

HAND PROGRESS: "Hand 2 of 3" Calibri 13px #6B3040 centered below finalist row.

CARD TABLE (full width minus 16px margins, 200px tall, rounded 20px):
- Background: dark forest green #1A3020.
- Subtle felt texture simulation (very subtle lighter green #1E3A25 grain).
- Border: 1px #2A5030.
- Boo Surprised mascot 32px floating top-right corner of table.

DEALER SECTION (top of table):
- "Dealer shows:" Calibri 11px #9FE1CB left.
- 2 cards: one face-up showing 7 of diamonds (large red diamond ♦ in center, "7" corners). One card face-down (dark back with ghost pattern). Cards 52×72px, rounded 6px, bg #FFF6E8 for face-up, wine for face-down.

YOUR HAND SECTION (bottom of table):
- "Your hand: 18" Georgia bold 24px #FFF6E8 centered.
- 2 cards face-up: 8 of hearts (♥ red, "8" corners) and King of spades (♠ dark, "K" corners). Same card dimensions.

ACTION BUTTONS (below table, 12px gap):
- Two buttons side by side, 50/50 width, 8px gap:
  - "HIT" — #A5162A bg, #FFF6E8 text, Calibri 15px 700, radius 8px.
  - "STAND" — #FAF0E0 bg, border 1.5px #A5162A, #A5162A text, Calibri 15px 700, radius 8px.
- Small text centered below: "🛡 Hit 21 = free Shield credit for this date" Calibri 11px #6B3040.

---

## SCREEN 8A — Match Celebration (Sheet)

**Background:** Dimmed backdrop
**Boo expression:** Love (48px, floating)

### STITCH PROMPT:

Design the match celebration bottom sheet for GHOST dating app. This appears over the discovery feed when a mutual signal occurs. 390×844px.

BACKDROP: Full screen dim rgba(74, 16, 24, 0.72). Slightly blurred. Shows blurred discovery feed behind.

BOTTOM SHEET (slides up, 75% screen height, rounded top corners 24px):
- Background: #FFF6E8 ivory.
- Handle bar: 36×4px #F2D9CB, centered, 12px from top.

PHOTOS SECTION (centered, 24px below handle):
- Two circular profile photos, 72px each. Overlapping at center by 20px. Both have red border 2px #A5162A.
- Between them, centered at overlap: small heart 20px #F28B8F #E24B4A gradient, soft glow.
- Floating hearts scattered (6 total, sizes 8–14px): #F28B8F and #FFF9EE colors.

BOO: Boo Love mascot 52px centered below photos, floating animation implied.

COPY:
- Georgia bold 28px #4A1018 centered: "It's a match!"
- Calibri 15px #6B3040 italic centered max 280px: "You both went for it. Time to say something real."

ACTIONS (stacked, 16px side margins, 10px gap):
- Primary button full width 52px: "Open Chat →" #A5162A.
- Secondary outline button full width 48px: "Play This or That first →" border #A5162A text #A5162A.

---

## SCREEN 8B — Chat Screen

**Background:** `#FFF6E8` ivory
**Boo expression:** Neutral (very small 24px, beside system messages)

### STITCH PROMPT:

Design the chat screen for GHOST dating app after a match. 390×844px.

BACKGROUND: Warm ivory #FFF6E8.

CHAT HEADER:
- Left: ti-arrow-left back.
- Center: circular photo 36px (Sofia) + border 1.5px #A5162A + "Sofia" Georgia 16px bold #4A1018 + below photo "Trusted Dater ✓" Calibri 11px #085041.
- Right: disabled video icon (ti-video) #B99AB6.
- Bottom border: 0.5px #F2D9CB.

CHAT AREA (scrollable, bg very light lavender #F5EEF4 tint):

Their message (left-aligned):
- Card bg #FAF0E0, rounded 16px rounded-top-left flat (0px), max 70% width, padding 10px 14px.
- "Okay but seriously how does this actually work? Like I post money before we even meet?" Calibri 14px #3A1A20.
- Timestamp below: Calibri 11px #B99AB6 "4:32 PM".

Your message (right-aligned):
- Card bg #A5162A, rounded 16px rounded-top-right flat (0px), max 70% width, padding 10px 14px.
- "Think of it like a hotel deposit. You get it back when you show up. And if I don't show, you keep mine 😅" Calibri 14px #FFF6E8.
- Timestamp: Calibri 11px rgba(255,246,232,0.6) "4:33 PM".

SYSTEM MESSAGE (centered between messages):
- Centered pill, bg #E6F1FB, padding 6px 14px, rounded 999px.
- Boo Thinking 20px + "Sofia invited you to play This or That" Calibri 12px #3A1A20 + "Accept" Calibri 11px bold #A5162A underlined.

GAME RESULT CARD (centered, 80% width):
- Ivory card #FAF0E0, rounded 16px, border 0.5px #F2D9CB, padding 14px.
- "This or That Results" Georgia 15px bold #4A1018.
- "You matched on 8 of 10 ✓" Calibri 13px #1D9E75.
- Row of matched item chips: "Coffee ✓" "Night owl ✓" "Foodie ✓" — green bg #D7E8DF, green text, pill.

INPUT BAR (fixed bottom, above nav):
- bg #FFF6E8, border-top 0.5px #F2D9CB.
- Left: input field cream bg, "Say something..." placeholder, rounded 20px.
- Right of input: ti-device-gamepad 22px #B99AB6 (launch mini game).
- Right: circular send button 40px #A5162A, paper-plane icon #FFF6E8.

---

## SCREEN 9 — This or That Connection Game

**Background:** `#D7E8DF` pale mint
**Boo expression:** Love (small corner)

### STITCH PROMPT:

Design the This or That connection game screen for GHOST dating app. Both users answer 10 binary questions simultaneously. 390×844px.

BACKGROUND: Pale mint #D7E8DF. Soft ivory oval at 20% opacity top-right corner.

HEADER:
- "This or That" Georgia bold 26px #085041 centered.
- Progress: "Question 6 of 10" Calibri 13px #1D9E75. Small progress bar below: 6/10 fill green, thin 6px bar.
- Both player avatar chips side-by-side centered: "You (36px avatar) vs Sofia (36px avatar)" with heart between. Calibri 11px #3A1A20.

QUESTION DISPLAY (center of screen):
- Question card: bg #FAF0E0, rounded 20px, padding 24px, shadow 0 4px 20px rgba(29,158,117,0.1).
- Georgia bold 22px #3A1A20 centered: "Coffee or cocktails?"
- Calibri 12px #6B3040 italic centered: "Choose what you actually prefer, not what sounds better."

ANSWER BUTTONS (full width, 16px side margins, 16px gap between):
- Button A: bg #FFF6E8, border 2px #A5162A (selected state), rounded 16px, height 72px.
  Left large: ☕ emoji 32px. Right: "Coffee" Georgia bold 18px #3A1A20.
  Selected indicator: thin red left border 4px, slight red tint bg.
- Button B: bg #FFF6E8, border 0.5px #F2D9CB (unselected), rounded 16px, height 72px.
  Left large: 🍸 emoji 32px. Right: "Cocktails" Georgia bold 18px #3A1A20.

WAITING STATE indicator (below buttons):
- Pill: "Waiting for Sofia..." Calibri 12px #6B3040. Pulsing dots animation (•••).
- Small Boo Thinking 24px beside the waiting pill.

BOTTOM: "Skip this game" Calibri 12px #B99AB6 underlined, centered.

---

## SCREEN 9B — This or That Results

### STITCH PROMPT:

Design the This or That results reveal screen for GHOST dating app. Both users' answers are shown side-by-side. 390×844px.

BACKGROUND: Pale mint #D7E8DF.

SCORE REVEAL (hero moment):
- Boo Love mascot 64px centered.
- Georgia bold 36px #085041: "You matched on"
- Georgia bold 52px #A5162A: "8 / 10"
- Calibri 15px #3A1A20 italic: "Pretty aligned, honestly."

RESULTS GRID (below score):
- Two columns: "You" | "Sofia". Column headers: avatar + name.
- 10 rows, one per question. Each row shows:
  - Question topic Calibri 12px #6B3040.
  - Your answer chip (green #D7E8DF if match, peach #F2D9CB if mismatch).
  - Their answer chip (same logic).
  - ✓ or — at right.
- Show 5 rows visible, scroll implied for rest.

CTA BUTTONS:
- Primary red: "Send a message about it →".
- Secondary outline: "Play again →".
- Bottom: "Plan a date instead →" link text #A5162A.

---

## SCREEN 10 — Date Planner Game

**Background:** `#9FB4C7` blue-gray
**Boo expression:** Thinking (small, bottom right)

### STITCH PROMPT:

Design the Date Planner connection game screen for GHOST dating app. Both users simultaneously choose date preferences. 390×844px.

BACKGROUND: Muted blue-gray #9FB4C7. Soft ivory oval at 15% opacity top-left corner.

HEADER:
- "Date Planner" Georgia bold 26px #4A1018 centered.
- "Pick your preferences. We'll find your overlap." Calibri 13px #6B3040 italic centered.
- Step indicator: 3 pills in a row "When · Vibe · Where" — current step "When" is red bg #A5162A ivory text, others are cream bg #FAF0E0 muted text.

CURRENT QUESTION: Step 1 — When?

QUESTION CARD (centered, 16px side margins, rounded 20px, bg #FAF0E0, padding 24px):
- Label Calibri 11px #6B3040: "WHEN WORKS BEST FOR YOU?"
- Georgia bold 22px #3A1A20 centered: "When do you prefer to meet?"

THREE OPTION CARDS (stacked, 12px gaps, 20px side margins inside the question card):
- Option A: "Daytime" — ti-sun icon 24px #EF9F27. Sub: "Coffee, brunch, afternoon walk". Rounded 12px, bg ivory, border 0.5px #F2D9CB. Selected: border 2px #A5162A, slight warm tint bg, checkmark top-right.
- Option B: "Evening" — ti-moon icon 24px #378ADD. Sub: "Dinner, sunset drinks, a bar." NOT selected, plain.
- Option C: "Late night" — ti-star icon 24px #B99AB6. Sub: "After 9pm, let's be honest." NOT selected, plain.

BOTTOM:
- Primary button "That's my pick →" full width 52px #A5162A.
- "Both of you pick at the same time — no peeking." Calibri 11px #9FB4C7 italic centered.
- Boo Thinking 28px bottom-right.

---

## SCREEN 10B — Date Planner Overlap Result

### STITCH PROMPT:

Design the Date Planner overlap result screen for GHOST dating app. Both users' picks are revealed and the Bond Proposal appears. 390×844px.

BACKGROUND: Blue-gray #9FB4C7.

RESULT SECTION:
- Georgia bold 28px #4A1018 centered: "Pretty aligned."
- Calibri 13px #6B3040 italic: "Here's what you both chose."

OVERLAP CARD (centered, #FAF0E0, rounded 20px, 16px side margins, padding 20px):
- Three rows, each showing one dimension:
  - ✓ row: green checkmark icon #1D9E75 + "Evening" + " — You both chose this" Calibri 13px #085041.
  - ✓ row: "Casual & easy — You both chose this".
  - ~ row: amber icon + "Location — You chose Santurce, she chose Condado. Close enough."
- Below rows: suggested venue chip — blue bg #E6F1FB, ti-map-pin #378ADD + "Café La Ventana, Santurce" Calibri 13px bold #042C53.

BOND PROPOSAL SECTION:
- Thin divider.
- "Ready to make it official?" Georgia bold 18px #4A1018.
- Calibri 13px #6B3040: "Post a Ghost Bond to confirm the date. Both of you commit, or neither of you does."
- Primary button full width 56px: "Post My Bond →" with lock icon ti-lock #FFF6E8.
- Small: "10.00 USDC commitment deposit" Calibri 12px #6B3040 centered below button.

---

## SCREEN 11 — Bond Proposal (Four-Number Disclosure)

**Background:** `#9FB4C7` blue-gray
**Boo expression:** Thinking (32px, bottom right)

### STITCH PROMPT:

Design the Bond Proposal confirmation screen for GHOST dating app. This is the critical moment where the user reviews all four financial outcomes before posting their commitment deposit. 390×844px.

BACKGROUND: Blue-gray #9FB4C7.

HEADER:
- "Ghost Bond" Georgia bold 28px #4A1018.
- "Café La Ventana · Saturday · 7:30 PM" Calibri 13px #6B3040.

DATE SUMMARY CARD (#FAF0E0, rounded 20px, 16px side margins, padding 16px):
- ti-calendar #A5162A + "Saturday, May 10 · 7:30 PM" Calibri 14px #3A1A20.
- ti-map-pin #A5162A + "Café La Ventana, Santurce".
- ti-clock #A5162A + "Casual evening".
- Thin divider #F2D9CB.
- Three green check rows: "Evening ✓" "Casual ✓" "Santurce ✓" Calibri 12px #085041.

THE FOUR NUMBERS CARD (#1F0A0E dark wine, rounded 20px, 16px side margins, padding 20px):
- Header: ti-lock #378ADD + "Commitment deposit" Calibri 11px 700 #F2D9CB. — "Understanding this matters."
- Thin divider #3A1A20.

Four data rows (each: label left Calibri 13px #F2D9CB + value right Georgia bold 18px):
- "You post:" → "10.00 USDC" #378ADD (bond blue)
- "If both honor:" → "Get back 9.50 USDC" #1D9E75 (honor green) — sub note "–0.50 USDC origination fee" tiny #6B3040.
- "If they ghost you:" → "+19.50 USDC*" #E24B4A (ghost red — money coming in highlighted).
- "If you ghost them:" → "Lose 10.00 USDC" #E24B4A.

Asterisk note: "* Includes their 10 USDC deposit + up to 9.50 USDC Shield top-up if active" Calibri 10px #B99AB6 italic.

GHOST SHIELD TOGGLE (below four-numbers card):
- Row: ti-shield 20px #EF9F27 + "Add Ghost Shield credit" Calibri 13px #3A1A20 + toggle switch right (amber when on).
- Below toggle: "Costs 3.00 USDC of your monthly credits" Calibri 11px #6B3040.

REPUTATION CHIP: Centered pill #E6F1FB + "This date adds +10 to your reputation score if honored" Calibri 11px #042C53.

CTA:
- Primary red button full width 56px: "Post My Bond — 10.00 USDC" + ti-wallet #FFF6E8.
- Below: Calibri 11px #6B3040 centered italic "Sofia's bond posts simultaneously. Both or neither."

Boo Thinking 32px bottom-right corner.

---

## SCREEN 12 — Active Bond & Countdown

**Background:** `#FFF6E8` ivory
**Boo expression:** Neutral (32px, bottom right card)

### STITCH PROMPT:

Design the active bond status screen for GHOST dating app. The date is confirmed and both parties have posted bonds. 390×844px.

BACKGROUND: Ivory #FFF6E8.

HEADER: "Active Bond" Georgia bold 26px #4A1018. Back arrow left.

BOND STATUS CARD (full width, 16px margins, rounded 20px, bg subtle gradient top lavender #EEE5EE to bottom ivory #FFF6E8, padding 20px, shadow):
- Row: two circular avatars 40px overlapping (yours + Sofia's), border 1.5px #A5162A each. "You + Sofia" Calibri 13px #3A1A20.
- Status badge: #E6F1FB bg #042C53 text "ACTIVE · Both bonded" Calibri 11px 700 pill.
- "Café La Ventana · Saturday, May 10" Calibri 13px #6B3040.
- "10.00 USDC locked · each" Calibri 13px #3A1A20 with ti-lock #378ADD icon.

COUNTDOWN TIMER (centered, 40px top margin):
- Label above: Calibri 12px #6B3040 "Date window opens in".
- Georgia bold 56px #A5162A centered: "02 : 47 : 23"
- Labels below in a row: "hours" "minutes" "seconds" Calibri 11px #B99AB6 with matching spacing.
- Subtitle: "Check-in available at 7:00 PM" Calibri 13px #6B3040.

PRESENCE CARDS (two cards side-by-side, 10px gap, 16px margins):
Card — You:
- #FAF0E0 bg, border #F2D9CB, rounded 12px, padding 12px. Your avatar 28px + "You" Calibri 12px #3A1A20. Status: ti-clock 16px #B99AB6 + "Available at 7:00 PM" Calibri 11px #6B3040.

Card — Sofia:
- Same layout. Sofia avatar + "Sofia". Same status.

CHECK-IN BUTTON (disabled until window opens):
- Full width, 56px, radius 12px. bg #B99AB6 (disabled state). "Check In — Available at 7:00 PM" Calibri 15px bold #FFF6E8.
- Below: "GPS + wallet signature · 10 seconds" Calibri 11px #6B3040.

SHIELD STATUS BAR (if active, thin bar fixed above bottom nav):
- bg #EF9F27, padding 8px 16px. ti-shield 16px #633806 + "Ghost Shield active · up to +9.50 USDC protected" Calibri 11px #633806.

---

## SCREEN 13 — Honor Resolution (Success)

**Background:** `#D7E8DF` pale mint
**Boo expression:** Love (120px, hero)

### STITCH PROMPT:

Design the bond honor resolution screen for GHOST dating app. Both parties showed up and the bond is settled. This should feel like a celebration. 390×844px.

BACKGROUND: Pale mint #D7E8DF. Soft ivory oval at 25% opacity top-right corner bleeding off edge.

CELEBRATION SECTION (top half, centered):
- Floating hearts: 8 small hearts scattered (12–18px) in blush #F28B8F and ivory #FFF9EE.
- Boo Love mascot 120px centered. Circular frame, pale mint background matching screen.
- Gentle upward float animation implied.
- Georgia bold 36px #085041 centered: "You both showed up."
- Georgia italic 18px #085041: "Bond honored."

SETTLEMENT CARD (#FAF0E0, rounded 20px, 16px side margins, padding 20px):
- Header: ti-circle-check 20px #1D9E75 + "Settlement complete" Georgia 16px bold #085041.
- Thin divider #E8F5EE.
- Row: "Your deposit returned" Calibri 13px #3A1A20 + "9.50 USDC" Georgia bold 18px #1D9E75 right.
- Row: "Origination fee" Calibri 13px #6B3040 + "–0.50 USDC" right #6B3040.
- Thick divider #D7E8DF.
- Row: "Total received" Calibri 13px 700 #3A1A20 + "9.50 USDC" Georgia bold 22px #085041 right.
- Solana link: ti-external-link 14px #378ADD + "View on Solana Explorer →" Calibri 12px #378ADD.

REPUTATION UPDATE CARD (#E1F5EE, rounded 16px, 16px margins, padding 16px):
- ti-star 18px #EF9F27 + "Reputation updated" Calibri 13px bold #085041.
- "Honored dates: 9 → 10" with small arrow. Progress step implied.
- If tier up: "Reached Trusted Dater ✓" green badge animating in.
- SBT mint note: "Soulbound token minted · view on-chain" ti-link #378ADD tiny.

STORY PROMPT (small ivory card):
- "Share a one-line story about tonight?" input field 120 char. "Post anonymously →" small red button.

---

## SCREEN 14 — Ghost Resolution (Payout)

**Background:** `#2A0D12` near-black wine
**Boo expression:** Surprised (100px, hero)

### STITCH PROMPT:

Design the ghost resolution payout screen for GHOST dating app. The other party did not show up and the payout has been received. This is a dramatic but ultimately empowering moment. 390×844px.

FULL SCREEN BACKGROUND: Near-black wine #2A0D12. Soft red oval #A5162A at 20% opacity bleeding from top-left. Small Boo Surprised mascot at 100px centered at top area.

SITUATION CONTEXT:
- Calibri 12px #B99AB6 italic centered (above mascot): "Café La Ventana · Saturday · 7:30 PM"
- Below mascot: Calibri 13px #F2D9CB italic: "They didn't show."
- Calibri 11px #B99AB6: "Ghost resolution triggered · 7:32 PM"

PAYOUT DISPLAY (hero element, centered):
- Georgia bold 64px #FFF6E8 centered: "+19.50"
- Georgia 22px #B99AB6: "USDC"
- Green confirmation pill: bg #1D9E75, rounded 999px, padding 6px 16px.
  Content: "✓ Received · 2.4 seconds · No forms" Calibri 12px 700 #FFF6E8.

BREAKDOWN CARD (#1F0A0E bg, border 1px #A5162A, rounded 20px, 16px margins, padding 20px):
- "Settlement breakdown" Calibri 11px 700 #F2D9CB, thin divider.
- Row: "Their deposit" Calibri 13px #F2D9CB + "+10.00 USDC" Georgia bold 16px #FFF6E8 right.
- Row: "Shield top-up" Calibri 13px #F2D9CB + "+10.00 USDC" Georgia bold 16px #EF9F27 right.
- Row: "Origination fee" Calibri 13px #6B3040 + "–0.50 USDC" right #6B3040.
- Thick divider.
- Row: "You received" Calibri 13px 700 #FFF6E8 + "19.50 USDC" Georgia bold 22px #FFF6E8 right.

GHOST RECORD NOTE (thin card #3A0D12 border 1px #E24B4A, rounded 12px, padding 12px):
- ti-ghost 16px #E24B4A + "Their reputation: ghost event recorded on-chain." Calibri 12px #F2D9CB.

SOLANA LINK: "View settlement on Solana Explorer →" Calibri 12px #378ADD underlined centered.

ACTIONS:
- Red outline button: "Post your story →".
- Text button: "Close" Calibri 13px #F2D9CB centered.

---

## SCREEN 15 — User Profile

**Background:** `#FFF6E8` ivory
**Boo expression:** Neutral (32px header area)

### STITCH PROMPT:

Design the user profile screen for GHOST dating app showing the logged-in user's own reputation history. 390×844px.

BACKGROUND: Ivory #FFF6E8.

PROFILE HEADER (wine-dark bg #4A1018, rounded bottom corners 32px, 160px tall):
- Profile photo 88px circular centered. Border 2px #A5162A. Shadow.
- Name: "Alejandro V." Georgia bold 24px #FFF6E8 centered.
- Two badges row centered with 8px gap:
  - "Trusted Dater ✓" — #D7E8DF bg, #085041 text.
  - "Strategist" archetype badge — #EEEDFE bg, #3C3489 text.
- Stats row below badges: "10 honored · 1 ghost · Score 85" Calibri 12px #F2D9CB centered.
- Wallet address: "7xK4...mN9p" Consolas 11px #B99AB6 + ti-copy 14px #B99AB6. Centered.

REPUTATION SCORE CARD (16px margins, rounded 16px, #FAF0E0, padding 16px, 12px below header):
- "Reputation score" Calibri 12px #6B3040.
- Progress bar: 8px tall, full width, #F2D9CB bg, #1D9E75 fill at 85/300 width (28%). Rounded ends.
- Row: "85 points" Georgia bold 18px #A5162A left + "Next tier at 150 →" Calibri 11px #6B3040 right.

STATS GRID (2×2, 10px gaps, 16px margins):
Each metric card (#FAF0E0, rounded 12px, padding 12px, border-left 3px):
- "10" Georgia bold 28px green #1D9E75 + "Honored dates" Calibri 11px #3A1A20. Left border green.
- "1" Georgia bold 28px red #E24B4A + "Ghost events". Left border red.
- "8" Georgia bold 28px blue #378ADD + "Games played". Left border blue.
- "2" Georgia bold 28px amber #EF9F27 + "Shield credits". Left border amber.

BOND HISTORY (list section, 16px margins):
- "Recent bonds" Georgia 16px bold #4A1018 section header.
- 3 rows each: circular avatar 36px + "Sofia · May 10" Calibri 13px #3A1A20 + "Café La Ventana" Calibri 11px #6B3040. Right: "Honored" green badge + "–0.50 USDC" Calibri 11px #6B3040.

SBT SECTION:
- "#4A1018 bg" card, rounded 12px, padding 12px, 16px margins.
- "Reputation SBT · On-chain" Calibri 12px #B99AB6. Token address: "Gh0sT...xK91" Consolas 11px #378ADD.
- "Non-transferable · Updates automatically" Calibri 10px #6B3040.
- "View on Solana Explorer →" Calibri 11px #378ADD.

BOTTOM NAV: Profile tab active.

---

## SCREEN 16 — Story Feed

**Background:** Light lavender tint `#EDE3EC`
**Boo expression:** Neutral (28px, header)

### STITCH PROMPT:

Design the anonymous story feed screen for GHOST dating app showing real anonymous date outcome stories from the community. 390×844px.

BACKGROUND: Very light lavender #EDE3EC.

HEADER:
- "Tonight's Stories" Georgia bold 24px #4A1018. Boo Neutral 28px right.
- Row below: ti-map-pin 14px #A5162A + "San Juan, PR" Calibri 13px #6B3040. Right: "Last 48h" Calibri 11px #B99AB6.

FILTER PILLS (horizontal scroll, 16px left margin, 8px gaps):
- "All" — active, bg #A5162A, text #FFF6E8.
- "Honored ❤" — bg #FAF0E0, border 1px #1D9E75, text #085041.
- "Ghosted 👻" — bg #FAF0E0, border 1px #E24B4A, text #A32D2D.
- "First dates" — bg #FAF0E0, border 1px #B99AB6, text #6B3040.
All pills: Calibri 12px 700, padding 6px 14px, radius 999px.

STORY CARDS (16px side margins, 10px gaps, vertical scroll):

Honored card 1:
- #FAF0E0 bg, rounded 16px, border-left 3px solid #1D9E75, padding 14px, shadow 0 2px 8px rgba(74,16,24,0.06).
- Top row: "🩷 First date · Santurce · Tonight" Calibri 11px #6B3040.
- Story text: Georgia italic 15px #3A1A20 "He was already there when I arrived."
- Bottom row: "3 minutes ago" Calibri 11px #B99AB6 left. (No financial data shown)

Ghosted card 1:
- Same structure, border-left #E24B4A.
- "👻 First date · Condado · Tonight" header.
- Story: "She didn't show. Got coffee alone. Honestly, it was fine."
- Bottom: "12 minutes ago" + "Bond settled: +19.50 USDC" Calibri 11px #378ADD right.

Honored card 2:
- Border-left #1D9E75.
- "🩷 Second date · Old San Juan · Last night"
- Story: "We ended up staying three hours. The second coffee was his idea."
- "1 hour ago"

Ghosted card 2:
- Border-left #E24B4A.
- "👻 First date · Isla Verde · Tonight"
- Story: "45 minutes. Nothing. The protocol settled in 2 seconds flat."
- "18 minutes ago" + "Bond settled: +19.50 USDC" #378ADD.

FLOATING COMPOSE BUTTON: Bottom-right circular 52px #A5162A, ti-pencil #FFF6E8. Only visible when user has a resolved bond.

---

## SCREEN 17 — Ghost Shield Subscription

**Background:** `#4A1018` wine-dark
**Boo expression:** Love (80px, with shield icon overlay)

### STITCH PROMPT:

Design the Ghost Shield subscription screen for GHOST dating app. 390×844px.

FULL SCREEN BACKGROUND: Deep wine #4A1018. Soft red oval #A5162A at 20% opacity top-right. Soft mauve oval #B99AB6 at 15% opacity bottom-left.

HEADER SECTION (centered):
- Boo Love mascot 80px circular centered. Small shield icon #EF9F27 (ti-shield 20px) overlaid on bottom-right of circular frame.
- Georgia bold 34px #FFF6E8: "Ghost Shield"
- Calibri 14px #F2D9CB italic: "Protection for every date you commit to."

PRICING CARD (#FAF0E0, rounded 24px, 16px margins, padding 24px, shadow):
- "Monthly" Calibri 11px caps #6B3040 left. "Most popular" green pill right.
- Georgia bold 44px #A5162A: "12 USDC"
- Calibri 12px #B99AB6 below price: "per month · renews automatically"
- Thin divider #F2D9CB.

FEATURES LIST (4 rows, 10px gaps):
- ti-circle-check 18px #1D9E75 + "4 Shield credits per month" Calibri 13px #3A1A20.
- ti-circle-check + "Up to 9.50 USDC top-up per ghost event".
- ti-circle-check + "Unused credits earn yield — fully redeemable".
- ti-circle-check + "Applied before the date · settled in 2.4 seconds".
- Italic note below: Calibri 11px #6B3040 "You never lose money for over-subscribing."

HOW IT WORKS (3-step visual row, centered, below card):
- Three steps with arrows between: [Shield icon "Subscribe"] → [Heart icon "Apply credit"] → [Coin icon "Get paid if ghosted"]
- Icons 22px, labels Calibri 11px #F2D9CB below each.

RISK DISCLOSURE (small card #1F0A0E, rounded 12px, padding 12px, border #3A1A20):
- ti-alert-triangle 14px #EF9F27 + Calibri 10px #B99AB6 italic "Top-up amount may vary based on pool reserve. Their bond deposit (10 USDC) is always the first payout — it comes from escrow, not from this pool."

CTA:
- Full width red button 56px: "Subscribe · 12 USDC / month" + ti-shield #FFF6E8.
- Text link below: "See pool reserve status →" Calibri 12px #F2D9CB underlined.

---

## USAGE NOTES FOR GOOGLE STITCH

1. Always paste the full Standard Prompt Header from DESIGN_SYSTEM.md Section 11 before any of these prompts.
2. Specify dimensions: "390px wide by 844px tall, iPhone 14 mobile screen proportions."
3. Add at end of every prompt: "Make this look like a real production app screenshot with real content — not a wireframe. Rich visual polish, actual readable text, no lorem ipsum."
4. For Boo mascot: always describe him in full even if also referencing the images. The text description is the backup for the AI.
5. Request multiple variants: "Generate 3 versions — one brighter, one darker, one with more Boo mascot presence."
6. For game screens specifically: add "The game UI should feel tactile and satisfying — chunky enough to tap on a phone, with clear visual feedback states."
7. After generating any screen, verify against DESIGN_SYSTEM.md Section 3 (Colors) and Section 7 (Screen Moods) to ensure the background and accent colors are correct for that screen type.
