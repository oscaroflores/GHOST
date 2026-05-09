# GHOST — Product Source of Truth

**Version:** Core Alignment v1  
**Purpose:** This document defines the official product narrative, user journey, game logic, bond system, social layer, and DeFi engine for GHOST.

---

## 1. Core Product Definition

GHOST is a dating app where playful games create matches, commitment bonds reduce ghosting, and on-chain reputation rewards people who actually show up.

The product is defined by three sequential principles:
- **Games create users.**
- **Bonds create commitment.**
- **DeFi creates the business model.**

This sequence is the emotional hook of the product.

GHOST has three distinct layers, each speaking to a different audience:
- **The Games** are for normal daters.
- **The Ghost Bond** is for people tired of being ghosted.
- **The DeFi Engine** is for crypto-native users, judges, investors, and underwriters.

---

## 2. The Three-Layer System

### Layer 1 — The Games
The games are the consumer-facing dating experience. They are free to play, social, lightweight, and designed to replace passive swiping with intentional interaction. They do not involve money and are not gambling.

**Official framing:** *“The games help you discover people, reveal personality, and turn awkward dating moments into playful decisions.”*

### Layer 2 — The Ghost Bond
The Ghost Bond is the core product. It is a mutual commitment deposit before a date. Both people put down a small USDC deposit. If both show up, both get their deposit back. If one person ghosts, the ghoster’s deposit goes to the person who showed up.

**Official framing:** *“It’s like a reservation deposit for dating. If we both show up, we both get our money back. If you ghost me, I get compensated.”*

### Layer 3 — The DeFi Engine
The DeFi engine powers the business model behind the scenes. This is where escrow, yield, treasury management, Shield coverage, underwriter products, and open protocol infrastructure live. This layer should only be explained after the user understands the games and the bond.

**Official framing:** *“GHOST uses DeFi infrastructure to make dating commitments programmable, verifiable, and financially sustainable.”*

---

## 3. Full User Journey

### Step 1 — Date Roulette Opens the Day
Every 12 hours, Date Roulette spins and reveals a fresh pool of potential matches. This is not a game against another person; it is the daily discovery ritual. The roulette creates rhythm, scarcity, and a reason to open the app again.

**User Flow:**
1. User opens GHOST.
2. Date Roulette spins.
3. A curated pool of profiles appears, selected based on location, preferences, reputation tier, and behavioral archetype.
4. The pool lasts until the next 12-hour reset.

**Official logic:** Date Roulette is the daily reveal. It replaces endless scrolling with a time-sensitive pool of people worth checking today.

### Step 2 — The Discovery Feed
After the Roulette reveals the pool, the user enters a familiar vertical scroll feed. The improvement is not replacing the feed, but making every card more intentional. Each card shows a photo, first name, age, short bio, behavioral archetype, and reputation tier.

**Interaction Rules:**
- **Scroll:** Browse profiles normally.
- **Single tap:** Open full profile.
- **Double tap:** Send a **Signal** (the official term for a "Like"). A Signal costs nothing and simply tells the other person: *“I’m interested.”*

### Step 3 — Risk Ladder Activates Interest
The Risk Ladder activates when the user finds someone they want to pursue. It determines priority, access, and match quality, not cash.

**Official framing:** *“Risk Ladder lets you decide how much effort you want to put behind a Signal.”*

- **1.5x (Standard Signal):** Enters the normal match queue.
- **3x (Priority Signal):** The Signal is pushed forward in the other person’s queue.
- **5x (Platinum Access):** Unlocks deeper profile access (full photo gallery, reputation, bonded history, etc.) before committing to the Signal.
- **Crash:** The user cannot Signal that specific person for 6 hours (a cooldown to prevent spam and encourage intentionality).

### Step 4 — Blackjack Picks the Top Match
After the user plays Risk Ladder across several profiles, the system identifies the top three matches based on ladder pushes, mutual Signals, compatibility, reputation, and archetype fit.

The user then plays one Blackjack hand per finalist:
- **Best hand closest to 21:** That finalist becomes the top match.
- **Exact 21:** The user earns a Ghost Shield credit for that date.
- **Bust on all three:** The system randomly selects one finalist.

**Official framing:** *“Roulette reveals the pool, Risk Ladder narrows the field, Blackjack picks your top match.”*

---

## 4. After the Games: Normal Dating App Behavior

Once the game sequence is complete, the experience returns to familiar dating app behavior. The user scrolls profiles, sends Signals, opens chats, and talks normally. The games are the entrance ritual; they should not make the whole app feel exhausting.

After a mutual Signal, chat unlocks with a short prompt to reduce blank-screen anxiety. Either person can tap "Play" inside the chat to launch a mini connection game.

---

## 5. Mini Connection Games

These games happen inside chat after a match. Their job is to move the conversation from *“Hey.”* to *“We should actually meet.”* Every game is completable in under 90 seconds.

- **This or That:** Both users answer 10 rapid binary choices (e.g., coffee or cocktails?). The app shows an overlap score and a playful result, giving them an immediate thing to talk about.
- **Two Truths, One Lie:** Each user writes two true statements and one false. The other person guesses the lie. Getting it right feels good; getting it wrong is funny.
- **Date Planner:** The most important mini game. Both users privately choose a preferred date time, vibe, and location. The app reveals the overlap and suggests a venue. If both tap *“I’m in,”* the Bond Proposal appears automatically.

**Official framing:** *“Date Planner turns the awkward logistics of meeting into a game that ends with a real commitment.”*

---

## 6. Bond Proposal

The Bond Proposal appears after Date Planner creates enough overlap. Once both users confirm the venue, time, and bond amount, they each deposit USDC. Funds move into the bond escrow, the date record is created on-chain, and Proof of Presence rules are locked.

---

## 7. Ghost Bond System

The Ghost Bond is a security deposit, not a bet. The protocol does not pay users a cash reward for successful dates. The reward is reputation, not cash.

**Official MVP Bond Model:**
- **New user / no history:** 10 USDC
- **5+ honored dates:** 7 USDC
- **1+ ghost event:** 15 USDC
- **3+ ghost events:** 25 USDC + Shield unavailable + visible warning

The bond amount itself is a trust signal.

**Mutual Cancel Window:** Users have a 2-hour window after confirmation to cancel. If both cancel, they receive a full refund with no penalty or reputation impact.

**Successful Date Resolution:** Both deposits are returned. Reputation updates. An SBT (Soulbound Token) mints. Future bond requirements may decrease.

**Ghosted Date Resolution:** The ghoster’s deposit transfers to the present party. A ghost event is recorded. The present party receives a Shield top-up (if active). The ghoster’s future bond requirement increases.

### Block 7.1: Resolution State `PENDING_LIQUIDITY` and UX Timing Clarification

Ghost Bond resolution adds `PENDING_LIQUIDITY` for valid claims delayed by DeFi liquidity stress, and clarifies that 2.4s is a UX target rather than a smart-contract guarantee.

[FACT] Ghost Bond is the official product term for the mutual deposit created before a Bonded Date. Source: GHOST SOT Section 16 official product language, validated 2026-05-09.

[FACT] The requested update requires adding a resolution state named `PENDING_LIQUIDITY`. Source: user-provided update instruction, 2026-05-09.

[FACT] The requested update requires clarifying that 2.4s is a UX promise, not a smart-contract guarantee. Source: user-provided update instruction, 2026-05-09.

[ASSUMPTION] The 2.4s timing target refers to normal-condition user experience for resolution feedback or perceived settlement completion. Falla si: an audited smart contract or SLA explicitly guarantees final payout within 2.4s under all liquidity conditions.

**State Rule**

[ENFORCED ON-CHAIN] A Ghost Bond resolution that is valid but cannot be paid immediately due to DeFi Engine stress mode must transition to `PENDING_LIQUIDITY`.

[ENFORCED ON-CHAIN] `PENDING_LIQUIDITY` preserves the resolved entitlement of each party and must not reopen attendance adjudication.

[ENFORCED ON-CHAIN] Once sufficient liquid reserves are available, `PENDING_LIQUIDITY` claims must be settled according to the deterministic ordering rule defined by the DeFi Engine circuit breaker.

[ASSUMPTION] The Games layer should display this as delayed payout rather than failed resolution. Falla si: product review chooses a different UX message for stress events.

**Why this and not overloading an existing failed or pending state:**
- Alternativa rechazada: Reuse a generic pending, failed, or disputed state.
- Razón concreta del rechazo: Liquidity delay is not an attendance dispute and not a failed Ghost Bond outcome; it is a valid claim awaiting available liquidity.
- Revisitar cuando: the state machine is redesigned with richer settlement sub-states.

**Tradeoffs accepted:**
- Lose: Adds one more state to the Ghost Bond lifecycle.
- Why acceptable: The extra state prevents incorrect user interpretation and preserves deterministic settlement semantics.
- Mitigation: Keep the state narrowly scoped to liquidity stress and hide DeFi-provider complexity from higher product layers.

**Metadata:**
- timestamp_created: 2026-05-09
- timestamp_validated: 2026-05-09
- source: investigación externa + análisis cruzado SOT
- status: ACTIVE
- supersedes: Section 7 prior resolution model without liquidity-delay state and any interpretation of 2.4s as an on-chain guarantee

Keywords: ghost bond, pending liquidity, bonded date, proof of presence, resolution state, circuit breaker, 2.4s ux, settlement, on-chain enforcement

---

## 8. Proof of Presence

Proof of Presence verifies attendance using a combination of GPS proximity, time lock, wallet signature, venue check-in, and oracle resolution. The goal is to avoid a manual dispute system. The experience is passive and clean: users arrive near the venue, the app detects the valid time, and the oracle resolves the date automatically.

---

## 9. Ghost Shield

Ghost Shield is commitment protection. Do not call it insurance. Use "Shield coverage" or "protection credit."

**Shield Subscription (MVP):** 12 USDC/month for 4 Shield credits. Unused credits earn yield and can be redeemed.

**Shield Payout Logic:** Shield only pays if the user was ghosted and had an active credit. The payout is always shown separately from the ghoster's bond (e.g., 10 USDC bond + up to 10 USDC Shield top-up). This teaches users what the bond does versus what Shield does.

**Shield Solvency Rule:** Payouts are capped at 10 USDC in MVP. The reserve must remain solvent and aligned with the DeFi Engine 25% liquid solvency floor. Catastrophic payout waves are prorated if needed.

### Block 9.1: Ghost Shield Reserve Alignment With 25% DeFi Liquidity Floor

Ghost Shield reserve accounting must align with the DeFi Engine’s 25% liquid solvency floor while preserving MVP payout cap and proration logic.

[FACT] Ghost Shield is part of the SOT and interacts with Ghost Bond outcomes by providing defined coverage behavior. Source: GHOST SOT Section 9 Ghost Shield, validated 2026-05-09.

[FACT] The MVP Ghost Shield payout cap remains 10 USDC according to the requested update scope. Source: user-provided update instruction, 2026-05-09.

[FACT] The requested update explicitly states that Shield payout cap and proration logic do not change. Source: user-provided update instruction, 2026-05-09.

[ASSUMPTION] Shield reserves are part of the same liquidity-risk surface as Ghost Bond liabilities because Shield payouts can become due during the same correlated disruption events that trigger mass Ghost Bond resolutions. Falla si: Shield reserves are legally, operationally, and contractually isolated from Ghost Bond liquidity.

**Rule**

[ENFORCED ON-CHAIN] Ghost Shield reserve allocation must not cause total liquid coverage across active Ghost Bond liabilities and Shield obligations to fall below the DeFi Engine’s 25% liquid solvency floor.

[ENFORCED ON-CHAIN] Shield payout cap remains 10 USDC for MVP.

[ENFORCED ON-CHAIN] Existing Shield proration logic remains unchanged.

[ASSUMPTION] Shield reserves may be allocated to yield only after the combined system liquidity floor is satisfied. Falla si: Shield is implemented as a fully segregated reserve pool with independent solvency rules.

**Why this and not separate Shield liquidity logic:**
- Alternativa rechazada: Maintain a Shield-specific reserve rule unrelated to the DeFi Engine floor.
- Razón concreta del rechazo: Correlated event risk can trigger both Ghost Bond resolutions and Shield claims; separate liquidity rules could overstate available cash.
- Revisitar cuando: Shield has a legally and technically segregated pool with independent accounting, audited withdrawal guarantees, and stress-tested claim behavior.

**Tradeoffs accepted:**
- Lose: Less Shield reserve capital may be available for yield.
- Why acceptable: Shield trust depends on payout reliability during stressful user events.
- Mitigation: Keep the 10 USDC MVP cap and proration logic unchanged while aligning reserve deployment with the global liquidity floor.

**Metadata:**
- timestamp_created: 2026-05-09
- timestamp_validated: 2026-05-09
- source: investigación externa + análisis cruzado SOT
- status: ACTIVE
- supersedes: Section 9 prior Shield reserve handling not explicitly aligned with Section 13 liquidity floor

Keywords: ghost shield, shield coverage, reserve, 10 usdc cap, proration, solvency floor, 25 percent, correlated resolution, defi engine

**Dynamic Shield Pricing (Version 2):** Pricing becomes reputation-weighted based on on-chain signals only (wallet age, bond history, ghost records, etc.), not private chat data.

---

## 10. Reputation System

Reputation is a social identity. The score is private, but the tier is public, giving users status and a reason to keep showing up.

**Reputation Tiers:**
- **Ghost Apprentice (0–5 bonded dates):** New user. Visual: small ghost outline.
- **Trusted Dater (6–15 honored dates):** Reliable user. Visual: filled ghost with checkmark. Unlocks lower Shield costs and better match quality.
- **Verified Ghost (16–30 honored dates):** High trust. Visual: Boo mascot with monocle. Unlocks priority in pools and premium finalist access.
- **Phantom Elite (31+ honored dates):** Top-tier status. Visual: top hat Boo in gold. Unlocks first placement in Roulette, highest Signal weight, and lowest Shield costs. This status cannot be bought.

---

## 11. Behavioral Archetypes

Behavioral archetypes are generated from how users play the games, not from personality quizzes. They update over time.

- **The Strategist:** Plays carefully, avoids crashes. Signal: Intentional.
- **The Risk Taker:** Pushes high multipliers. Signal: Bold.
- **The Wildcard:** Unpredictable behavior. Signal: Flexible.
- **The Patient One:** Cashes out early. Signal: Reliable.

---

## 12. Social Layer

The social layer makes the product durable and gives people a reason to return beyond setting up dates.

**Story Feed:** After a bonded date, either user can post an optional, anonymous, one-sentence story (e.g., *“We stayed three hours.”*). Stories are city-level and outcome-based, becoming a public pulse of the dating scene.

**Friend Accountability:** Referrals carry a soft reputation stake. If a referred friend honors dates, the referrer gets a small reputation boost. If the friend ghosts, the referrer gets a small reputation dip. This creates accountability without resentment.

---

## 13. DeFi Engine

The business model comes from bond origination fees, yield on bond capital, Shield subscription float, underwriter products, and future venue partnerships.

**Bond Capital Flow:** When a bond is posted, the protocol takes a small origination fee. The principal remains controlled by the native Anchor escrow. Eligible idle capital may be deposited into Kamino as kUSDC to earn yield only after the liquid solvency floor is preserved. When the date resolves, funds are redeemed or paid from liquid reserves. Yield goes to the treasury.

**Origination Fee (MVP):** 0.50 USDC per user, totaling 1.00 USDC per bonded date. The fee is shown clearly before confirmation.

**Treasury Reserve Rule:** A hard rule (enforced by smart contract) that at least 25% of active Ghost Bond liabilities and Shield obligations remains instantly liquid in USDC or equivalent non-yield-locked liquidity. No new yield allocation can violate this floor.

**MVP Treasury Allocation:** Conservative. Kamino/kUSDC for eligible yield allocation on bond and Shield float, plus a liquid USDC reserve for immediate Ghost Bond and Shield payouts.

**Underwriter Products (MVP):** Only one product is presented for MVP: the **Ghost Note** (30-day conservative product). The 90-day (Cuffing Bond) and 365-day (Heartbreak Treasury) products remain on the roadmap.

**Risk Disclosure:** *“Yield comes from bond origination fees, Shield float earnings, and protocol yield spread. Principal is not guaranteed above the USDC level. In a catastrophic ghost wave, payouts may be prorated.”*

### Block 13.1: Yield Provider Strategy — Anchor-Native Escrow With Kamino Primary Allocation

GHOST uses native Anchor-controlled escrow as the settlement authority and routes idle capital to Kamino as the MVP primary yield provider.

[FACT] GHOST requires escrow logic that can atomically enforce Ghost Bond creation, attendance resolution, payout routing, and dispute-state transitions inside Solana smart contracts. Source: GHOST SOT Section 7 Ghost Bond System, validated 2026-05-09.

[FACT] Kamino provides Solana lending vaults and market infrastructure. Source: https://docs.kamino.finance/, accessed 2026-05-09.

[ASSUMPTION] The MVP should use Kamino as the primary yield destination because the external technical review recommended “Anchor nativo + Kamino CPI” and no contrary production constraint was provided. Falla si: legal, security, liquidity, or integration review rejects Kamino before mainnet launch.

**Decision**

[ENFORCED ON-CHAIN] Ghost Bond principal remains owned and resolved by GHOST’s Anchor program, not by an off-the-shelf third-party escrow provider.

[ENFORCED ON-CHAIN] The DeFi Engine may allocate eligible idle escrow capital into Kamino only after preserving the liquid solvency floor defined in Block 13.2.

[ASSUMPTION] MVP allocation uses a primary-provider model: Kamino receives yield allocation after the liquid floor is satisfied. Falla si: audited secondary providers are available and operationally monitored before MVP.

[ASSUMPTION] v2 allocation should support primary + secondary routing across Kamino and at least one alternate Solana lending venue such as MarginFi, Save, Jupiter Lend, or Drift. Falla si: provider integrations add more smart-contract risk than the diversification benefit.

**Why this and not third-party escrow-as-a-service:**
- Alternativa rechazada: Buy escrow from a third-party escrow provider.
- Razón concreta del rechazo: Ghost Bond settlement requires product-specific logic for mutual deposits, attendance resolution, ghoster penalty transfer, Shield interaction, and stress-state handling; generic escrow reduces control over the core game mechanic.
- Revisitar cuando: a provider offers audited Solana-native programmable escrow with custom resolution hooks, DeFi routing, and equivalent on-chain enforceability.

**Tradeoffs accepted:**
- Lose: Faster integration from buying generic escrow infrastructure.
- Why acceptable: Ghost Bond is core protocol behavior, not a commodity payment flow.
- Mitigation: Keep Anchor escrow minimal, audited, and isolated from provider-specific yield adapters.

**Metadata:**
- timestamp_created: 2026-05-09
- timestamp_validated: 2026-05-09
- source: investigación externa + análisis cruzado SOT
- status: ACTIVE
- supersedes: Section 13 prior implicit single-provider DeFi Engine rule and any build-vs-buy ambiguity around escrow authority

Keywords: kamino, anchor, escrow, ghost bond, defi engine, yield provider, solana, cpi, primary provider, secondary provider

### Block 13.2: Solvency Floor — 25% Liquid Reserve for Correlated Resolution Risk

GHOST raises the liquid solvency floor from 15% to 25% to protect against correlated mass-resolution events, not ordinary single-bond withdrawal failure.

[FACT] The previous SOT referenced a lower liquid reserve threshold of 15%. Source: GHOST SOT Section 13 DeFi Engine, validated 2026-05-09.

[FACT] A typical Ghost Bond MVP deposit is described as a small user-level amount, including examples in the 10–25 USDC range. Source: GHOST SOT Section 7 Ghost Bond System, validated 2026-05-09.

[ASSUMPTION] Individual withdrawals for small Ghost Bond resolutions are unlikely to be the primary liquidity failure mode because a single 10–25 USDC resolution is expected to be much smaller than normal pool-level liquidity. Falla si: provider liquidity falls to levels where individual bond exits regularly exceed available instant liquidity.

[ASSUMPTION] The real liquidity risk for GHOST is correlated resolution demand, such as a natural disaster, transit shutdown, public-health incident, venue cancellation, or platform-wide event that causes many Bonded Dates to resolve at once. Falla si: empirical production data shows resolutions remain uncorrelated during major local disruptions.

**Rule**

[ENFORCED ON-CHAIN] The DeFi Engine must maintain at least 25% of total active Ghost Bond liabilities and Shield obligations in immediately liquid USDC or equivalent non-yield-locked liquidity.

[ENFORCED ON-CHAIN] New yield allocations are blocked when liquid reserves are below the 25% floor.

[ENFORCED ON-CHAIN] If yield withdrawal would reduce liquid reserves below the 25% floor, the allocation transaction must fail or route less capital.

[ASSUMPTION] 25% is the MVP solvency floor because it provides a wider buffer for correlated resolution spikes than 15% while still allowing a majority of idle capital to earn yield. Falla si: production stress tests show that 25% materially undercovers correlated resolution demand or unnecessarily suppresses yield.

**Why this and not 15% liquid reserve:**
- Alternativa rechazada: Keep the prior 15% floor.
- Razón concreta del rechazo: 15% does not sufficiently account for correlated mass-resolution risk across many simultaneous Ghost Bond outcomes.
- Revisitar cuando: GHOST has production data showing low correlation between date cancellations, resolution timing, and geographic disruption events.

**Tradeoffs accepted:**
- Lose: Lower maximum yield-bearing allocation.
- Why acceptable: Solvency and timely settlement are more important than incremental yield.
- Mitigation: Revisit the floor with production liquidity telemetry, stress simulations, and provider-specific withdrawal data.

**Metadata:**
- timestamp_created: 2026-05-09
- timestamp_validated: 2026-05-09
- source: investigación externa + análisis cruzado SOT
- status: ACTIVE
- supersedes: Section 13 prior 15% liquidity floor

Keywords: solvency floor, liquid reserve, 25 percent, kamino, correlated resolution, mass withdrawal, ghost bond, defi engine, liquidity risk

### Block 13.3: Circuit Breaker — Stress Resolution Handling for DeFi Liquidity Events

GHOST adds a DeFi Engine circuit breaker for correlated resolution pressure and temporary liquidity shortfall states.

[FACT] The SOT cross-analysis identified no existing multi-provider fallback, no circuit breaker, and no alternate-provider strategy in the prior DeFi Engine documentation. Source: análisis cruzado SOT, 2026-05-09.

[ASSUMPTION] A circuit breaker is required because correlated resolution events may cause aggregate withdrawal demand to exceed immediately liquid reserves even when individual Ghost Bond withdrawals remain small. Falla si: production data and provider withdrawal guarantees prove aggregate resolution demand cannot exceed available liquid reserves.

[ASSUMPTION] The circuit breaker should be invisible to the Games layer except through status messaging and resolution state. Falla si: product decides that users should directly choose or see DeFi provider behavior.

**Circuit Breaker Logic**

[ENFORCED ON-CHAIN] The DeFi Engine enters stress mode when available liquid reserves are below the required 25% solvency floor or when pending matured resolutions exceed available liquid reserves.

[ENFORCED ON-CHAIN] In stress mode, new yield allocations are paused.

[ENFORCED ON-CHAIN] In stress mode, new Ghost Bond creation may continue only if it does not reduce liquid reserve coverage below the 25% solvency floor.

[ENFORCED ON-CHAIN] Matured resolutions that cannot be paid immediately must move into `PENDING_LIQUIDITY` rather than fail permanently.

[ASSUMPTION] Pending resolutions should be processed FIFO by resolution finalization timestamp unless a future legal, compliance, or safety policy requires another ordering rule. Falla si: product or legal review mandates priority handling for specific event classes.

**Why this and not immediate failure:**
- Alternativa rechazada: Fail settlement transactions when liquidity is temporarily unavailable.
- Razón concreta del rechazo: A failed transaction creates ambiguity for users even though the underlying claim remains valid; `PENDING_LIQUIDITY` preserves deterministic entitlement.
- Revisitar cuando: GHOST can guarantee instant liquidity for 100% of correlated active liabilities without unacceptable idle-capital drag.

**Tradeoffs accepted:**
- Lose: Some users may experience delayed payout during stress events.
- Why acceptable: Delayed deterministic settlement is safer than broken or ambiguous settlement.
- Mitigation: Maintain 25% liquid floor, pause new yield allocation, process pending claims deterministically, and expose clear UX messaging.

**Metadata:**
- timestamp_created: 2026-05-09
- timestamp_validated: 2026-05-09
- source: investigación externa + análisis cruzado SOT
- status: ACTIVE
- supersedes: Section 13 prior DeFi Engine behavior without circuit breaker

Keywords: circuit breaker, pending liquidity, stress mode, correlated resolution, solvency, kamino, defi engine, ghost bond, on-chain enforcement

---

## 14. Open Protocol Vision

GHOST is not only a dating app. The long-term protocol is **CommitBond**: an open Solana commitment bond primitive.

---

## 15. Complete System Flow

1. User opens app; Date Roulette spins a curated pool (every 12 hours).
2. User scrolls the vertical feed, opens profiles, and double-taps to Signal.
3. Risk Ladder activates for stronger pursuit.
4. Top three matches are selected; Blackjack picks the top match.
5. Mutual Signal unlocks chat with a prompt.
6. Either user taps Play to start a mini connection game.
7. Date Planner creates overlap; Bond Proposal appears.
8. Both users confirm and deposit USDC; funds move to native Anchor escrow and eligible idle capital may move to Kamino/kUSDC after the 25% liquid solvency floor is preserved.
9. Date is locked with venue and time.
10. Date day arrives; Proof of Presence verifies attendance.
11. Oracle resolves the outcome.
    - **Both show:** Deposits return, SBT mints, reputation updates.
    - **One ghosts:** Ghoster's deposit transfers, Shield top-up fires (if active), ghost record updates.
12. Optional Story Feed post appears.
13. Reputation tier updates; future match quality adjusts.
14. Treasury captures fees and yield.
15. Social layer feeds more trust, which creates more bonded dates.

---

## 16. Official Product Language

Use these terms consistently:
- **Signal** (not "Like")
- **Ghost Bond** (core commitment product)
- **Shield coverage** or **Commitment protection** (not "insurance")
- **Proof of Presence** (attendance verification)
- **Reputation tier** (public trust identity)
- **Behavioral archetype** (personality from action)
- **Story Feed** (social proof surface)
- **Bonded Date** (date with mutual deposit)
- **CommitBond** (open protocol primitive)

---

## REQUIRES_PRODUCT_REVIEW

- `PENDING_LIQUIDITY` user-facing copy requires product review before launch because it affects how users perceive delayed payout during stress events.
- Any claim that “Ghost Bond resolves in 2.4s” must be reviewed and rewritten if it implies guaranteed on-chain payout finality under all liquidity conditions.
- If the product wants users to see provider names such as Kamino, MarginFi, Save, Jupiter Lend, or Drift, that requires product review because the current architecture keeps DeFi Engine behavior invisible or coherent to Games and Bond layers.
- If Shield reserves become legally segregated from Ghost Bond liquidity, Section 9 must be reviewed because the current update assumes combined liquidity-risk accounting.
- Any change to official product language from Section 16, including Signal, Ghost Bond, Shield coverage, Proof of Presence, Bonded Date, CommitBond, Reputation tier, Behavioral archetype, or Story Feed, is not applied here and requires explicit product approval.
