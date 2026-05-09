# GHOST Protocol — 4-Day Sprint Scope

## Agile Structure

4 days. 4 sprints. One working demo at the end of Day 4.

The rule: **working beats complete.** A flowing demo of 60% of features beats a broken demo of 100% of features. Cut scope aggressively. Never cut quality on what is in scope.

---

## What "Done" Means for the Hackathon

A judge sits down and can:
1. Create a profile with a connected wallet (Privy embedded)
2. See today's Roulette pool
3. Play Risk Ladder on a profile
4. Play Blackjack on their top finalist
5. Send a signal and receive a match
6. Play one Connection Game (This or That)
7. Post a Bond (simulated USDC on devnet)
8. See the bond on Solana Explorer
9. Simulate a date resolution (both honor)
10. See their reputation SBT update
11. See a ghost resolution (one party misses)
12. See a Shield top-up payout (simulated)

That is the demo. Everything else is roadmap.

---

## Day 1 — Foundation Sprint

**Goal: everything runs, nothing looks good yet**

### Morning (3 hours)
- [ ] Initialize Next.js 14 project with App Router
- [ ] Configure Tailwind CSS
- [ ] Initialize Supabase project, run schema migrations (see DATABASE_SCHEMA.md)
- [ ] Set up Privy provider for wallet connection
- [ ] Configure Solana devnet RPC (use Alchemy or Helius free tier)
- [ ] Set up environment variables

### Afternoon (4 hours)
- [ ] Anchor program: CommitBond skeleton
  - Account structs defined
  - initialize_bond instruction (no Kamino, raw USDC)
  - accept_bond instruction
  - settle_honor instruction (manual trigger for MVP)
  - settle_ghost instruction (manual trigger for MVP)
- [ ] Deploy CommitBond program to devnet
- [ ] Copy IDL to frontend
- [ ] Basic API route: POST /api/bonds/propose (builds unsigned tx)

### Evening (3 hours)
- [ ] Anchor program: ReputationSBT skeleton
  - Account struct defined
  - mint_sbt instruction
  - record_honor instruction
  - record_ghost instruction
- [ ] Deploy ReputationSBT program to devnet
- [ ] Supabase webhook listener: on bond resolve → update mirrors
- [ ] Verify: can create a bond from Postman, see it on Explorer

**Hardcoded for Day 1:**
- Bond amount: hardcoded 10 USDC (no tier logic yet)
- No Kamino: USDC sits raw in PDA
- Settlement: manual API call (no oracle, no GPS)

---

## Day 2 — Core Flow Sprint

**Goal: profile → match → bond flows end-to-end in the browser**

### Morning (3 hours)
- [ ] Supabase: seed 20 fake profiles for testing (photos from Lorem Picsum, fake names)
- [ ] Supabase: seed venue table (10 venues in your city)
- [ ] Auth flow: email signup → Privy wallet created → profile creation form
- [ ] Profile schema: save to Supabase profiles table
- [ ] Home screen: fetch today's Roulette pool from API

### Afternoon (4 hours)
- [ ] Roulette animation: CSS spin animation → pool reveals (no real randomness logic yet, pool is pre-seeded)
- [ ] Discovery Feed: vertical scroll, profile cards
- [ ] Risk Ladder: full UI + game logic (crash probability hardcoded, server-side check)
- [ ] Blackjack: 3-hand UI, card dealing from API route, finalist selection logic
- [ ] Signal mechanic: double tap → signal stored in Supabase → Realtime push to recipient

### Evening (3 hours)
- [ ] Match screen: when mutual signal → match created → chat opens
- [ ] Chat UI: basic message input and display
- [ ] Date Planner game: simultaneous choice UI, overlap reveal, Bond Proposal button
- [ ] Bond proposal flow: Date Planner result → pre-fill bond params → show four-number disclosure
- [ ] API route: POST /api/bonds/propose → returns base64 tx
- [ ] Privy: sign and submit transaction to devnet

**Hardcoded for Day 2:**
- Roulette pool: same 20 profiles for every user (no real pool generation algorithm)
- 12-hour cycle: simulated with a manual "reset" button in a hidden admin route
- Archetype: hardcoded to "Risk Taker" for all test profiles

---

## Day 3 — Bond + Reputation Sprint

**Goal: the on-chain loop closes. Bond resolves. SBT updates. Demo-able.**

### Morning (3 hours)
- [ ] Presence simulation: API route POST /api/oracle/cron
  - Takes a bond_id and party (A or B)
  - Simulates GPS check (always passes in devnet demo mode)
  - Calls submit_presence instruction
  - If both submitted: calls settle_honor or settle_ghost
- [ ] Bond status screen: shows current state, both presence proof status
- [ ] "Check In" button: triggers presence simulation for current user
- [ ] Timer: countdown to date start, then countdown in date window

### Afternoon (4 hours)
- [ ] settle_honor: both wallets receive funds back, record_honor called on both SBTs
- [ ] settle_ghost: ghost wallet loses funds, present party receives, record_ghost + record_honor
- [ ] Reputation display: fetch SBT data via RPC → show tier badge on profile
- [ ] Supabase mirror update: webhook receives settle event → updates bond_mirror + reputation_mirror
- [ ] Home screen: show current reputation tier badge
- [ ] Shield simulation: POST /api/shield/subscribe → creates subscription in Supabase (no on-chain in MVP)
- [ ] Shield payout: when settle_ghost triggered, check Supabase for active shield → add simulated top-up to payout display

### Evening (3 hours)
- [ ] Profile page: show full reputation history (count of honors, count of ghosts, tier, archetype)
- [ ] Bond amount dynamic calculation: server-side tier lookup → different amounts shown per user
- [ ] Story post: after resolution, prompt for 120-char story → save to Supabase → appear in story feed
- [ ] Story feed: public page showing recent stories by city

**Hardcoded for Day 3:**
- GPS check: always passes (no real GPS in devnet demo)
- Shield top-up: simplified on-chain ShieldPool logic (no advanced integrations)
- Yield display: hardcoded estimate string ("~$0.004 on mainnet at 8% APY")
- Venue proximity: hardcoded to pass for any venue selected in Date Planner

---

## Day 4 — Polish + Demo Sprint

**Goal: judges can run through the demo without hitting a broken state**

### Morning (3 hours)
- [ ] UI polish: consistent color system (GHOST palette from brand doc)
- [ ] Boo mascot: static ghost illustrations on key screens
- [ ] Error states: what happens when wallet not connected, when bond fails, when network error
- [ ] Loading states: skeleton screens for feed, spinner for Solana transactions
- [ ] Mobile responsive: the demo might be shown on a phone

### Afternoon (3 hours)
- [ ] Seed two complete demo accounts (Alice and Bob) with pre-built history
  - Alice: Trusted Dater tier, 8 honored dates, Strategist archetype
  - Bob: Ghost Apprentice, 2 honored dates, Risk Taker archetype
  - One pre-existing bond between them showing in active state
- [ ] Demo mode toggle: hidden admin button that skips GPS check and auto-advances bond states (for live demo speed)
- [ ] Solana Explorer links: every bond transaction links to explorer.solana.com
- [ ] Bond transaction visible on-chain: verify with judge directly during demo

### Evening (2 hours)
- [ ] End-to-end demo run: one person plays through the entire flow from Roulette to SBT mint
- [ ] Fix any blocking bugs found in demo run
- [ ] Write demo script (see below)
- [ ] Deploy: Vercel push, Supabase production-equivalent

---

## What Is Hardcoded vs Real

| Feature | MVP Implementation | Real Implementation |
|---------|-------------------|-------------------|
| Roulette pool | Same 20 pre-seeded profiles | Algorithm using match_score formula |
| 12-hour cycle | Manual reset button | Server cron job |
| GPS presence check | Always passes | Real GPS hash validation |
| Kamino yield | Display estimate only | Real kUSDC receipts |
| Shield top-up | On-chain ShieldPool program (simplified) | On-chain ShieldPool program |
| Venue proximity | Always passes | Haversine formula check |
| Archetype | Hardcoded for test profiles | Rolling 20-play computation |
| Dynamic bond amount | Server-side lookup using Supabase mirror | On-chain reputation check in program |
| Blackjack randomness | Math.random() server-side | Verifiable randomness (VRF) |
| Story moderation | Community report only | AI content check |

---

## The Demo Script (60 seconds)

**Line 1 (problem):** "Dating apps help people match. Nobody solved commitment. People ghost because there is no cost to flaking."

**Line 2 (discovery):** "GHOST starts with a ritual — every 12 hours the wheel spins and today's potential matches appear. You play Risk Ladder to decide how much you want to pursue someone. Your top three go to Blackjack."

**Show:** Roulette animation → feed → Risk Ladder play → Blackjack hand

**Line 3 (connection):** "Once you match, instead of awkward opening messages, you play This or That — ten quick choices based on each other's interests. When you're ready to meet, Date Planner handles it. Pick a time, a vibe, a neighborhood. Overlap appears. One tap each and the Bond is live."

**Show:** This or That result → Date Planner overlap → Bond Proposal button → wallet confirmation → Solana Explorer link

**Line 4 (commitment):** "Both people have posted 10 USDC. On date day, both check in. The oracle verifies presence. Funds return. A Soulbound Token mints to both wallets — proof that they honored their commitment."

**Show:** Check in flow → settle_honor → SBT on Explorer → reputation tier update

**Line 5 (ghost):** "If one person doesn't show up — their deposit transfers instantly. No forms. No appeals. If they had Shield coverage, the pool adds a top-up. 2.4 seconds."

**Show:** settle_ghost → wallet receives funds → ghost SBT mints

**Line 6 (close):** "Every DeFi protocol prices financial risk. GHOST prices behavioral risk. This is the FICO score for showing up."

---

## Folder and File Structure

See FOLDER_STRUCTURE.md for the complete directory layout.

---

## Team Division (4 days, assumes 2-3 developers)

**Developer A — Solana / Rust:**
- All Anchor programs (CommitBond, ReputationSBT)
- API routes that build Solana transactions
- Webhook listener for on-chain events
- Day 1 + Day 3 Solana work

**Developer B — Next.js / Supabase:**
- Database schema and migrations
- Authentication (Supabase Auth + Privy)
- All game logic (Risk Ladder, Blackjack, connection games)
- Chat and matching system
- Day 2 primary, Day 3 bond status UI

**Developer C — Frontend / Polish (or shared with B):**
- All UI components
- Animations (Roulette, Risk Ladder, game transitions)
- Mobile responsive layout
- Day 4 polish sprint
- Demo accounts and demo mode
