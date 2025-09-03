# Selected Problem

# Proposed Solution

# Revenue Model

# Value Proposal

# Problems - Alternatives - Solutions (PAS)

# Context Canvas

# Personas

### Persona #1:
<img width="1500" alt="Persona1 drawio" src="https://github.com/user-attachments/assets/99fbabc9-6d71-493c-ab7e-226822aa0706" />

### Persona #2:
<img width="800" alt="Persona 2" src="https://github.com/user-attachments/assets/7295f6f2-352c-446b-84a4-ed3c58f9d852" />

### Persona #3:
<img width="800" alt="Persona 3" src="https://github.com/user-attachments/assets/85cd3628-8625-41a4-809f-d22416d9303a" />

### Persona #4 - Analytics:
<img width="800" alt="AnalyticsP" src="https://github.com/user-attachments/assets/310727c5-8d10-43e0-8833-3c1f4bfb5f9e" />

# XY empathy maps

# Business Questions

# VD Map

# Functional Scenarios

---

## FS1 — Report “I lost my wallet”
**Persona:** Andrés (21)  
**User Action:** From **“Report lost”**, he takes a photo of his black wallet, writes “Wallet with Uniandes ID + 2 cards,” selects **Building ML – 3rd floor** as the last location, and taps **Publish**.  
**System Response:** Creates report `LFT-000981`, stores photo securely, geocodes “ML 3rd floor,” tags with **{wallet, documents, black}**, sets status **“Reported”**, and adds to the campus-wide feed.  
**Execution Context:** Mid-range Android phone, **weak Wi-Fi** → offline queue enabled; SSO credentials already in keychain; camera permissions granted; **Spanish locale**.

---

## FS2 — Report “I found headphones” (found item flow)
**Persona:** Martina (19)  
**User Action:** Taps **“Report found”**, uploads a photo of **white headphones** at **Building S – cafeteria**, describes “case with Totoro sticker,” and enables “notify if claimed.”  
**System Response:** Creates item `Found-1243`, normalizes to category **Electronics > Audio**, extracts **keywords** (headphones, white, case, Totoro), and triggers **matching engine** against recent lost reports.  
**Execution Context:** Stable 4G; first-time use of “found” flow → inline tutorial; **NFC not available** on her phone.

---

## FS3 — Search with filters in feed
**Persona:** Natalia (21)  
**User Action:** Opens **Home**, filters by **Category: Documents**, **Building: SD**, **Date: last 48h**, and types **“ID card”**.  
**System Response:** Returns 8 results ordered by **recency + similarity**, shows cards with photo, place, time, and status; saves the **search query** for future alerts.  
**Execution Context:** Valid SSO session (<24h); **battery saver** enabled; good connectivity; **English locale** selected.

---

## FS4 — Match alert (push + deep link)
**Persona:** Andrés  
**User Action:** Receives push: “Possible match: wallet · ML – 3rd floor · 12 min ago.” Opens the deep link.  
**System Response:** Opens the **match view** showing side-by-side comparison (his photo vs. Found-1243), similarity score 0.82, and **“Claim”** button.  
**Execution Context:** Notifications enabled, app in **background**; 4G → loads compressed assets; Bogotá timezone.

---

## FS5 — Ownership verification via unique detail
**Persona:** Andrés  
**User Action:** Taps **“Claim”** and answers challenge: “What initials are engraved inside?” → types **A.R.**; attaches a photo of his **student ID**.  
**System Response:** Validates with photo OCR + ID consistency check, changes status to **“Verified”**, and enables **pickup scheduling**.  
**Execution Context:** **Automatic moderation** passes threshold; if not → queued for human review; encrypted in transit/storage; logged in audit trail.

---

## FS6 — Schedule pickup (ticketing flow)
**Persona:** Andrés  
**User Action:** Selects slot **Today 3:30–4:00 pm**, location **L&F Office (SD-101)**, and confirms.  
**System Response:** Creates appointment **APPT-5572**, sends email + push with QR code, and adds to **Calendar** if permission granted.  
**Execution Context:** Google Calendar integration optional; stable connectivity.

---

## FS7 — In-person pickup with QR/NFC
**Persona:** L&F Office staff + Andrés  
**User Action:** At the counter, Andrés shows **QR code**; staff scans, compares photo evidence, and hands back wallet.  
**System Response:** Sets status **“Delivered”**, records **digital signature + timestamp**, updates analytics (TTR: time-to-recover), and triggers satisfaction survey.  
**Execution Context:** Office tablet in **kiosk mode** with **QR scanner**; wired connection.

---

## FS8 — Claim without appointment (direct coordination)
**Personas:** Martina (finder) + Natalia (owner)  
**User Action:** Natalia taps **“Contact finder”** (protected in-app chat). They agree to meet at **Building A, 2:00 pm**.  
**System Response:** Creates **ephemeral chat** with anti-spam rules, hides personal info, and after confirmation generates **6-digit exchange code** to close case.  
**Execution Context:** **Text-only chat** for low bandwidth; auto-expiry after 24h; logs stored for compliance.

---

## FS9 — Duplicate detection and moderation
**Persona:** L&F Office moderator  
**User Action:** Reviews **suspected duplicates** and sees two reports for “blue Hydro Flask” at **SD-101**.  
**System Response:** Suggests **merging** (keeps both photos as evidence), retains one ID, notifies both reporters, adjusts analytics.  
**Execution Context:** Web admin dashboard; **semantic similarity model**; full traceability of moderation actions.

---

## FS10 — Offline mode reporting (no connectivity)
**Persona:** Martina  
**User Action:** Reports “found black umbrella” inside elevator (no signal) and taps **Save**.  
**System Response:** Stores **draft** locally (photo + metadata + last known GPS/Wi-Fi), marks with **“Pending upload”** badge, auto-syncs once network is restored.  
**Execution Context:** **Connectivity = none**; offline queue encrypted in **Keychain/Keystore**; exponential retry policy.

---

## FS11 — Sensitive document recovery (reinforced verification)
**Persona:** Natalia  
**User Action:** Claims **“citizenship ID card”** found.  
**System Response:** Triggers **reinforced verification**: requires selfie + photo of ID in possession or in-person check; blocks direct chat until approved.  
**Execution Context:** **Data law compliance** (Habeas Data: 60–90 days retention); TLS; basic **spoof detection** on selfie.

---

## FS12 — Personal history & stats
**Persona:** Andrés  
**User Action:** Opens **My Activity** to get proof of process.  
**System Response:** Shows timeline: Reported → Match → Verified → **APPT-5572** → Delivered; allows **PDF export** with timestamp for academic/insurance purposes.  
**Execution Context:** Local **PDF generation**; saved in **/Documents/LFT**; **Spanish locale**, Bogotá timezone.

# Quality Scenarios
