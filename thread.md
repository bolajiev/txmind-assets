# TxMind — X Thread

## Tweet 1
![Tweet 1](tweet1-hero.svg)

Built a full Solana smart transaction stack for the @jito_sol bounty.

Jito bundles + Yellowstone gRPC streaming + AI-driven tip decisions + full lifecycle tracking (submitted → processed → confirmed → finalized)

Here's what's under the hood 🧵

---

## Tweet 2
![Tweet 2](tweet2-agent.svg)

A Qwen AI agent owns every tip decision and retry strategy.

It sees live p25/p50/p75/p95 tip percentiles, recent failure history, and current slot — then reasons out loud before deciding.

No hardcoded logic. Full chain-of-thought logged on every bundle.

---

## Tweet 3
![Tweet 3](tweet3-results.svg)

10 real devnet bundles submitted. All on-chain verifiable.

• 8 finalized — avg 2s to processed, 11.5s confirmed → finalized
• 2 deliberate blockhash expiry failures injected
• Agent diagnosed both, issued refresh_blockhash, resubmitted autonomously

---

## Tweet 4
![Tweet 4](tweet4-stack.svg)

Stack: @heliuslabs LaserStream for slot tracking, Jito HTTP block engine for bundles, hybrid RPC + stream lifecycle tracker, exponential backoff reconnection.

Zero `confirmTransaction` calls. Zero hardcoded tips.

Code → github.com/bolajiev/txmind  
Architecture → habitual-tortoise-0d0.notion.site/Architecture-Document-38a878969a3c8041a133c216c5b79531
