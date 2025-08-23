# Selected problem and description
## Lost and Found Tracker

Every day at the Universidad de los Andes, students, professors, and staff misplace personal items such as water bottles, umbrellas, clothing, electronics, or academic materials while moving between classrooms, cafeterias, and other facilities. The current recovery process relies mainly on visiting the physical lost-and-found office or spreading information by word of mouth. This system is slow, inefficient, and excludes certain everyday items (like bottles or umbrellas) that the office does not accept.  

As a result, many belongings are never reclaimed, which causes frustration, unnecessary expenses, and waste. The lack of a centralized, accessible platform also makes it difficult for finders to know what to do with items they discover on campus.  

This problem represents a gap in the university’s student services: there is no digital tool to connect those who lose items with those who find them. A solution must ensure quick reporting, reliable verification to prevent false claims, and easy coordination between the community and the official lost-and-found office.  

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


# Decision Process Used to Pick the Problem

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
- Enables meaningful smart features, like secure verification, that are novel on campus.  
- Can integrate with the existing office without heavy infrastructure changes.  

# Solution description
## Solution Description

Our proposed solution is a mobile application called **Lost and Found Tracker**, designed specifically for the Universidad de los Andes community. The app serves as a **centralized hub** where students, professors, staff, and campus services can easily report, track, and recover lost items.

### Core Idea
The system connects those who lose belongings with those who find them, reducing delays and uncertainty in the recovery process. Unlike the existing physical lost-and-found office, which is limited in scope and efficiency, our app introduces smart features that streamline reporting, verification, and claim management.

### Key Features  
- AI item matching: image + text matching between “lost” reports and “found” posts; confidence score.  
- **Ownership Verification**: Hidden-location questions, challenge prompts (brand, color, unique marks), and ID-based claim validation to prevent false claims.  
- **University ID Integration**: Optional linkage with student/staff credentials to ensure trust and accountability.  
- **Flexible Location Sharing**: General area displayed publicly; exact pickup location revealed only after claim verification.  
- **Push Notifications**: Instant alerts when a new found item matches a user’s lost report or is posted nearby.  
- **Unclaimed Items Workflow**: Items not recovered after a set period can be donated, auctioned, or recycled, with rewards for cooperative finders.  
- **Analytics Dashboard for Staff**: Helps the official lost-and-found office monitor categories, hotspots, and recovery times, improving campus-wide efficiency.  

### Benefits
- **For Students & Staff**: Faster recovery of belongings, less stress, and stronger trust in the system.  
- **For the University**: Reduced manual workload for staff, better data on lost items, and a more sustainable way to manage unclaimed objects.  
- **For the Community**: Encourages responsibility, collaboration, and recycling of resources.  

### Alignment with Sprint Goals
The Lost and Found Tracker balances **technical feasibility** (prototype-ready in Sprint 1) with **high impact** across the entire campus community. It leverages smart features such as AI matching, ID integration, and structured verification to deliver a solution that is both **innovative** and **practical** without requiring major infrastructure changes.


# XY Empathy Maps
### Empathy Map #1: Juan Jose Hurtado
- **User**: Juan José Hurtado, undergraduate student, active on campus, frequently moving between classrooms, cafeteria, and common areas. Has lost items like water bottles before and is aware of the official lost-and-found process, though he finds it inconvenient.
- [Download PDF version](https://github.com/user-attachments/files/21868791/Empathy.map.Juan.jose_2025-08-19_21-30-27.pdf)
- <img src="https://github.com/user-attachments/assets/47b71b34-8023-49c2-9db6-2985530a3547" alt="Empathy Map Juan Jose" width="500" />


### Empathy Map #2:
- **User**: Alejandro Lancheros, a student at the University of the Andes, has lost thermoses and umbrellas, items he has often tried to recover but has been unable to do so due to the lack of a tool that allows them to be recovered.
-![Empathy map](https://github.com/user-attachments/assets/b3e3a04e-8461-431a-b6ea-37ca22fffab4)


### Empathy Map #3:
- **User**: Leonardo García, a student who visits many classrooms because of the classes he attends to. He notices the objects left behind by other students and the confusion this situation can lead to.

- [Download PDF version](https://github.com/user-attachments/files/21920170/EM3.pdf)

- <img width="500" alt="EM3" src="https://github.com/user-attachments/assets/1f4e324e-6b23-4d25-8123-e2fed2331b77" />


### Empathy Map #4:
- **User**: Sebastian Hernandez, A student that after calculus class and a meeting on the library , realize that he lost his jacket.

<img src="https://github.com/user-attachments/assets/6477737e-e35a-4d04-8dad-01d8b771ca8a"  alt="Empathy Map Sebastian" width="500"/>

### Empathy Map #5:
- **User**: Jennifer Uniandes student, usually moving between classes, library, and cafeteria. She has lost items like headphones and notebooks. She knows about the lost and found office but feels it is slow and not very practical.

<img src="https://github.com/user-attachments/assets/b2546f5b-3655-40b8-aa3b-e0c33b5967f7" alt="Empathy Map Jennifer" width="500"/>






# YX personas

### Persona #1:
<img width="1500" alt="Persona1 drawio" src="https://github.com/user-attachments/assets/99fbabc9-6d71-493c-ab7e-226822aa0706" />

### Persona #2:
<img width="800" alt="Persona 2" src="https://github.com/user-attachments/assets/7295f6f2-352c-446b-84a4-ed3c58f9d852" />



### Persona #3:
<img width="1521" height="1636" alt="Persona 3" src="https://github.com/user-attachments/assets/85cd3628-8625-41a4-809f-d22416d9303a" />
