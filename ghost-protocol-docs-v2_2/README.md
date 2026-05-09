# GHOST Protocol — Master Document

> "Dating apps solved matching. GHOST solves commitment."

## What This Is

GHOST is a dating commitment protocol built on Solana. It combines gamified discovery, mutual bond escrow, parametric protection pools, and on-chain reputation into one system. The dating app is the first consumer product built on the protocol — the underlying primitives (CommitBond, PresenceOracle, ReputationGraph) are open infrastructure any Solana dApp can use.

## The One-Paragraph Pitch

People ghost because there is no cost to flaking. GHOST fixes that by turning a date confirmation into a mutual performance deposit. Both parties lock USDC before the date. If both show up, they get it back and earn reputation. If one ghosts, their deposit transfers instantly to the person who showed up. The discovery layer uses three sequential gambling-style games to make matching feel earned. The connection layer uses lightweight social games to replace awkward opening messages. The DeFi layer earns yield on all deposited capital while it waits and pays Shield protection from a subscription pool — not from protocol reserves.

## Stack at a Glance

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router) + TailwindCSS |
| Backend / API | Next.js API routes + Supabase |
| Database | Supabase (Postgres) |
| Auth | Supabase Auth + Privy (embedded wallet) |
| Blockchain | Solana devnet → mainnet |
| Smart contracts | Rust + Anchor framework |
| Oracle | Pyth Push (simulated in MVP) |
| Yield | Kamino SDK (simulated in MVP) |
| Deployment | Vercel (frontend) + Supabase (backend) |

## Documents in This Folder

| File | Contents |
|------|----------|
| `README.md` | This file — project overview |
| `GAMES.md` | All three discovery games + connection games — full rules, logic, hardcoding notes |
| `ARCHITECTURE.md` | System architecture — what lives on Solana, what lives off-chain, data flow |
| `SCOPE.md` | 4-day sprint plan — what gets built, what gets hardcoded, what is roadmap |
| `FOLDER_STRUCTURE.md` | Full project directory with every file and its purpose |
| `BOND_SYSTEM.md` | Bond mechanics, payout logic, solvency model, Shield pool math |
| `REPUTATION.md` | SBT design, tier system, archetype system, social dynamics |
| `DATABASE_SCHEMA.md` | All Supabase tables, columns, relationships |
| `SOLANA_PROGRAMS.md` | Anchor program accounts, instructions, PDAs — what gets deployed on-chain |

## Core Principle for Developers

Read each document before touching its domain. The line between on-chain and off-chain is deliberate and must not shift without updating `ARCHITECTURE.md`. What is on Solana is the source of truth. What is in Supabase is the display layer. When they conflict, Solana wins.
