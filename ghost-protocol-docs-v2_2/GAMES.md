# GHOST Protocol — Games Specification

## Overview

There are two distinct game layers in GHOST. They serve completely different purposes and happen at different moments in the user journey.

**Discovery Games** — happen before matching. Three sequential games played solo against the system. Purpose: create the ritual of finding matches, reveal behavioral signals, make access feel earned.

**Connection Games** — happen after mutual signal, inside the chat. Purpose: break the ice, reveal compatibility, and naturally transition to date planning and bond posting.

---

## DISCOVERY GAMES — The Three-Chapter Sequence

The three discovery games run in a fixed order. They are not interchangeable options. Every 12 hours the cycle resets and all three chapters become available again.

### Timing

Every 12 hours: a new pool of potential matches is generated for the user.
The cycle is tied to a server-side clock, not the user's local time.
All users in the same city share the same 12-hour reset rhythm.
This creates a shared social moment — "the wheel just spun, who showed up today."

---

### Chapter 1 — Date Roulette (the daily reveal)

**Purpose:** Generate today's match pool. Create the ritual of daily discovery. Set the scarcity mechanic.

**What the user sees:**
A spinning roulette wheel animation on screen. Red and black sections. After 3 seconds it lands on a result. The result determines the size and quality of today's match pool.

**The actual mechanic (server-side logic):**
The wheel landing is cosmetic. The real logic runs before the animation starts. The server selects today's match pool based on:
- User preferences (age range, location radius, gender)
- Behavioral archetype compatibility (see REPUTATION.md)
- Reputation tier filtering (Phantom Elite users see higher-tier pools)
- Geographic proximity (Supabase PostGIS query)

The wheel result maps to pool size:
- Red = standard pool (12 profiles)
- Black = expanded pool (18 profiles)
- Green (rare, 1 in 20 chance) = premium pool (24 profiles including Phantom Elite users)

**Hardcoding for MVP:**
Pool sizes are fixed at 12/18/24 for devnet. The green result probability is hardcoded at 5%. No real randomness weighting by reputation tier in MVP — that is roadmap.

**What happens after:**
Profiles appear in a vertical scroll feed. Standard dating app layout. User browses normally.

**Reset rule:**
At next 12-hour mark, unsignaled profiles from the previous pool cycle out. They may reappear in future pools. A user never sees the same profile in consecutive pools.

---

### Chapter 2 — Risk Ladder (the pursuit mechanic)

**Purpose:** Let the user express how much they want to pursue a specific profile. Reveal risk tolerance as a behavioral signal. Gate access to profile depth based on commitment level.

**Trigger:**
User taps the Risk Ladder button on any profile card. This activates the ladder for that specific profile.

**What the user sees:**
A vertical ladder on screen. A glowing token starts at the bottom (1.5x level). The token climbs automatically — one rung per second. The user can tap "Cash Out" at any time. If they wait too long past the peak, the token crashes and falls.

**The ladder levels and what they unlock:**

Risk Ladder uses three official rungs. It determines priority and access, not money.

| Multiplier | What Unlocks | Crash Risk |
|-----------|-------------|-----------|
| 1.5x | Standard Signal (joins normal queue) | None — safe zone |
| 3.0x | Priority Signal (pushed forward in their queue) | Crash chance: 15% |
| 5.0x | Platinum Access (unlock deeper profile access before committing) | Crash chance: 50% |

**Crash outcome:**
Token falls. User enters a 6-hour cooldown for that specific profile. They can still pursue other profiles. The cooldown is profile-specific, not app-wide.

**What "priority signal" means:**
When a user sends a 3.0x Signal, their signal appears pushed forward in the recipient's queue. It is a social signal of genuine interest, not just an algorithmic bump.

**The behavioral signal captured:**
Every ladder play is recorded in Supabase. Over 10+ plays, the system calculates the user's average cash-out level. This becomes part of their behavioral archetype:
- Consistently cashes out at 1.5-2x → Patient archetype
- Consistently pushes to 3-4x → Strategist archetype
- Frequently crashes → Risk Taker archetype
- Wildly inconsistent → Wildcard archetype

**Hardcoding for MVP:**
Crash probabilities are hardcoded percentages checked against a random number at each rung transition. No dynamic adjustment based on pool conditions. The 6-hour cooldown timer is stored in Supabase, not on-chain.

**What does NOT happen:**
The multiplier does not affect money. No USDC is at stake during Risk Ladder. The word "bet" is never used in the UI. The framing is always about access and priority, never about wagering.

---

### Chapter 3 — Blackjack 21 (the finalist decision)

**Purpose:** From the profiles the user pursued via Risk Ladder in today's session, surface the top three and let the user play a final game to determine which one gets their Bond Proposal priority.

**Trigger:**
After the user has played Risk Ladder on at least three profiles in the current 12-hour cycle, a "Finalists" card appears at the top of their feed. Tapping it enters Blackjack mode.

**How finalists are selected:**
The system ranks the user's Risk Ladder plays from the current cycle by the highest multiplier achieved without crashing. Top three become the finalists. Ties broken by recency.

**What the user sees:**
Three profile cards side by side at the top. Below each card, a Blackjack hand plays out. Standard 3-card hand against a dealer hand. User sees their two cards, one dealer card face up. Choices: Hit or Stand.

**One hand per finalist:**
The user plays three quick hands, one per finalist. Approximately 30 seconds total.

**Results and what they mean:**

| Hand Result | Outcome |
|------------|---------|
| Blackjack (21 exactly on first two cards) | That finalist gets a Bond Proposal + free Shield credit pre-applied |
| Closest to 21 without busting | That finalist gets Bond Proposal priority (top of their notification stack) |
| Bust | That finalist drops to standard signal status |
| All three bust | System selects closest-to-21 bust as priority. No shutout possible. |

**The Ghost Shield credit on Blackjack:**
If the user hits 21, one Shield credit is applied to the first bonded date with that person. This credit comes from the user's existing Shield subscription if they have one. If they have no subscription, they receive one free credit — but this is capped at one per 30-day cycle to prevent farming. This cap is hardcoded in MVP.

**Deck mechanics:**
Standard 52-card deck. Shuffled server-side at the start of each Blackjack session. Face cards = 10. Aces = 11 or 1 (standard rules). No splitting. No doubling down in MVP. Hit or Stand only.

**Hardcoding for MVP:**
Card deck shuffle uses Math.random() in the API route. Not cryptographically verified. This is acceptable for MVP because no real money depends on the card outcome — it only determines notification priority, not financial outcomes.

---

## CONNECTION GAMES — After Mutual Signal

These games live inside the chat interface. Either user can launch one at any time after mutual signal is established. The games are not required — regular messaging is always available. The games are a structured alternative to the blank-message anxiety of "what do I say first."

### Rule for all connection games: completable in under 90 seconds by a first-time player.

---

### Connection Game 1 — This or That

**Purpose:** Find common ground fast. Create an instant conversation starter.

**What happens:**
10 rapid binary choices appear simultaneously for both users. Each choice is pulled from interest tags on both profiles — the system finds topics where both profiles have overlapping or complementary interests and builds questions around them.

Both users answer independently at the same time. After all 10 choices, results reveal side by side.

**Example choices:**
- Coffee or cocktails?
- Plan everything or figure it out?
- Beach or mountains?
- Stay in or go out?
- Morning or night?

**The outcome:**
A match percentage appears. "You two agreed on 7 of 10." Below that, two buttons: "Send them a message about it" (opens chat with that stat pre-populated) or "Play again" (new set of questions).

**Hardcoding for MVP:**
Question bank of 50 pre-written This or That pairs. System selects 10 randomly. No AI generation. The interest-tag matching logic is simplified — if both profiles have "coffee" as an interest, coffee-adjacent questions are weighted higher. This is a simple keyword match, not ML.

---

### Connection Game 2 — Two Truths, One Lie

**Purpose:** Surface personality. Create genuine surprise and humor. Give both people something real to react to.

**What happens:**
User A writes three statements about themselves. User B sees all three and picks which one is the lie. Then User B writes three statements. User A picks theirs.

**UI constraints:**
Each statement has a 60-character limit. No emojis in statements (prevents visual tricks). Statements must be submitted before seeing the other person's.

**The outcome:**
Both picks are revealed simultaneously. Right or wrong, the reaction is the conversation. The app shows "You got it right" or "Nope — here's what was actually true." Then the chat opens pre-populated with that context.

**Hardcoding for MVP:**
Pure user-generated content. No moderation AI in MVP — content is flagged by community report only. Character limits enforced client-side and server-side. The game state (who submitted what, who guessed what) is stored in a Supabase `connection_games` table with a `game_type` column.

---

### Connection Game 3 — Date Planner

**Purpose:** Replace the awkward "so what do you want to do" conversation with a structured overlap reveal that ends with a natural Bond Proposal.

**What happens:**
Three simultaneous choices, each on its own screen:

Screen 1 — When: Daytime / Evening / Late Night
Screen 2 — Vibe: Casual and easy / Active and outdoors / Something a bit nicer
Screen 3 — Where: [3 neighborhoods shown based on midpoint between both users' locations]

Both users see their own choices before submitting. After both submit, overlap is revealed.

**The overlap reveal:**
- 3/3 match: "You're completely aligned. Here's one spot that fits perfectly." → venue suggestion appears → Bond Proposal button appears
- 2/3 match: "Pretty close. You differ on [X]. Here are two options that split the difference." → two venue suggestions → Bond Proposal button appears
- 1/3 or 0/3 match: "You two have very different ideas about a good time. That might be interesting." → open text field for negotiation → no auto Bond Proposal

**The Bond Proposal flow from Date Planner:**
If Bond Proposal button appears and both tap it within 60 seconds of each other, the Bond flow initiates automatically. The venue from Date Planner is pre-filled as the date location anchor for the Proof of Presence oracle.

**Venue suggestions:**
In MVP, venues are pulled from a hardcoded Supabase table of manually curated venues by city. No live API integration (Yelp, Google Places) in MVP. That is roadmap.

**Hardcoding for MVP:**
Neighborhood midpoint is calculated as the geographic average of both users' stored neighborhoods (not precise GPS — neighborhood-level only for privacy). Venue table is seeded manually for the launch city.

---

## Game State Management

All game sessions are stored in Supabase with the following structure:

```
discovery_game_sessions
- id
- user_id
- game_type (roulette | risk_ladder | blackjack)
- cycle_start_timestamp
- profile_target_id (null for roulette)
- result (json — varies by game type)
- archetype_signal (patient | strategist | risk_taker | wildcard | null)
- created_at

connection_game_sessions
- id
- match_id (references matches table)
- initiator_user_id
- game_type (this_or_that | two_truths | date_planner)
- state (pending | active | completed)
- result (json)
- bond_proposed (boolean)
- created_at
```

No game state is stored on Solana. Games are off-chain entirely. Only the bond — initiated from Date Planner or from Blackjack — touches the Solana program.

---

## What Claude Should Know When Building the Games

1. The 12-hour cycle is server-enforced. The client never controls when the cycle resets.
2. Risk Ladder crash probability is a simple `Math.random() < crashProbability` check server-side at each rung transition. Never client-side — the client only renders what the server confirms.
3. Blackjack hands are dealt server-side. The client never sees the full deck.
4. Connection games are symmetrical — both users must submit before either sees results. Use Supabase Realtime to sync state between both clients.
5. No game involves real money. The word "bet" and the word "gamble" never appear in UI copy.
6. The Bond Proposal is the only moment that touches the Solana program. Everything before it is off-chain.
