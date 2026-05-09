# GHOST Protocol — Database Schema (Supabase / Postgres)

## Migration Order

Run migrations in this exact order. Each depends on the previous.

```
001_profiles.sql
002_games.sql
003_matches_and_chat.sql
004_bonds_mirror.sql
005_reputation_mirror.sql
006_shield.sql
007_stories_and_venues.sql
```

---

## 001 — Profiles

```sql
CREATE TABLE profiles (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  wallet_address text UNIQUE NOT NULL,
  display_name text NOT NULL,
  age integer NOT NULL CHECK (age >= 18),
  bio text CHECK (char_length(bio) <= 300),
  photo_urls text[] DEFAULT '{}',        -- array of IPFS URLs or storage URLs
  city text NOT NULL,
  neighborhood text,                     -- neighborhood-level only, no precise coords
  gender text,
  seeking text[],                        -- array of genders
  age_min integer DEFAULT 18,
  age_max integer DEFAULT 99,
  distance_km integer DEFAULT 25,
  archetype text CHECK (archetype IN ('risk_taker','strategist','patient','wildcard','discovering')),
  referral_code text UNIQUE DEFAULT gen_random_uuid()::text,
  referred_by uuid REFERENCES profiles(id),
  referral_reputation_modifier numeric(5,2) DEFAULT 0,
  is_active boolean DEFAULT true,
  last_active_at timestamptz DEFAULT now(),
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE INDEX profiles_city_idx ON profiles(city);
CREATE INDEX profiles_wallet_idx ON profiles(wallet_address);
CREATE INDEX profiles_active_idx ON profiles(is_active, last_active_at);

-- Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can read any active profile"
  ON profiles FOR SELECT
  USING (is_active = true);

CREATE POLICY "Users can only update their own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = user_id);
```

---

## 002 — Games

```sql
-- Stores each Roulette cycle and its generated pool
CREATE TABLE roulette_cycles (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  cycle_start timestamptz NOT NULL,
  cycle_end timestamptz NOT NULL,
  result text CHECK (result IN ('red','black','green')),
  pool_size integer NOT NULL,
  pool_profile_ids uuid[],              -- ordered array of profile IDs in pool
  created_at timestamptz DEFAULT now()
);

CREATE INDEX roulette_cycles_user_idx ON roulette_cycles(user_id, cycle_start DESC);

-- Stores each Risk Ladder play
CREATE TABLE risk_ladder_plays (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  target_profile_id uuid REFERENCES profiles(id),
  cycle_id uuid REFERENCES roulette_cycles(id),
  cashout_multiplier numeric(3,1),      -- null if crashed
  crashed boolean DEFAULT false,
  cooldown_until timestamptz,           -- set on crash
  archetype_signal text,               -- computed at play time
  created_at timestamptz DEFAULT now()
);

CREATE INDEX risk_ladder_user_cycle_idx ON risk_ladder_plays(user_id, cycle_id);
CREATE INDEX risk_ladder_user_target_idx ON risk_ladder_plays(user_id, target_profile_id);

-- Stores Blackjack sessions and results
CREATE TABLE blackjack_sessions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  cycle_id uuid REFERENCES roulette_cycles(id),
  finalist_profile_ids uuid[],          -- exactly 3 profile IDs
  hand_results jsonb NOT NULL,          -- {profile_id: {cards: [], score: int, busted: bool}}
  winner_profile_id uuid REFERENCES profiles(id),
  hit_blackjack boolean DEFAULT false,
  shield_credit_awarded boolean DEFAULT false,
  created_at timestamptz DEFAULT now()
);

-- Stores connection game sessions (This or That, Two Truths, Date Planner)
CREATE TABLE connection_game_sessions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id uuid NOT NULL,               -- references matches table
  initiator_user_id uuid REFERENCES auth.users(id),
  game_type text NOT NULL CHECK (game_type IN ('this_or_that','two_truths','date_planner')),
  state text NOT NULL CHECK (state IN ('pending','party_a_submitted','party_b_submitted','completed','expired')),
  party_a_answers jsonb,
  party_b_answers jsonb,
  result jsonb,                          -- overlap %, matched items, etc.
  bond_proposed boolean DEFAULT false,
  expires_at timestamptz,               -- 1 hour timeout
  created_at timestamptz DEFAULT now(),
  completed_at timestamptz
);

CREATE INDEX connection_games_match_idx ON connection_game_sessions(match_id);
```

---

## 003 — Matches and Chat

```sql
CREATE TABLE signals (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  sender_user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  recipient_user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  ladder_multiplier numeric(3,1),        -- the multiplier at which signal was sent
  created_at timestamptz DEFAULT now(),
  UNIQUE(sender_user_id, recipient_user_id)
);

CREATE INDEX signals_recipient_idx ON signals(recipient_user_id, created_at DESC);

CREATE TABLE matches (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_a_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  user_b_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  status text DEFAULT 'active' CHECK (status IN ('active','bonded','completed','unmatched')),
  created_at timestamptz DEFAULT now(),
  UNIQUE(user_a_id, user_b_id)
);

CREATE INDEX matches_user_a_idx ON matches(user_a_id, status);
CREATE INDEX matches_user_b_idx ON matches(user_b_id, status);

-- RLS: users can only see matches they are part of
ALTER TABLE matches ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Match participants only"
  ON matches FOR SELECT
  USING (auth.uid() = user_a_id OR auth.uid() = user_b_id);

CREATE TABLE messages (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id uuid REFERENCES matches(id) ON DELETE CASCADE,
  sender_user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  content text NOT NULL CHECK (char_length(content) <= 1000),
  -- Note: in production, content would be encrypted. In MVP it is plaintext.
  is_system_message boolean DEFAULT false,   -- for game results, bond proposals
  system_message_type text,                  -- 'bond_proposal' | 'game_result' | 'shield_applied'
  system_message_data jsonb,
  created_at timestamptz DEFAULT now()
);

CREATE INDEX messages_match_idx ON messages(match_id, created_at ASC);

ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Match participants can read messages"
  ON messages FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM matches
      WHERE id = messages.match_id
      AND (user_a_id = auth.uid() OR user_b_id = auth.uid())
    )
  );
```

---

## 004 — Bonds Mirror

```sql
-- Mirror of on-chain bond state for fast UI queries
-- Source of truth is Solana. This is display-only.
CREATE TABLE bonds_mirror (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  on_chain_bond_id text UNIQUE NOT NULL,    -- the PDA address as base58 string
  match_id uuid REFERENCES matches(id),
  party_a_wallet text NOT NULL,
  party_b_wallet text NOT NULL,
  party_a_user_id uuid REFERENCES auth.users(id),
  party_b_user_id uuid REFERENCES auth.users(id),
  bond_amount_usdc numeric(10,2) NOT NULL,
  origination_fee_usdc numeric(10,2) DEFAULT 0.50,
  status text NOT NULL CHECK (status IN (
    'proposed','active','presence_pending',
    'settled_honor','settled_ghost_a','settled_ghost_b','cancelled'
  )),
  event_timestamp timestamptz,              -- the scheduled date/time
  venue_name text,
  venue_lat numeric(9,6),
  venue_lng numeric(9,6),
  party_a_presence_submitted boolean DEFAULT false,
  party_b_presence_submitted boolean DEFAULT false,
  shield_applied_by text,                   -- 'party_a' | 'party_b' | null
  shield_topup_paid_usdc numeric(10,2),
  ghost_party text,                         -- 'party_a' | 'party_b' | null
  settled_at timestamptz,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE INDEX bonds_party_a_idx ON bonds_mirror(party_a_user_id, status);
CREATE INDEX bonds_party_b_idx ON bonds_mirror(party_b_user_id, status);
CREATE INDEX bonds_status_idx ON bonds_mirror(status, event_timestamp);

ALTER TABLE bonds_mirror ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Bond participants can read their bonds"
  ON bonds_mirror FOR SELECT
  USING (auth.uid() = party_a_user_id OR auth.uid() = party_b_user_id);
```

---

## 005 — Reputation Mirror

```sql
-- Mirror of on-chain ReputationSBT for display
CREATE TABLE reputation_mirror (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  wallet_address text UNIQUE NOT NULL,
  user_id uuid REFERENCES auth.users(id),
  sbt_address text,                         -- on-chain SBT PDA address
  honored_dates integer DEFAULT 0,
  ghost_events integer DEFAULT 0,
  reputation_score integer DEFAULT 0,       -- = honored*10 - ghost*15, floor 0
  tier integer DEFAULT 0 CHECK (tier IN (0,1,2,3)),
  last_bond_id text,                        -- last resolved bond on-chain
  mirror_updated_at timestamptz DEFAULT now()
);

CREATE INDEX reputation_wallet_idx ON reputation_mirror(wallet_address);
CREATE INDEX reputation_tier_idx ON reputation_mirror(tier, reputation_score DESC);
```

---

## 006 — Shield

```sql
CREATE TABLE shield_subscriptions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  wallet_address text NOT NULL,
  status text DEFAULT 'active' CHECK (status IN ('active','expired','cancelled')),
  credits_remaining integer DEFAULT 4,
  cycle_start timestamptz DEFAULT now(),
  cycle_end timestamptz DEFAULT (now() + interval '30 days'),
  usdc_deposited numeric(10,2) DEFAULT 12,
  usdc_redeemable numeric(10,2) DEFAULT 12,  -- updated with yield estimate
  created_at timestamptz DEFAULT now()
);

CREATE INDEX shield_user_idx ON shield_subscriptions(user_id, status);

CREATE TABLE shield_applications (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  subscription_id uuid REFERENCES shield_subscriptions(id),
  user_id uuid REFERENCES auth.users(id),
  bond_on_chain_id text NOT NULL,
  applied_at timestamptz DEFAULT now(),
  status text DEFAULT 'pending' CHECK (status IN ('pending','triggered','expired')),
  topup_paid_usdc numeric(10,2),
  triggered_at timestamptz
);

-- The pool reserve (simulated in MVP as a Supabase table)
CREATE TABLE shield_pool_state (
  id integer PRIMARY KEY DEFAULT 1,          -- single row
  total_reserve_usdc numeric(12,2) DEFAULT 0,
  active_shielded_bonds integer DEFAULT 0,
  max_topup_usdc numeric(10,2) DEFAULT 10,
  solvency_ratio numeric(4,2) DEFAULT 1.5,
  updated_at timestamptz DEFAULT now(),
  CONSTRAINT single_row CHECK (id = 1)
);

INSERT INTO shield_pool_state DEFAULT VALUES;
```

---

## 007 — Stories and Venues

```sql
CREATE TABLE venues (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  city text NOT NULL,
  neighborhood text,
  lat numeric(9,6) NOT NULL,
  lng numeric(9,6) NOT NULL,
  wifi_bssid text,                          -- optional fallback for indoor GPS
  vibe text[] DEFAULT '{}',                 -- ['casual','outdoor','fancy']
  time_of_day text[] DEFAULT '{}',          -- ['daytime','evening','late_night']
  is_active boolean DEFAULT true,
  created_at timestamptz DEFAULT now()
);

CREATE INDEX venues_city_idx ON venues(city, is_active);
-- PostGIS extension for proximity queries (if available):
-- CREATE INDEX venues_geo_idx ON venues USING gist(ST_MakePoint(lng, lat));

CREATE TABLE stories (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  bond_id text NOT NULL,                    -- references on_chain_bond_id
  author_user_id uuid REFERENCES auth.users(id),
  content text NOT NULL CHECK (char_length(content) <= 120),
  city text NOT NULL,
  outcome text NOT NULL CHECK (outcome IN ('honored','ghosted')),
  date_number integer DEFAULT 1,            -- first date, second date, etc.
  report_count integer DEFAULT 0,
  is_visible boolean DEFAULT true,
  created_at timestamptz DEFAULT now()
);

CREATE INDEX stories_city_idx ON stories(city, is_visible, created_at DESC);

-- Anonymous read — anyone can read visible stories
ALTER TABLE stories ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Anyone can read visible stories"
  ON stories FOR SELECT
  USING (is_visible = true);
CREATE POLICY "Authors can create stories"
  ON stories FOR INSERT
  WITH CHECK (auth.uid() = author_user_id);
```

---

## Supabase Realtime Channels

Enable Realtime on these tables in Supabase dashboard:

| Table | Events | Used For |
|-------|--------|----------|
| `signals` | INSERT | Notify recipient of new signal in real time |
| `matches` | INSERT | Notify both users when match is created |
| `messages` | INSERT | Live chat updates |
| `connection_game_sessions` | UPDATE | Sync game state between both players |
| `bonds_mirror` | UPDATE | Live bond status updates (presence, settlement) |
| `stories` | INSERT | Live story feed updates |

Filter all Realtime subscriptions by `user_id` or `match_id` — never broadcast the full table to all clients.
