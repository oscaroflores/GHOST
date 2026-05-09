# GHOST Protocol — Project Folder Structure

## Root Directory

```
ghost-protocol/
├── README.md                    # Project overview, setup instructions
├── .env.local                   # Local environment variables (never commit)
├── .env.example                 # Template for required env vars
├── .gitignore
├── package.json
├── next.config.js               # Next.js configuration
├── tailwind.config.js           # Tailwind + custom GHOST color palette
├── tsconfig.json
│
├── docs/                        # All .md files from this spec folder
│   ├── README.md
│   ├── GAMES.md
│   ├── ARCHITECTURE.md
│   ├── BOND_SYSTEM.md
│   ├── REPUTATION.md
│   ├── SCOPE.md
│   ├── FOLDER_STRUCTURE.md      # This file
│   ├── DATABASE_SCHEMA.md
│   └── SOLANA_PROGRAMS.md
│
├── anchor/                      # All Solana / Rust code
│   ├── Anchor.toml              # Anchor workspace config
│   ├── Cargo.toml               # Rust workspace
│   ├── programs/
│   │   ├── commit-bond/         # CommitBond program
│   │   │   ├── Cargo.toml
│   │   │   └── src/
│   │   │       ├── lib.rs       # Program entry point
│   │   │       ├── state.rs     # Account structs (BondEscrow)
│   │   │       ├── instructions/
│   │   │       │   ├── mod.rs
│   │   │       │   ├── initialize_bond.rs
│   │   │       │   ├── accept_bond.rs
│   │   │       │   ├── submit_presence.rs
│   │   │       │   ├── settle_honor.rs
│   │   │       │   ├── settle_ghost.rs
│   │   │       │   └── cancel_mutual.rs
│   │   │       └── errors.rs    # Custom error types
│   │   │
│   │   └── reputation-graph/    # ReputationSBT program
│   │       ├── Cargo.toml
│   │       └── src/
│   │           ├── lib.rs
│   │           ├── state.rs     # ReputationSBT account struct
│   │           ├── instructions/
│   │           │   ├── mod.rs
│   │           │   ├── mint_sbt.rs
│   │           │   ├── record_honor.rs
│   │           │   ├── record_ghost.rs
│   │           │   └── update_tier.rs
│   │           └── errors.rs
│   │
│   ├── tests/                   # Anchor integration tests
│   │   ├── commit-bond.ts
│   │   └── reputation-graph.ts
│   │
│   └── target/                  # Build output (gitignored)
│       └── idl/
│           ├── commit_bond.json  # Generated IDL — copy to src/lib/solana/idl/
│           └── reputation_graph.json
│
├── supabase/                    # Supabase config and migrations
│   ├── config.toml
│   └── migrations/
│       ├── 001_profiles.sql
│       ├── 002_games.sql
│       ├── 003_matches_and_chat.sql
│       ├── 004_bonds_mirror.sql
│       ├── 005_reputation_mirror.sql
│       ├── 006_shield.sql
│       └── 007_stories_and_venues.sql
│
└── src/                         # All Next.js application code
    ├── app/                     # Next.js App Router
    │   ├── layout.tsx           # Root layout — providers, fonts
    │   ├── page.tsx             # Landing page (not the app)
    │   ├── globals.css          # Global styles + GHOST CSS vars
    │   │
    │   ├── (auth)/              # Route group — no header
    │   │   ├── login/
    │   │   │   └── page.tsx     # Login with email or wallet
    │   │   ├── signup/
    │   │   │   └── page.tsx     # New account creation
    │   │   └── onboarding/
    │   │       ├── page.tsx     # Profile setup wizard
    │   │       └── wallet/
    │   │           └── page.tsx # Privy wallet creation step
    │   │
    │   ├── (app)/               # Route group — main app (auth required)
    │   │   ├── layout.tsx       # App shell: bottom nav, wallet status bar
    │   │   │
    │   │   ├── discover/        # The home tab — Roulette + feed
    │   │   │   ├── page.tsx     # Roulette animation + today's pool
    │   │   │   └── feed/
    │   │   │       └── page.tsx # Vertical scroll feed after roulette
    │   │   │
    │   │   ├── games/           # Discovery games
    │   │   │   ├── risk-ladder/
    │   │   │   │   ├── page.tsx            # Risk Ladder game UI
    │   │   │   │   └── [profileId]/
    │   │   │   │       └── page.tsx        # Ladder for specific profile
    │   │   │   └── blackjack/
    │   │   │       └── page.tsx            # Blackjack finalists screen
    │   │   │
    │   │   ├── matches/         # Match list tab
    │   │   │   ├── page.tsx     # All current matches
    │   │   │   └── [matchId]/
    │   │   │       ├── page.tsx # Chat + connection games
    │   │   │       └── games/
    │   │   │           ├── this-or-that/
    │   │   │           │   └── page.tsx
    │   │   │           ├── two-truths/
    │   │   │           │   └── page.tsx
    │   │   │           └── date-planner/
    │   │   │               └── page.tsx
    │   │   │
    │   │   ├── bonds/           # Active bonds tab
    │   │   │   ├── page.tsx     # List of all bonds (proposed, active, resolved)
    │   │   │   └── [bondId]/
    │   │   │       ├── page.tsx # Bond detail — status, countdown, check-in
    │   │   │       └── checkin/
    │   │   │           └── page.tsx # GPS check-in flow
    │   │   │
    │   │   ├── profile/         # Profile + reputation tab
    │   │   │   ├── page.tsx     # Own profile — tier, archetype, history
    │   │   │   └── [userId]/
    │   │   │       └── page.tsx # Another user's public profile
    │   │   │
    │   │   └── stories/         # Public story feed
    │   │       └── page.tsx     # Anonymous date outcome stories
    │   │
    │   ├── api/                 # API Routes
    │   │   ├── auth/
    │   │   │   └── route.ts     # Supabase auth helpers
    │   │   │
    │   │   ├── bonds/
    │   │   │   ├── propose/
    │   │   │   │   └── route.ts # POST — build initialize_bond tx
    │   │   │   ├── accept/
    │   │   │   │   └── route.ts # POST — build accept_bond tx
    │   │   │   ├── presence/
    │   │   │   │   └── route.ts # POST — build submit_presence tx
    │   │   │   ├── cancel/
    │   │   │   │   └── route.ts # POST — build cancel_mutual tx
    │   │   │   └── [bondId]/
    │   │   │       └── route.ts # GET — fetch bond state from mirror + RPC
    │   │   │
    │   │   ├── games/
    │   │   │   ├── roulette/
    │   │   │   │   └── route.ts # GET — generate today's pool
    │   │   │   ├── risk-ladder/
    │   │   │   │   └── route.ts # POST — check crash probability server-side
    │   │   │   ├── blackjack/
    │   │   │   │   ├── deal/
    │   │   │   │   │   └── route.ts # POST — deal cards server-side
    │   │   │   │   └── finalists/
    │   │   │   │       └── route.ts # GET — compute today's top 3 finalists
    │   │   │   └── connection/
    │   │   │       └── route.ts # POST — create connection game session
    │   │   │
    │   │   ├── matches/
    │   │   │   ├── signal/
    │   │   │   │   └── route.ts # POST — send a signal to a profile
    │   │   │   └── route.ts     # GET — fetch all matches for current user
    │   │   │
    │   │   ├── reputation/
    │   │   │   ├── score/
    │   │   │   │   └── route.ts # GET — fetch SBT data (mirror + RPC fallback)
    │   │   │   └── archetype/
    │   │   │       └── route.ts # GET — compute archetype from game history
    │   │   │
    │   │   ├── shield/
    │   │   │   ├── subscribe/
    │   │   │   │   └── route.ts # POST — create shield subscription
    │   │   │   ├── apply/
    │   │   │   │   └── route.ts # POST — apply credit to bond
    │   │   │   └── redeem/
    │   │   │       └── route.ts # POST — redeem unused credits
    │   │   │
    │   │   ├── oracle/
    │   │   │   └── cron/
    │   │   │       └── route.ts # POST — internal cron, checks presence, settles bonds
    │   │   │
    │   │   ├── stories/
    │   │   │   └── route.ts     # GET (list) + POST (create story)
    │   │   │
    │   │   └── webhooks/
    │   │       └── solana/
    │   │           └── route.ts # POST — receives on-chain events, updates mirrors
    │   │
    │   └── admin/               # Hidden admin routes for demo
    │       ├── reset-cycle/
    │       │   └── route.ts     # POST — manually reset 12-hour cycle
    │       └── demo-mode/
    │           └── route.ts     # POST — toggle demo mode (auto-passes GPS check)
    │
    ├── components/              # Reusable UI components
    │   ├── ui/                  # Base components (no GHOST-specific logic)
    │   │   ├── Button.tsx
    │   │   ├── Card.tsx
    │   │   ├── Badge.tsx
    │   │   ├── Modal.tsx
    │   │   ├── Avatar.tsx
    │   │   ├── Spinner.tsx
    │   │   └── BottomNav.tsx
    │   │
    │   ├── ghost/               # GHOST-specific components
    │   │   ├── BooMascot.tsx    # SVG ghost mascot, accepts emotion prop
    │   │   ├── TierBadge.tsx    # Displays reputation tier with correct icon
    │   │   ├── ArchetypeBadge.tsx
    │   │   ├── ProfileCard.tsx  # Profile card in feed
    │   │   ├── BondStatusCard.tsx
    │   │   └── StoryPost.tsx    # Single story in the feed
    │   │
    │   ├── games/               # Game-specific components
    │   │   ├── RouletteWheel.tsx
    │   │   ├── RiskLadder.tsx
    │   │   ├── BlackjackHand.tsx
    │   │   ├── PlayingCard.tsx
    │   │   ├── ThisOrThat.tsx
    │   │   ├── TwoTruths.tsx
    │   │   └── DatePlanner.tsx
    │   │
    │   └── bond/                # Bond-specific components
    │       ├── BondProposal.tsx # The four-number disclosure + confirm
    │       ├── BondTimer.tsx    # Countdown to date window
    │       ├── CheckInButton.tsx
    │       └── PayoutDisplay.tsx
    │
    ├── lib/                     # Shared utilities and services
    │   ├── supabase/
    │   │   ├── client.ts        # Supabase browser client
    │   │   ├── server.ts        # Supabase server client (for API routes)
    │   │   └── types.ts         # Generated types from Supabase schema
    │   │
    │   ├── solana/
    │   │   ├── connection.ts    # Solana connection (devnet RPC)
    │   │   ├── programs.ts      # Program IDs and IDL imports
    │   │   ├── idl/
    │   │   │   ├── commit_bond.json   # Copied from anchor/target/idl/
    │   │   │   └── reputation_graph.json
    │   │   └── utils.ts         # Transaction building helpers
    │   │
    │   ├── privy/
    │   │   └── provider.tsx     # Privy PrivyProvider wrapper
    │   │
    │   ├── games/
    │   │   ├── roulette.ts      # Pool generation logic
    │   │   ├── risk-ladder.ts   # Crash probability, archetype signal computation
    │   │   ├── blackjack.ts     # Deck, deal, hand evaluation
    │   │   └── matching.ts      # match_score formula, archetype compatibility matrix
    │   │
    │   ├── reputation/
    │   │   ├── tiers.ts         # Tier thresholds, tier → badge mapping
    │   │   ├── archetypes.ts    # Archetype computation from play history
    │   │   └── bond-amounts.ts  # Dynamic bond amount by tier
    │   │
    │   ├── bond/
    │   │   ├── build-transactions.ts  # All Anchor transaction builders
    │   │   ├── presence.ts            # GPS hash, haversine formula
    │   │   └── solvency.ts            # Shield pool solvency check
    │   │
    │   └── constants.ts         # All hardcoded values in one place
    │                            # (pool sizes, crash probabilities, bond amounts,
    │                            #  Shield costs, APY estimates, etc.)
    │
    └── types/                   # TypeScript type definitions
        ├── database.ts          # Supabase table types (auto-generated)
        ├── bond.ts              # Bond state machine types
        ├── game.ts              # Game session types
        ├── reputation.ts        # Tier, archetype types
        └── user.ts              # Profile, match types
```

---

## Environment Variables

```bash
# .env.example

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=      # server-only, never NEXT_PUBLIC_

# Solana
NEXT_PUBLIC_SOLANA_RPC_URL=     # Alchemy or Helius devnet endpoint
NEXT_PUBLIC_SOLANA_NETWORK=devnet
NEXT_PUBLIC_COMMIT_BOND_PROGRAM_ID=
NEXT_PUBLIC_REPUTATION_GRAPH_PROGRAM_ID=

# Privy
NEXT_PUBLIC_PRIVY_APP_ID=

# Internal
ORACLE_CRON_SECRET=             # Authorization header for /api/oracle/cron
WEBHOOK_SECRET=                 # Authorization for /api/webhooks/solana
NEXT_PUBLIC_DEMO_MODE=false     # Set to true during live demo
```

---

## The `constants.ts` File — All Hardcoded Values

This is the single source of truth for every hardcoded value. Any time a developer needs to adjust game tuning, bond amounts, or solvency parameters, they change it here — nowhere else.

```typescript
// src/lib/constants.ts

export const GAME = {
  ROULETTE_POOL_SIZE_RED: 12,
  ROULETTE_POOL_SIZE_BLACK: 18,
  ROULETTE_POOL_SIZE_GREEN: 24,
  ROULETTE_GREEN_PROBABILITY: 0.05,
  ROULETTE_CYCLE_HOURS: 12,

  // Risk Ladder rungs are 1.5x / 3.0x / 5.0x (see SOURCE_OF_TRUTH.md)
  LADDER_CRASH_PROBABILITIES: {
    1.5: 0,
    3.0: 0.15,
    5.0: 0.50,
  },
  LADDER_COOLDOWN_HOURS: 6,
  LADDER_ARCHETYPE_WINDOW: 20, // last N plays used for archetype computation

  BLACKJACK_MIN_FINALISTS: 3,
  BLACKJACK_SHIELD_CREDIT_ON_21: true,
  BLACKJACK_SHIELD_CREDIT_MONTHLY_CAP: 1,

  CONNECTION_GAME_QUESTION_COUNT: 10,
  CONNECTION_GAME_STATEMENT_CHAR_LIMIT: 60,
  CONNECTION_GAME_STORY_CHAR_LIMIT: 120,
} as const;

export const BOND = {
  ORIGINATION_FEE_USDC: 0.5,
  MUTUAL_CANCEL_WINDOW_HOURS: 2,
  PRESENCE_WINDOW_MINUTES: 30,
  PRESENCE_GRACE_MINUTES: 15,
  PROXIMITY_RADIUS_METERS: 100,
  MIN_BOND_USDC: 3,

  AMOUNTS_BY_TIER: {
    0: 10, // Apprentice
    1: 7,  // Trusted
    2: 5,  // Verified
    3: 3,  // Phantom Elite
  },
  GHOST_PENALTY_1: 5,  // added USDC for 1 ghost event
  GHOST_PENALTY_2: 10, // added USDC for 2 ghost events
  GHOST_PENALTY_3_PLUS: 25, // flat amount for 3+ ghost events

  ESTIMATED_YIELD_APY: 0.08, // for display purposes only in MVP
} as const;

export const SHIELD = {
  SUBSCRIPTION_USDC: 12,
  CREDITS_PER_CYCLE: 4,
  TOPUP_MAX_USDC_MVP: 10,
  TOPUP_MAX_USDC_MAINNET: 15,
  SOLVENCY_RATIO: 1.5,
  SUBSCRIPTION_CYCLE_DAYS: 30,
} as const;

export const REPUTATION = {
  SCORE_PER_HONOR: 10,
  SCORE_PER_GHOST: 15, // deducted
  TIER_THRESHOLDS: {
    APPRENTICE: 0,
    TRUSTED: 50,
    VERIFIED: 150,
    PHANTOM: 300,
  },
  REFERRAL_HONOR_BOOST: 0.5,
  REFERRAL_GHOST_PENALTY: 1.0,
  REFERRAL_MAX_POSITIVE: 15,
  REFERRAL_MAX_NEGATIVE: 30,
} as const;

export const ARCHETYPE = {
  // Risk Ladder cash-outs are discrete (1.5x / 3.0x / 5.0x) plus crashes (0)
  RISK_TAKER_CRASH_THRESHOLD: 0.40,
  RISK_TAKER_FIVE_X_SHARE_THRESHOLD: 0.30,
  STRATEGIST_THREE_X_SHARE_THRESHOLD: 0.50,
  PATIENT_ONE_FIVE_X_SHARE_THRESHOLD: 0.60,
  MIN_PLAYS_FOR_ARCHETYPE: 5,
} as const;
```

---

## Agile Board Structure (4 sprints = 4 days)

Each day maps to one sprint. Issues live in GitHub Projects or Linear.

**Labels:**
- `on-chain` — requires Anchor/Rust work
- `api` — Next.js API route
- `ui` — frontend component
- `supabase` — database or auth
- `hardcoded` — known shortcut, flagged for mainnet upgrade
- `demo-critical` — blocking the demo if unfinished

**Sprint rule:** At 5pm each day, move all unfinished non-demo-critical items to roadmap. Do not carry debt into the next sprint. Scope down, never carry over.
