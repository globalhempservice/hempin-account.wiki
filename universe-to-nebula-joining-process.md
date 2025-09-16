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

Renders:
	•	Profile orb + Leaf XP pill.
	•	Grid of Universe cards.
	•	Fund card (with unlock celebration + “New” pill).
	•	Market card (green accent, unlocked if marketUnlocked).
	•	Mobile/desktop responsive grid.

2.3. Supabase Ledger
	•	Table: events (or ledger).
	•	Example row:

event_type: "email_capture"
source_app: "market"
leaf_delta: 1
created_at: 2025-09-16T19:01:07Z

	•	Ledger increments Leaf XP based on event type.
	•	Nebula pulls leafTotal (from profile) and displays it.

⸻

3. Flow Summary
	1.	User triggers event (e.g. email capture in Market).
	2.	Event → Supabase ledger (leaf_delta +1).
	3.	If event is tied to a handoff token:
	•	Token is redeemed at /api/handoff/redeem.
	•	Profile snapshot + unlock flags saved.
	•	Redirect → /nebula?welcome=1.
	4.	Nebula:
	•	Loads snapshot from sessionStorage.
	•	Shows new unlocks and increments Leaf XP.

⸻

4. To-Do (Next Universes)

We will reuse the Fund + Market pattern for all Universes:
	•	Farm: unlock on first farmer registration / verified farm badge.
	•	Brand: unlock on first brand page creation.
	•	Factory: unlock on factory partner approval.
	•	Knowledge: unlock on first research publication or quiz completion.
	•	Shop: unlock on first checkout or pop-up kit purchase.

Each universe will require:
	1.	Event trigger
	•	Define event type (farm_register, brand_page_created, etc.).
	•	Insert into ledger with leaf_delta.
	2.	Handoff logic
	•	Extend redeem/route.ts with additional conditions (farmUnlocked, brandUnlocked, etc.).
	•	Carry unlock flags into the snapshot.
	3.	UI card
	•	Add <UniverseCard title="X" unlocked={!!data?.unlocked?.x} />.
	•	Accent color unique per universe.
	•	“New” pill + celebration on first unlock.

⸻

5. Future Improvements
	•	Persist unlock state in Supabase profiles.unlocked JSONB, not just sessionStorage.
	•	Add animations for each universe (unique glow colors).
	•	Sync Leaf XP live from Supabase via supabase-js subscription.
	•	Create a ledger viewer page for admins (who unlocked what, when).
	•	Add perks system (badges, entitlements) tied to universes.

⸻

6. Dev Notes
	•	Keep main branch clean → all new unlocks follow same flow:
event → ledger → handoff → nebula snapshot → UI card.
	•	Test mobile view every time (grid + pills).
	•	Always include unit unlock tests before pushing (simulate handoff, check snapshot, check UI).

⸻

📌 Template status:
✅ Fund implemented
✅ Market implemented
🔜 Farm, Brand, Factory, Knowledge, Shop