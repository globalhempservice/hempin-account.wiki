# 🌌 Hempin Account Nebula — Universe Unlock Flow

This document explains the logic, flow, and implementation of **Universe unlocks** inside the **Account Nebula**.  
It describes what has been done for **Fund + Market**, and serves as the template for unlocking all other Universes.

---

## 1. Concept

- The **Nebula** is the user’s personal dashboard (`/nebula`).
- Universes are cards (Fund, Market, Farm, Brand, Factory, Knowledge, Shop).
- Each Universe is **locked by default**.
- Unlocks happen via **events** (tracked in Supabase) or **handoff tokens** (temporary tokens with metadata).
- Each unlock updates:
  1. **Profile Snapshot** in `sessionStorage` → used immediately by Nebula UI.
  2. **Profiles table** (`leaf_total`, perks, unlock flags).
  3. **Ledger/Events table** → durable record of what unlocked and why.
- User sees feedback:
  - **Unlocked state** (card glow, “Unlocked” label).
  - **“New” pill** on first unlock.
  - **Celebration effect** (sparkles, glow).
  - **Leaf XP pill** increments accordingly.

---

## 2. Current Implementation

### 2.1. Handoff → Nebula
- Route: `src/app/api/handoff/redeem/route.ts`
- Input: `GET /api/handoff/redeem?token=xxx&src=market`
- Flow:
  1. Look up handoff token in `handoff_tokens` (validate, consume).
  2. Snapshot profile + leaf_total.
  3. Compute unlocks:
     - `fundUnlocked = true` (always on first handoff).
     - `marketUnlocked = (src === "market")`.
  4. Return JSON → client stores snapshot in `sessionStorage`.
  5. Redirect → `/nebula?welcome=1`.

### 2.2. Nebula Page
- Route: `src/app/nebula/page.tsx`
- Loads snapshot from `sessionStorage`:
  ```ts
  type Snapshot = {
    profileId: string | null;
    email: string | null;
    leafTotal: number;
    perks: any[];
    unlocked: {
      fund?: boolean;
      market?: boolean;
      // others soon
    };
  }