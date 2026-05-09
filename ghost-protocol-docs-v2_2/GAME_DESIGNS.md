# GHOST Protocol — Game UI Designs
## Prompt-ready specifications for all game screens

---

## HOW TO USE THIS FILE

Each section is a self-contained Google Stitch prompt for one game state or screen. Games have multiple states — generate each state separately, then composite them in Figma or show as a flow.

---

## GAME 1 — DATE ROULETTE

### State A: Pre-Spin (App just opened, no spin yet today)

### STITCH PROMPT:

Design a full-screen mobile game screen (390px × 844px) for a dating app called GHOST. This is the daily Roulette reveal screen before the user has spun.

**Atmosphere:** Dark, romantic, slightly mysterious. Like a Victorian gambling parlor meets a dating app.

**Full background:** Deep wine #4A1018. Subtle soft glow radiating from center of screen, slightly lighter at center (#5A1A22), fading to near-black at edges.

**Top area (20% of screen):**
- Small ghost icon + "GHOST" wordmark ivory Georgia 18px top-left
- Top-right: small red pill badge "12h cycle" with tiny clock icon
- Below: Calibri 13px italic #B99AB6 centered: "Your daily match pool is waiting."
- Georgia bold 24px #FFF6E8 centered: "Spin to reveal today's matches."

**Roulette wheel (dominant, center 50% of screen):**
- Large circular wheel 300px diameter, perfectly centered horizontally
- Outer ring: thin ivory border 2px with 8 small diamond markers evenly spaced
- Inner sections: 18 alternating segments
  - Red segments (#A5162A): 9 segments
  - Black segments (#1A0A0E): 8 segments
  - One green segment (#1D9E75): 1 segment, slightly wider, at 11 o'clock position
- Each segment has a subtle radial line texture within it
- At center of wheel: circular hub 48px, ivory background, ghost monocle icon #A5162A 24px
- Hub has thin red border 1.5px
- Wheel static (not yet spinning) — appears solid and ready

**Pointer/indicator:**
- Small triangle shape 16px pointing downward, positioned at 12 o'clock above wheel
- Ivory color #FFF6E8, slight shadow

**Below wheel (30% of screen):**
- 48px gap
- Circular tap button 80px diameter, deep red #A5162A
- Inside button: Boo Thinking ghost mascot (ivory ghost, red top hat, monocle) 44px
- Subtle red glow behind button: radial gradient red 40% opacity fading to transparent
- Below button 16px: "Tap to spin" Calibri 14px #B99AB6
- Below that 8px: small legend row: "🔴 12 matches · ⚫ 18 matches · 🟢 24 premium" Calibri 11px #6B3040

---

### State B: Spinning (Mid-animation, visual snapshot)

### STITCH PROMPT:

Design the mid-spin state of the Roulette wheel for GHOST dating app. Show the wheel in motion.

Same full-screen wine background #4A1018 as pre-spin.

**The wheel (same position and size, 300px):**
- Wheel is visually blurred at outer edge to show rotation — smear the segment colors into motion blur
- Red and black blend into streaks at the rim
- Center hub remains sharp and still — it does not rotate visually
- The hub now shows Boo Surprised expression (wide eyes, small O mouth)

**Text changes:**
- Top text: "Spinning..." Georgia 24px #FFF6E8 with animated ellipsis (show as "...")
- Tap button is disabled, slightly dimmed
- Tap button text gone, replaced with subtle spinner inside

**Sound note** (for developer reference, not visual): play roulette rolling click sound accelerating then decelerating.

---

### State C: Result — Black (18 profiles unlocked)

### STITCH PROMPT:

Design the result screen after Roulette lands on Black for GHOST dating app.

**Background:** Deep wine #4A1018, same.

**Wheel shows:** Pointer is at a black segment. Wheel is still. The landing segment has a subtle ivory glow pulse around it.

**Result announcement (slides up from bottom, 60% screen height sheet):**
- Sheet background: #1A0A0E (very dark), rounded top corners 28px
- Handle bar: #3A1A20 36×4px centered
- Large text: "BLACK" Georgia bold 52px #FFF6E8 centered
- Below: "18 profiles unlocked today" Calibri 18px #B99AB6 centered
- Decorative: thin red horizontal line 60px centered below text
- Boo Love mascot 64px centered with 2–3 small ivory hearts floating around it
- Stats row: three small pills:
  - "18 profiles" ivory on dark
  - "Risk Ladder ready" ivory on dark
  - "Blackjack available" ivory on dark
- Large red button full width: "See Today's Matches →"
- Small text below: "Pool resets in 11h 58m" Calibri 11px #6B3040

---

### State D: Result — Green (24 premium profiles)

### STITCH PROMPT:

Design the rare Green result screen for GHOST Roulette. This is a special moment — the user got the rare premium pool.

Same background, but now:
- Add subtle green particles/sparkles floating upward from the wheel
- Green segment glowing with gold-green shimmer
- Sheet result text: "GREEN" Georgia bold 56px in gold #EF9F27 (not green — gold feels more premium)
- "24 premium matches unlocked" Calibri 18px #FFF6E8
- Below: "This includes Phantom Elite profiles — the most reliable daters on GHOST."
- Boo Love mascot 80px with a small gold crown illustrated above the top hat
- Button: "See Premium Pool →" — button is gold #EF9F27 with dark text #4A1018

---

## GAME 2 — RISK LADDER

### State A: Pre-Play (Profile shown, ladder not started)

### STITCH PROMPT:

Design the Risk Ladder screen before the user starts playing, for GHOST dating app (390px mobile).

**Background:** Muted mauve #C7A9C5.

**Top navigation bar:**
- Back arrow left (ivory)
- Center: small circular profile photo 32px (placeholder, soft blur) + "Sofia, 26" Georgia 15px bold #4A1018
- Right: "GAME 2 OF 3" tiny red pill

**Profile preview card (top third of screen):**
- Ivory card #FAF0E0 rounded 20px, horizontal layout, 100px tall
- Left: frosted/blurred profile photo 80px × 80px, rounded 12px — partially obscured with lock icon overlay
- Right: stacked info
  - "Sofia, 26" Georgia 15px bold #4A1018
  - "Trusted Dater ✓" green badge small
  - "Strategist" lavender badge small
  - "🔒 Full profile locked" Calibri 11px #6B3040 italic

**Ladder explanation card (below profile, ivory card):**
- "Climb higher to unlock more." Georgia 14px bold #4A1018
- "Higher multiplier = better access. But the higher you climb, the higher the crash risk." Calibri 13px #6B3040
- "Your money is never at risk." Calibri 12px italic #1D9E75

**The Ladder visual (center, pre-game static state):**
- Vertical ladder 220px tall, centered horizontally
- 3 rung bars: ivory #FAF0E0, 200px wide, 8px tall, rounded, evenly spaced
- Left side of each rung: multiplier label Georgia bold 18px #4A1018: 1.5× 3.0× 5.0×
- Right side of each rung: unlock label Calibri 10px #6B3040:
  - "Signal sent"
  - "Priority"
  - "Platinum access"
- Small red crash percentage dots right of rungs 2–3: "15%" "50%"
- Token position: token is at bottom rung, not yet climbing. Token: ivory circle 28px, red border, Boo Neutral expression 18px inside.
- Above ladder: pointer triangle at top pointing down (unreached goal)

**CTA at bottom:**
- Large red button: "Start Climbing" full width 52px
- Small text below: "No USDC at stake. This only affects signal priority."

---

### State B: Ladder Active — Token at 3.0× (Mid-game)

### STITCH PROMPT:

Design the active state of Risk Ladder in GHOST dating app. The user's token is currently at the 3.0× rung.

**Background:** Same muted mauve #C7A9C5.

**Profile card:** Same as State A but now partially unlocked:
- Left photo: 50% revealed (less blur) indicating gallery access unlocked
- "Priority signal ✓ · Full gallery ✓" showing in green check rows
- "Climbing to unlock more..." animated text

**The Ladder (active state):**
- 3 rungs same structure as before
- Token is positioned at 3.0× rung (3rd from bottom)
- Token visual:
  - Slightly larger 32px now
  - Glowing red halo around token: #A5162A 30% opacity, 10px blur radius
  - Boo Thinking expression inside token (looking upward)
  - Small animated dashed trail below token (the path already climbed) in #A5162A
- Rungs 1 and 2 below token: slightly dimmed/muted indicating already passed
- Rung 3 (current): bright, slightly elevated appearance, white glow
- Rungs 4 and 5: normal, clearly readable

**Live stats bar (horizontal between ladder and buttons):**
- Mauve bg pill row: "Current: 3.0× · Next crash risk: 50% · You've unlocked: priority"

**Risk meter (new element in active state):**
- Horizontal bar below stats, 200px wide centered
- Background #F2D9CB, filled portion #A5162A, 8px tall rounded
- Filled to 60% (representing escalating risk)
- Label left "Safe" · right "Danger" Calibri 10px

**Action buttons:**
- Red button: "Cash Out — Send 3.0× Signal"
- Outline ghost button: "Risk Up → 5.0×" with small warning triangle icon

**Warning bar between buttons:**
- Amber #EF9F27 background thin 8px bar: "⚠ 50% chance of crashing if you go higher"

---

### State C: Crash State

### STITCH PROMPT:

Design the crash state for Risk Ladder in GHOST dating app. The user's token has fallen.

**Background:** Deep wine dark #3A0D12 instead of mauve — atmosphere shifts.

**The Ladder:**
- All rungs dimmed/muted
- Token has fallen to bottom — shown at base, red X over it instead of Boo face
- Animated falling effect illustrated as motion blur below the crashed token position (faint red streak)

**Crash announcement overlay (centered, no sheet — embedded in screen):**
- Boo Surprised mascot 80px centered
- Georgia bold 32px #FFF6E8: "Crashed."
- Calibri 15px #F2D9CB: "Sofia slipped through your fingers for now."
- Calibri 13px italic #B99AB6: "You can try again in 6 hours."

**Cooldown card:**
- Dark card #1F0A0E, red border, rounded 16px
- Clock icon #EF9F27 + "Cooldown: 05:59:42" Georgia bold 20px #FFF6E8
- "Sofia's profile will return to your pool next cycle."

**Recovery options:**
- Ghost outline button: "Browse other profiles" full width ivory outline on dark
- Small text: "You still have 11 other profiles in today's pool."

---

### State D: Cash Out Success

### STITCH PROMPT:

Design the successful cash-out state for Risk Ladder in GHOST dating app. User cashed out at 3.0×.

**Background:** Returns to pale mint #D7E8DF — calm, success.

**Success animation area:**
- Boo Love mascot 80px center, slight upward float
- Small hearts and sparkles around Boo

**Result card (ivory, prominent):**
- "3.0× Signal Sent ✓" Georgia bold 24px #1D9E75
- "Your signal reached Sofia at priority level."
- Divider
- Three unlock indicators with checkmarks:
  - "✓ Priority signal" Calibri 14px green
  - "✗ Platinum access (reach 5.0× next time)" Calibri 14px #B99AB6

**What happens next card:**
- Lavender bg #B99AB6, rounded 16px, Calibri 13px #4A1018
- "Sofia will see your signal at the top of her notifications. If she signals back, you're matched."

**CTA:**
- Red button: "Continue to Blackjack →"
- Ghost outline: "Return to feed"

---

## GAME 3 — BLACKJACK 21

### State A: Finalists Display (Before playing any hand)

### STITCH PROMPT:

Design the Blackjack Finalists screen for GHOST dating app before any hands are played (390px mobile).

**Background:** Dusty lavender #B99AB6 with subtle scattered tiny ghost-outline watermark pattern at 5% opacity.

**Header:**
- "Your Top 3" Georgia bold 28px #4A1018 centered
- "GAME 3" red pill badge top-right
- Subtext: "Play one Blackjack hand per finalist. Best result determines priority." Calibri 13px italic #6B3040

**Finalist cards — horizontal scroll row:**
Three cards side by side (horizontal scroll, 120px wide each, 12px gaps):

Each finalist card (ivory bg, rounded 16px, 180px tall, gentle shadow):
- Top: circular profile photo 52px, red border 1.5px
- Name: Georgia 13px bold #4A1018 centered
- Tier badge tiny below name
- Match score: "94% match" Calibri 11px #1D9E75
- Center: playing card back design placeholder — red card back with ghost diamond pattern
- Bottom: "Play hand →" very small red text link

**Playing cards back design:**
- Deep wine background #4A1018
- Ivory diamond pattern or ghost monocle icon in center
- Thin ivory border

**"Start Playing" area (below finalist row):**
- Arrow pointing to Finalist 1 card (first highlighted): "Starting with your top match"
- Red button full width: "Deal First Hand →"

**Shield credit reminder:**
- Small amber pill centered: "🛡 Hit 21 = free Shield credit"

---

### State B: Active Hand (Playing against Finalist 2)

### STITCH PROMPT:

Design the active Blackjack hand screen for GHOST dating app. The user is playing their second hand against Finalist 2, Sofia.

**Background:** Deep teal-gray #3A5060 — dark, focused, game feels serious.

**Progress indicator (top):**
- Three dots row centered: dot 1 ✓ (green filled), dot 2 (red pulsing current), dot 3 (grey empty)
- "Hand 2 of 3 · Sofia" Calibri 13px #FFF6E8 centered

**Finalist reminder strip:**
- Small horizontal chip: circular Sofia photo 28px + "Sofia, 26 · 94% match" Calibri 13px ivory
- Right: "3.0× priority signal" red small badge

**Blackjack table (dominant element, 55% of screen height):**
- Dark green felt background #1A3520, rounded 24px, full width minus 16px margins
- Subtle texture: very subtle dot pattern on felt

- **Dealer area (top of table):**
  - "Dealer" label Calibri 11px ivory muted, top-left of table
  - Two cards: one face-up (7 of Hearts — show suit and number clearly), one face-down (ivory card back with ghost pattern)
  - Card design: ivory #FFF6E8 background, wine dark suit symbols, number in Georgia bold

- **Your hand area (bottom of table):**
  - "You" label Calibri 11px ivory muted, bottom-left
  - Two cards face up: 8 of Clubs, King of Spades
  - Cards styled as above — ivory with wine dark suits

- **Score display centered between hands:**
  - "Your hand: 18" Georgia bold 28px #FFF6E8
  - Below smaller: "Dealer shows: 7" Calibri 14px #B99AB6

**Action buttons (below table, outside felt):**
- Two equal-width buttons 50/50:
  - "HIT" — red button #A5162A, ivory text, left
  - "STAND" — ivory outline, red text #A5162A, right
  - Both 52px tall, rounded 12px

**Shield credit teaser (below buttons):**
- Small amber bar: "🛡 One more card to 21 = free Shield credit"

**Boo mascot:** Boo Surprised 36px floating top-right corner of the card table area.

---

### State C: Blackjack! (Hit 21 exactly)

### STITCH PROMPT:

Design the Blackjack 21 celebration screen for GHOST dating app. The user hit 21 exactly and won the best possible outcome.

**Background:** Dark wine #4A1018 with red particle burst radiating from center (show as colored dot scatter illustration).

**Celebration elements:**
- "BLACKJACK!" Georgia bold 56px #EF9F27 (gold) centered — most dominant text on screen
- Small sparkle star icons scattered around the word in ivory and gold
- Boo Love mascot 100px centered below the text, with a tiny illustrated crown above the top hat
- Floating hearts and stars 8–10 total scattered across upper screen

**Result summary card (ivory #FAF0E0, rounded 20px, shadow heavy):**
- Sofia's circular photo 48px + "Sofia, 26" Georgia bold
- "You played your best hand for her." italic Calibri 14px #6B3040
- Divider
- "✓ Bond Proposal priority" green check Calibri 14px
- "✓ Top of Sofia's notifications" green check
- "✓ Free Ghost Shield credit applied" amber check with shield icon

**Shield credit badge (prominent):**
- Large amber pill: "🛡 1 Ghost Shield Credit — Applied to first date with Sofia"
- Calibri 13px: "Your first bonded date with Sofia is already protected."

**CTA:**
- Red button: "Send Bond Proposal →"
- Small text: "or return to feed if you prefer to chat first"

---

### State D: Bust State

### STITCH PROMPT:

Design the bust/over-21 state for Blackjack in GHOST dating app.

**Background:** Muted blue-gray #9FB4C7 — neutral, not devastating.

**Table shows:** Final cards with total over 21, e.g. 8 + King + 5 = 23
- "Your hand: 23 — BUST" Georgia bold 24px #E24B4A on table

**Result panel (slides up):**
- Boo Neutral mascot 64px — looking calm, not sad
- "Over 21." Georgia bold 26px #4A1018
- "You moved on from Sofia." Calibri 14px #6B3040
- "She drops to standard signal status."
- Divider
- "But you earned points toward your Risk Taker archetype." Calibri 12px #B99AB6 italic

**Encouragement note:**
- Small ivory card: "You still have [X] hands left. Keep playing."

**Progress dots updated:** Dot 2 now shows an X mark instead of check.

**Continue button:** "Next Hand →" red button

---

## CONNECTION GAME 1 — THIS OR THAT

### State A: Waiting for Other Player

### STITCH PROMPT:

Design the waiting screen for This or That connection game in GHOST dating app chat.

**Background:** Ivory #FFF6E8, this is the chat-adjacent context.

**Modal sheet (85% screen height, slides up):**
- Handle bar top
- Sheet bg: dusty lavender #B99AB6
- "This or That" Georgia bold 22px #4A1018 centered + small game controller icon
- Subtext: "10 choices · 45 seconds · find your overlap"

**Waiting state:**
- Your avatar 48px + "Ready" green pill
- Connection dots animation (three dots) connecting to:
- Sofia's avatar 48px (slightly dimmed) + "Waiting..." amber pill

**Loading animation:**
- Gentle pulse on Sofia's avatar
- "Waiting for Sofia to join..." Calibri 13px #6B3040 italic centered

---

### State B: Active Question (Both players in game)

### STITCH PROMPT:

Design the active This or That question screen for GHOST dating app.

**Full screen game state (replaces chat temporarily):**
**Background:** Deep teal-gray #3A5060.

**Progress:**
- Progress bar top: thin red bar filled to 30% (question 3 of 10)
- "3 / 10" right-aligned ivory Calibri 12px

**Timer:**
- Circular timer 48px centered showing countdown number "12" Georgia bold 24px ivory
- Ring around timer fills clockwise, red #A5162A

**Question:**
- Georgia bold 28px #FFF6E8 centered: "Coffee"
- "or" Calibri 16px #B99AB6 italic centered
- Georgia bold 28px #FFF6E8 centered: "Cocktails?"

**Choice buttons (large, 50/50 horizontal split):**
- Left button: ivory card 160px × 120px, rounded 20px, coffee cup icon 40px centered, "Coffee" Georgia 16px bold #3A1A20 below icon
- Right button: cocktail glass icon, same structure, "Cocktails"
- Neither selected yet (idle state)
- On tap: selected button fills with #A5162A, ivory text, slight scale up 1.02
- Other button: dims slightly

**Both answered indicator:**
- Small pill below buttons: appears when both answered: "Both answered ✓" amber
- Then auto-advances after 0.5s

---

### State C: Results Screen

### STITCH PROMPT:

Design the This or That results screen for GHOST dating app after all 10 questions.

**Background:** Pale mint #D7E8DF — success/calm.

**Match percentage (dominant):**
- Georgia bold 56px #A5162A centered: "80%"
- Calibri 16px #085041 centered: "You two matched on 8 of 10"

**Boo Love 56px centered below percentage.**

**Matched items (visual grid):**
- 8 green check pills in a wrap grid: "Coffee ✓" "Night owl ✓" "Homebody ✓" etc.
- Styled: #E1F5EE bg, #085041 text, checkmark icon

**Non-matched items:**
- 2 red X pills: "Beach ✗" "Morning ✗"
- Styled: #FCEBEB bg, #A32D2D text, X icon

**Conversation starter:**
- Ivory card rounded 16px: "💬 You could ask her: 'So if you're a night owl too, what's your go-to midnight activity?'"

**Action buttons:**
- Red primary: "Keep Chatting →"
- Outline: "Play Two Truths →"
- Outline: "Jump to Date Planner →"

---

## CONNECTION GAME 3 — DATE PLANNER

### State: Overlap Result + Bond Proposal

### STITCH PROMPT:

Design the Date Planner results screen for GHOST dating app. Both users matched on most preferences and a Bond Proposal is now available.

**Background:** Blue-gray #9FB4C7 — DeFi energy starting to appear.

**Header:**
- "Date Planner" Georgia bold 22px #4A1018
- "You matched on 2 of 3" subtext Calibri 13px #6B3040

**Overlap reveal cards (3 rows):**

Row 1 — Match:
- Left: your choice icon + "Evening" + right: Sofia's choice + "Evening"
- Center: large green check ✓ 24px
- Background: #E1F5EE very light green tint

Row 2 — Match:
- "Casual + easy" both sides
- Center: large green check ✓

Row 3 — Differ:
- Your choice: "Santurce" left
- Sofia's choice: "Condado" right
- Center: amber dot · "Close enough" Calibri 11px #633806

**Venue suggestion card (ivory, prominent, with red top-left accent bar):**
- "Perfect Spot" Georgia bold 16px #4A1018
- Venue name: "Café Tresbé" Georgia 18px bold
- Address: "150 Luna St, Santurce — halfway between you both"
- Tags: "Casual ✓ · Evening ✓ · Coffee & wine"
- Photo placeholder 80px × 80px right side, rounded 12px

**Bond Proposal trigger (the moment this screen becomes DeFi):**
- Thin separator
- "Ready to make it official?" Georgia 16px italic #4A1018 centered
- Amber glow around the area below
- Large red button 56px: "🔒 Post Bond — Make It Happen"
- Small text: "Both post 10.00 USDC · Returned if you both show up"

**Boo Surprised** 32px bottom-right, reacting to the Bond moment.
