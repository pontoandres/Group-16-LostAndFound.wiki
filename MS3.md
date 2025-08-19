# Selected problem
Lost and Found Tracker
# brainstorming process

## 1. University Gastronomic Offer

**Problem in one line:** Students don’t have a single, reliable source to discover nearby food options with menus, prices, and deals.

**Smart features**
- AI recommendations based on price range, dietary preferences, past choices, time of day, and walking distance.  
- Menu OCR + price normalization: extract menus/photos and standardize prices so students can compare easily.  
- Real-time popularity & queue estimates using aggregated, privacy-preserving location pings + user check-ins.  
- Budget mode: weekly meal planning within a user’s budget; alerts for lunch specials under a target price.  
- Crowdsourced specials & verifications: owners post offers; students upvote/flag; automatic expiry after set time.  
- Allergy & diet filters (gluten-free, vegan, halal) with community-verified tags.  
- AR wayfinding: “walk me there” campus overlay to the venue door.  
- Student ID integration for campus-only discounts; digital stamp cards.  
- Review summaries (LLM-generated) that highlight consistent pros/cons instead of long review lists.

**How it helps:** reduces search friction, surfaces affordable options, and drives traffic to small vendors.

---

## 2. Los Andes Parking App

**Problem in one line:** Users don’t know current availability or wait times; paying and planning are cumbersome.

**Smart features**
- Live occupancy & ETA prediction (time-series model using historical entry/exit + ANPR counts).  
- Virtual queue & 15-min reservations with countdown and no-show release.  
- License plate recognition (ANPR) at entry/exit for automatic time tracking and fee calculation.  
- In-app payments (card/PSE), receipts, and monthly statements.  
- Dynamic guidance: suggests best gate or alternative lots; integrates with Waze/Maps deeplinks.  
- Carpool mode (match nearby students with overlapping schedules) + preferred parking incentives.  
- Safety: night-time “walk with me” map to campus security posts; incident alerts.  
- Accessibility filters (accessible spaces availability).  
- Policy controls for the university (caps, event modes, price rules).

**How it helps:** reduces uncertainty and time loss; smooths traffic at peak hours.

---

## 3. University Marketplace

**Problem in one line:** Buying/selling course-specific materials is fragmented, unsafe, and unorganized.

**Smart features**
- University-verified accounts (uni email / ID), reputation scores, and fraud flags.  
- Course tagging & smart matching (e.g., “CS101 – Tanenbaum – 7th ed.”) with auto-suggestions.  
- AI listing helper: extract title/condition from photo; suggest market price from historical sales.  
- Escrow payments (funds held until both parties confirm handoff).  
- Meet-up scheduler + safe pick-up spots (library lobby, security desk); QR/OTP for completion.  
- Delivery lockers (future) with one-time codes.  
- Dispute center with evidence upload (photos, chat logs).  
- Buyback & donation workflows for end-of-semester purges.

**How it helps:** safer transactions, faster discovery, less waste.

---

## 4. Lost & Found Tracker (Chosen)

**Problem in one line:** Recovering lost items is slow and unreliable; verification is weak; many items are never reclaimed.

**Smart features**
- AI item matching: image + text matching between “lost” reports and “found” posts; confidence score.  
- Ownership verification flow: hidden found-location, challenge questions (stickers, scratches), and handoff PIN.  
- University ID linkage (optional) to deter abuse and track claims.  
- Privacy-aware location sharing: general area shown publicly; exact spot revealed after verification or during handoff.  
- Duplicate detection & moderation to merge similar posts.  
- Push notifications for high-confidence matches or nearby found items.  
- Offline-friendly reporting: manual place entry (e.g., basement with no GPS).  
- Unclaimed pipeline: after X days: donate/auction/recycle; points to finders who cooperate.  
- Analytics for the office: categories, recovery times, hotspots to improve campus operations.

**How it helps:** faster reunions, less fraud, less waste, better campus coordination.

---

## Potential Users for the Lost & Found Tracker

### Primary Users

**Owner (loser of the item)**  
- *Goals:* find item fast; get credible leads; minimize effort.  
- *Pain points:* scattered info; uncertainty; slow response.  
- *Critical features:* easy “report lost” flow, AI matches, precise but safe contact/handoff, notifications.  
- *Success metrics:* time-to-first-match, recovery rate, # steps to claim.

**Finder (student/staff who finds an item)**  
- *Goals:* return item without hassle; avoid being spammed or blamed.  
- *Pain points:* not knowing where to take it; fear of someone faking ownership.  
- *Critical features:* quick “report found” camera flow, guided prompts (brand, marks), hidden-location option, handoff PIN, ability to mark “left at official office.”  
- *Success metrics:* time-to-post, successful handoffs, rewards earned.

**Lost & Found Office Staff**  
- *Goals:* centralize intake; reduce walk-ins for vague queries; verify claims efficiently.  
- *Pain points:* duplicates, limited storage, manual tracking.  
- *Critical features:* admin dashboard, merge/flag duplicates, claim verification checklist, export logs, unclaimed workflows (donate/auction).  
- *Success metrics:* % items reunited, average storage days, staff time saved.

---

### Secondary Users

**Campus Security / Cleaning Staff**  
- *Goals:* quickly log found items during rounds.  
- *Features:* lightweight reporting mode; location presets; batch upload.

**Professors / Administrative Staff**  
- *Goals:* return items left in classrooms or offices.  
- *Features:* quick post from desktop/mobile; “building/room” templates.

**IT / Platform Admin**  
- *Goals:* SSO/ID integration, privacy compliance, audit trails.  
- *Features:* role-based access, logs, retention settings, API hooks.

# Problem descriptions and the decision
## Decision Process Used to Pick the Problem

### Step 1 — Brainstorm & Cluster
We ideated across four areas (food, parking, marketplace, lost & found) and grouped ideas by user pains and feasibility.

### Step 2 — Quick Validation (informal)
We asked ~8 peers about recent experiences:
- Most had lost/found something in the last semester; recovery felt random and slow.  
- Parking pain was high but seen as *“infrastructure dependent.”*  
- Food discovery mattered, but many already rely on Maps/Instagram.  
- Marketplace exists in WhatsApp/FB but is messy; solving safety at scale is non-trivial.  

### Step 3 — Scoring Matrix (1–5; higher is better)

| Criterion              | Gastronomic | Parking | Marketplace | Lost & Found |
|------------------------|-------------|---------|-------------|--------------|
| Community impact       | 3           | 4       | 4           | 5            |
| Feasibility (Sprint 1) | 4           | 2       | 3           | 5            |
| Differentiation        | 3           | 3       | 3           | 5            |
| Data access/control    | 4           | 2       | 3           | 4            |
| Risk & dependencies    | 4           | 2       | 3           | 4            |
| **Total**              | **18**      | **13**  | **16**      | **23**       |

### Step 4 — Decision & Rationale
We chose **Lost & Found Tracker** because it:
- Delivers high, visible impact to the whole campus.  
- Is technically feasible for a working prototype in this sprint.  
- Enables meaningful smart features (AI matching + secure verification) that are novel on campus.  
- Can integrate with the existing office without heavy infrastructure changes.  

# Solution description
# XY empathy maps
# YX personas