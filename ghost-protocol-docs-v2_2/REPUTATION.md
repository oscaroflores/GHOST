# GHOST Protocol — Reputation, Tiers, Archetypes & Social Dynamics

## The Core Idea

Reputation in GHOST is your on-chain proof that you are worth meeting. It is built by behavior, not by self-reporting. It cannot be bought, transferred, or faked. It compounds every time you honor a commitment and degrades every time you ghost someone.

It is the FICO score for showing up.

---

## The ReputationSBT (Soulbound Token)

One SBT per wallet. Created automatically on a user's first accepted bond. Non-transferable. Lives on Solana.

**On-chain fields:**
```rust
pub struct ReputationSBT {
    pub wallet: Pubkey,
    pub honored_dates: u16,      // incremented on settle_honor
    pub ghost_events: u16,       // incremented on settle_ghost
    pub reputation_score: u16,   // computed field
    pub tier: u8,                // 0-3
    pub last_updated: i64,       // Unix timestamp
    pub bump: u8,                // PDA bump
}
```

**Score formula:**
```
reputation_score = max(0, (honored_dates × 10) - (ghost_events × 15))
```

Ghost events are penalized 1.5× more than honors are rewarded. This reflects the asymmetric social harm of ghosting versus the incremental trust-building of showing up.

**Score is capped at 999.** No user needs a score above 999 for any tier or feature unlock.

---

## The Four Reputation Tiers

Tier is computed from the reputation score and displayed publicly on every profile.

| Tier | Name | Score Range | Honored Dates Minimum | Visual |
|------|------|------------|----------------------|--------|
| 0 | Ghost Apprentice | 0–49 | 0–5 | Ghost outline, unfilled |
| 1 | Trusted Dater | 50–149 | 6–15 | Filled ghost + checkmark |
| 2 | Verified Ghost | 150–299 | 16–30 | Boo mascot with monocle |
| 3 | Phantom Elite | 300+ | 31+ | Top-hat Boo in gold |

**Tier determines:**
- Bond amount required (see BOND_SYSTEM.md)
- Shield credit cost (Phantom Elite pays 20% less per credit)
- Position in Roulette pools (higher tiers appear in more pools)
- Priority in Risk Ladder signals (Verified + Phantom signals glow differently)
- Access to exclusive match pools (Phantom Elite only appears in Platinum pools)

**Tier downgrade:**
Tiers can go down. A ghost event sufficient to drop the score below a tier threshold immediately triggers a tier downgrade. The visual badge changes on the user's profile. There is no grace period. This is intentional — the consequence is immediate and visible.

---

## The Four Behavioral Archetypes

Archetypes are computed from Risk Ladder behavior and displayed on profiles alongside the tier. Unlike tiers, archetypes do not have a value judgment — there is no "best" archetype. They are personality signals for compatibility matching.

**How archetypes are computed:**

The system tracks the last 20 Risk Ladder plays for each user. For each play, it records the cash-out rung (1.5x, 3.0x, or 5.0x) or 0 for crash. The archetype is determined by the distribution of these plays.

```
Mostly 5.0x attempts (or crash rate ≥ 40%) → RISK TAKER
Mostly 3.0x cash-outs with low crash rate → STRATEGIST
Mostly 1.5x cash-outs with very low crash rate → PATIENT
No dominant rung + mixed outcomes → WILDCARD
```

**What each archetype means:**

**The Risk Taker** pushes multipliers hard, crashes sometimes, signals confidence and boldness. Matches well with Patient archetypes (who provide stability) and other Risk Takers (shared energy). The algorithm surfaces more Risk Taker profiles in their Roulette pool.

**The Strategist** waits for the right moment, rarely crashes, plays Blackjack carefully. Signals deliberateness and planning. Matches well with other Strategists and with Wildcards who want someone grounded.

**The Patient One** cashes out early, values certainty over upside. Signals reliability and groundedness. Matches well with Risk Takers (complementary energy) and other Patient users. Bond amounts are historically lowest for this archetype because they rarely crash.

**The Wildcard** is unpredictable. Sometimes patient, sometimes aggressive, no dominant pattern. Signals spontaneity. The algorithm treats Wildcards as broadly compatible — they appear in a wider variety of pools. Many people find this badge intriguing on a profile.

**Archetype update frequency:** Recomputed after every Risk Ladder play using a rolling 20-play window. The archetype on a profile reflects who you are now, not who you were six months ago. New users with fewer than 5 plays show "Still discovering..." instead of an archetype.

**What archetypes affect:**
- Roulette pool composition (compatible archetypes weighted higher)
- Profile display (visible to anyone viewing the profile)
- Matching algorithm (archetype compatibility score added to overall match score)
- Nothing financial — archetypes do not affect bond amounts or Shield costs

---

## The Social Feed — Story Posts

After every resolved bond (honor or ghost), both parties are prompted to post an optional anonymous story. One sentence. 120 characters max.

**What can be in a story:**
- The vibe of the date ("He was 10 minutes early and had already ordered coffee.")
- The outcome in plain language ("She didn't show.")
- Something true and specific ("We ended up staying three hours.")

**What cannot be in a story:**
- Names (the system strips any text that matches known user names in the database)
- Location information beyond "downtown" or neighborhood level
- Anything flagged by the community report system

**Stories are public but anonymous.** They show the city, the date type (first date, second date, etc.), and the resolution (honored / ghosted). They do not show wallet addresses, usernames, or any identifying information.

**The story feed:**
Accessible from the home screen. Filtered by city. Shows the last 48 hours of stories by default. A ghost story shows the ghost emoji. An honor story shows a heart emoji. No names. Just signals.

This feed serves three purposes:
1. Social proof that the system works (real dates are happening)
2. A reason to open the app even when not actively dating
3. A viral surface — screenshots of the feed are shareable without exposing anyone

---

## Friend Accountability — Referral Reputation Stakes

When a user refers a friend to GHOST, a soft social bond is created between their reputation records in Supabase (not on-chain in MVP).

**How it works:**
- User A refers User B using a referral link
- Supabase records the referral relationship
- When User B has a bond resolve:
  - Honored: User A gets +0.5 to their Supabase-side reputation modifier
  - Ghosted: User A gets -1.0 to their Supabase-side reputation modifier

**The modifier:**
The referral modifier is a Supabase-only field that adds to the displayed reputation score on the UI. It does not change the on-chain SBT score. The on-chain score is the trustless source of truth. The modifier is a social layer on top.

**Why not on-chain:**
On-chain reputation updates require transactions (gas costs). Small incremental adjustments from referral behavior are not worth the gas overhead. The referral modifier is display-only social context, not financial collateral.

**The maximum modifier impact:**
Capped at +15 (maximum 30 successful referrals contributing) and -30 (maximum 30 ghost referrals). A user's displayed score cannot be modified by more than this in either direction. Prevents farming schemes where someone refers 1,000 bots.

---

## Reputation in the Matching Algorithm

The matching algorithm runs server-side in a Next.js API route when generating Roulette pools. It is not on-chain. It uses the Supabase reputation mirror plus user preferences.

**Factors weighted in pool generation:**

```
match_score = 
  preference_match × 0.30        (age, location, gender preferences)
  + archetype_compatibility × 0.25  (compatible archetypes weighted higher)
  + reputation_tier × 0.20        (higher tiers appear in more pools)
  + activity_recency × 0.15       (users active in last 24h weighted higher)
  + mutual_connections × 0.10     (shares a referral network connection)
```

**Archetype compatibility matrix:**

| Your Archetype | Best Matches | Good Matches | Neutral |
|---------------|-------------|-------------|---------|
| Risk Taker | Patient, Risk Taker | Wildcard | Strategist |
| Strategist | Strategist, Wildcard | Patient | Risk Taker |
| Patient | Risk Taker, Patient | Strategist | Wildcard |
| Wildcard | Strategist, Risk Taker | Patient | Wildcard |

**MVP hardcoding:** The archetype compatibility matrix is a hardcoded dictionary in the API route. No ML model. The weights in the match score formula are hardcoded constants. Tuning them based on outcome data is a roadmap item.

---

## Venue Partnerships (Roadmap, Not MVP)

Venue partners register with GHOST and provide:
- Their GPS coordinates (precise, for oracle use)
- Their WiFi BSSID (fallback for indoor GPS issues)
- A discount or perk for GHOST bonded dates checking in

In return, venues get:
- Guaranteed-showing customers (bonded daters do not flake)
- A "GHOST Verified Venue" badge on their profile in the app
- Aggregate data on how many bonded dates happened there (no personal data)

**In MVP:** Venue table is manually curated in Supabase. No partnership program exists. The venue list is used for Date Planner suggestions and as GPS anchors for the presence oracle simulation.

---

## What Claude Must Remember About Reputation

1. The on-chain SBT is the source of truth for financial purposes (bond amounts, Shield eligibility).
2. The Supabase mirror is the source of truth for display purposes (faster queries).
3. Archetypes are entirely off-chain and do not affect money — only matching and display.
4. The referral modifier is entirely off-chain and display-only.
5. Tier badges update immediately when the SBT updates (via webhook → mirror → Realtime push).
6. No reputation feature requires the user to do anything — it all updates automatically from bond resolution events.
7. Never let reputation data be used to discriminate beyond what is explicitly documented here. A user with ghost events can still use the app — they just pay more and are shown less prominently.
