# Selected Problem - Lost and Found Tracker
Every day at the Universidad de los Andes, students, professors, and staff misplace personal items such as water bottles, umbrellas, clothing, electronics, or academic materials while moving between classrooms, cafeterias, and other facilities.  

The current recovery process relies mainly on visiting the physical lost-and-found office or spreading information by word of mouth. This system is slow, inefficient, and excludes certain everyday items (like bottles or umbrellas) that the office does not accept.  

As a result, many belongings are never reclaimed, causing frustration, unnecessary expenses, and waste. The lack of a centralized, accessible platform also makes it difficult for finders to know what to do with items they discover on campus.  

This problem represents a gap in the university’s student services: there is no digital tool to connect those who lose items with those who find them. A solution must ensure quick reporting, reliable verification to prevent false claims, and easy coordination between the community and the official lost-and-found office.  

---

# Proposed Solution
Our proposed solution is a mobile application called **Lost and Found Tracker**, designed specifically for the Universidad de los Andes community. The app serves as a centralized hub where students, professors, staff, and campus services can easily report, track, and recover lost items.  

### Core Idea
The system connects those who lose belongings with those who find them, reducing delays and uncertainty in the recovery process. Unlike the existing physical lost-and-found office, which is limited in scope and efficiency, our app introduces smart features that streamline reporting, verification, and claim management.  

### Key Features
- **AI Item Matching (Smart Feature):** Uses image and text recognition to match “lost” reports with “found” posts, generating a confidence score for faster identification.  
- **Ownership Verification:** Hidden-location questions, challenge prompts (brand, color, unique marks), and ID-based claim validation to prevent false claims.  
- **Anonymous Communication:** Temporary alias (e.g., lft-xy12@uniandes.edu or a masked phone number) is generated as a proxy for contact. Messages are relayed by the backend, and aliases expire after 24–72 hours or when the case is closed.  
- **Verification Code Exchange:** The system generates a 6-digit code. Both parties meet at a fixed point on campus, and the rightful owner confirms the claim by entering the code to close the case.  
- **University ID Integration:** Optional linkage with student/staff credentials to ensure trust and accountability.  
- **Flexible Location Sharing:** General area displayed publicly; exact pickup location revealed only after claim verification.  
- **Push Notifications:** Instant alerts when a new found item matches a user’s lost report or is posted nearby.  
- **Unclaimed Items Workflow:** Items not recovered after a set period can be donated, auctioned, or recycled, with rewards for cooperative finders.  
- **Analytics Dashboard for Staff:** Helps the official lost-and-found office monitor categories, hotspots, and recovery times, improving campus-wide efficiency.

---

# Revenue Model
The project adopts a **dual revenue model**:  
1. **University-Supported Model:** The app is funded as part of the university’s student service offerings, ensuring stable operation and integration with existing systems.  
2. **Advertising Model:** Non-intrusive, campus-relevant ads from local businesses (e.g., cafés, copy shops, bookstores) are displayed within the app. This creates an additional revenue stream while providing visibility for businesses that students actually use.  

This combination ensures financial sustainability without placing extra cost on students.  

---

# Value Proposal
The **Lost and Found Tracker** creates value for all stakeholders:  
- **For Students & Staff:** Faster recovery of belongings, reduced stress, and greater trust in the process.  
- **For the University:** More efficient management of lost items, less manual work for staff, and improved sustainability through data-driven insights.  
- **For Local Businesses:** A direct advertising channel to reach the student community in a relevant and contextual way.  
- **For the Community:** Promotes responsibility, collaboration, and resource reuse by reducing waste from unclaimed items.  

---

# Problems - Alternatives - Solutions (PAS)

| **Problem** | **Alternative** | **Solution** |
|-------------|-----------------|--------------|
| Students lose personal items frequently on campus and don’t know how to recover them. | Visit the physical lost-and-found office or ask friends/word of mouth. | Mobile app with centralized reporting and search system. |
| The current lost-and-found office rejects everyday items (e.g., bottles, umbrellas). | Items remain unclaimed or are thrown away. | App allows reporting of all item types, not just “valuable” ones. |
| Long delays in recovering lost items. | Wait days until visiting the office or until finder contacts them. | Push notifications when a found item matches a lost report. |
| False claims where someone pretends ownership. | Manual staff checks at the office. | Ownership verification through challenge prompts, hidden-location questions, and ID validation. |
| No clear instructions for students who find items. | Finder keeps or discards item; some take it to office. | App guides finder with flexible location sharing and secure drop-off/pick-up workflow. |
| Students forget to check the office or don’t know its location. | Ask peers or search bulletin boards/social media. | Digital hub accessible anytime from a phone. |
| Lost items generate stress and unnecessary expenses (buying replacements). | Replace lost items with new purchases. | Faster recovery process reduces stress and cost. |
| Campus staff has no analytics on lost items. | Manual paper logs in the lost-and-found office. | Staff analytics dashboard showing hotspots, recovery times, and item categories. |
| Some users never complete the reporting process (e.g., don’t upload photos). | Incomplete manual reports at the office. | Simple photo-first reporting workflow with reminders to complete posts. |
| Matching lost and found items is slow and manual. | Staff or students manually check notice boards and descriptions. | AI image + text matching with confidence scores for quick identification. |
| Unclaimed items accumulate without proper disposal. | Items are discarded or stored indefinitely. | Workflow for donation, recycling, or auction of unclaimed items with finder rewards. |
| Users may distrust the platform without accountability. | Anonymous posts with no verification. | Optional integration with university ID for credibility and trust. |

# Context Canvas

- <img src="https://github.com/user-attachments/assets/546d2f78-811f-4276-84d7-6f5f58e8b1d8" alt="ContextCanvas" width="1600"/>
- [View full-size Context Canvas (PDF)](https://github.com/user-attachments/files/22131699/Context.Canvas.group.16.drawio.pdf)



# Personas

### Persona #1:
<img width="1500" alt="Persona1 drawio" src="https://github.com/user-attachments/assets/99fbabc9-6d71-493c-ab7e-226822aa0706" />

### Persona #2:
<img width="800" alt="Persona 2" src="https://github.com/user-attachments/assets/7295f6f2-352c-446b-84a4-ed3c58f9d852" />

### Persona #3:
<img width="800" alt="Persona 3" src="https://github.com/user-attachments/assets/85cd3628-8625-41a4-809f-d22416d9303a" />

### Persona #4 - Analytics:
<img width="800" alt="AnalyticsP" src="https://github.com/user-attachments/assets/310727c5-8d10-43e0-8833-3c1f4bfb5f9e" />

# Empathy maps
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


# Business Questions
- What is the average time it takes for a user to upload a post of a lost/found item, and how does it vary by device or network type?

- How often do users experience slowdowns (e.g., >3s load time) when opening the search results page?
 
- How long on average does it take a student to find a potential match for their lost item after searching?
 
- For items reported lost, what percentage are later reported as recovered, and how many days typically pass between the two events?
 
- How many users leave the process before uploading a photo of the lost/found object?
 
- What categories of items (electronics, books, clothing, ID cards) are most frequently reported lost, and could this insight be shared with student associations or university administration to improve campus policies?
 
- Which search methods (filters by date/location, keyword, or photo-based search) are used most frequently by students?
 
- Which functionalities are used less than twice a week?
 
- Do users tend to stay longer on search results pages with photos, and if so, can this point be leveraged for showing campus service announcements (events, ads for local student businesses)?
 
- Which push notification types (new matches found, reminders to check results, campus updates) have the highest open rate?

- Which campus locations generate the highest number of lost item reports, and can this data be used to suggest partnerships with campus facilities (libraries, gyms, cafeterias) for better on-site lost & found stations?

- Which times of year (exam weeks, start/end of semester) show spikes in lost items, and can this data be shared with campus security or facilities for planning?
 
- Which user behaviors (time of report, location of post, search method used) are most strongly correlated with a successful recovery of a lost item?

- Which types of items (electronics, books, clothing) not only get reported most often but also take longest to recover, and how can this insight both improve recommendations to users and inform campus partnerships?

# VD Map
- recommendation: the diagram wont be  clearly visible if you are using Github's "Dark Mode"

<img width="1816" height="994" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/39dad382-1ad0-4be6-8f6e-5194da7359d6" />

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
**System Response:** Opens the **match view** showing side-by-side comparison (his photo vs. Found-1243), similarity score 0.82, and **“Claim”** button. Prepares **relay alias placeholders** for this item so the finder can opt into anonymized coordination later.
**Execution Context:** Notifications enabled, app in **background**; 4G → loads compressed assets; Bogotá timezone.

---

## FS5 — Ownership verification via unique detail
**Persona:** Andrés  
**User Action:** Taps **“Claim”** and answers challenge: “What initials are engraved inside?” → types **A.R.**; attaches a photo of his **student ID**.  
**System Response:** Validates with photo OCR + ID consistency check, changes status to **“Verified”**. After verification, the app offers two options:  
  **(a)** **Schedule pickup** at the L&F office (**FS6/FS7**), or  
  **(b)** **Direct coordination via anonymized relay + Exchange Code** (**FS8**).  
**Execution Context:** **Automatic moderation** passes threshold; if not → queued for human review; encrypted in transit/storage; logged in audit trail.

---

## FS6 — Schedule pickup at office (ticketing flow)
**Persona:** Andrés  
**User Action:** Selects slot **Today 3:30–4:00 pm**, location **L&F Office (SD-101)**, and confirms.  
**System Response:** Creates appointment **APPT-5572**, sends email + push with QR code, and adds to **Calendar** if permission granted.  
**Execution Context:** Google Calendar integration optional; stable connectivity.  
**Note:** This flow is only for **office handoff**; owners choosing **direct coordination** should use **FS8**.

---

## FS7 — In-person pickup with QR/NFC (office)
**Persona:** L&F Office staff + Andrés  
**User Action:** At the counter, Andrés shows **QR code**; staff scans, compares photo evidence, and hands back wallet.  
**System Response:** Sets status **“Delivered”**, records **digital signature + timestamp**, updates analytics (TTR: time-to-recover), and triggers satisfaction survey.  
**Execution Context:** Office tablet in **kiosk mode** with **QR scanner**; wired connection.  
**Note:** For **direct (non-office) handoffs**, closure is done with the **Exchange Code** in **FS8** instead of scanning a QR.

---

## FS8 — Claim without appointment (direct coordination via alias + exchange code)
**Personas:** Martina (finder) + Natalia (owner)  
**User Action:** Natalia taps **“Contact finder”** and chooses **“Anonymized relay”**. The app shows an alias email (e.g., `lft-xy12@uni.edu`) and a masked SMS number she can use to propose a meeting. She sends: “Meet at **Building A, 2:00 pm**.” At the meeting, both open the app and enter the **6-digit Exchange Code** to confirm handoff.  
**System Response:** Creates **temporary relay aliases** (email/SMS) valid for 24–72h; routes messages **without exposing** real contact details; enforces anti-spam/rate limits. Generates a **one-time 6-digit Exchange Code** (with a short validity window around the agreed time). On successful code match, marks the item **“Delivered”**, revokes aliases, purges relay messages per retention policy, and updates the audit log.  
**Execution Context:** No in-app chat required; low-bandwidth friendly; relies on email/SMS relay provider (e.g., SendGrid/Twilio) with TLS; auto-expiry and cleanup jobs; option to fall back to **FS6/FS7** (office pickup) if either party declines relay.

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
**System Response:** Shows the recovery timeline, supporting both office and direct coordination flows:  
- **Direct coordination:** Reported → Match → Verified → **Exchange confirmed (code)** → Delivered  
- **Office pickup:** Reported → Match → Verified → **APPT-5572** → Delivered  

The user can also **export a PDF** with timestamps for academic or insurance purposes.  
**Execution Context:** Local **PDF generation**; saved in **/Documents/LFT**; **Spanish locale**, Bogotá timezone.


# Quality Scenarios



### 1. High Volume of Posts at the End of the Semester
- **Quality Attribute**: Scalability, Performance  
- **State and Context**: The application is used regularly, with occasional posting and searching.  
- **Change in Context**: Hundreds of students post or search for information about lost items simultaneously, after exams or large events.  
- **System Reaction**: The system automatically scales backend services; maintains low latency (<5s), prioritizes critical tasks, and disables non-essential features for a smooth user experience.


### 2. Fast Search with Multiple Active Filters
- **Quality Attribute**: Efficiency, Performance  
- **State and Context**: The user initiates a search with a large database.  
- **Change in Context**: Applies multiple filters (e.g., category, building, "found" status).  
- **System Reaction**: The search engine returns results in less than 2 seconds using optimized indexes and incremental pagination.



### 3. High-Resolution Image Viewing
- **Quality Attribute**: Performance, User Experience  
- **State and Context**: The user browses the found items gallery.  
- **Change in Context**: Attempts to view high-resolution images over mobile data.  
- **System Reaction**: The application loads compressed versions for preview and only loads the full image on demand or over Wi-Fi.



### 4. Intuitive Posting Flow for New Users
- **Quality Attribute**: Usability  
- **State and Context**: A new user attempts to report a lost item for the first time.  
- **Change in Context**: Encounters unclear forms or steps.  
- **System Reaction**: The flow consists of fewer than 5 steps, with required fields marked, auto-completion for categories, and visual aids (icons, hints).



### 5. Effective but Non-Intrusive Notifications
- **Quality Attribute**: Usability, Personalization  
- **State and Context**: The user has active posts (lost item reports).  
- **Change in Context**: Another user comments on or marks a match for a post.  
- **System Reaction**: An instant notification is sent via the preferred channel (in-app or email), grouping events to prevent spam and allowing users to disable specific alert types.



### 6. Readability and Accessibility for People with Low Vision
- **Quality Attribute**: Accessibility  
- **State and Context**: A user with visual impairment uses the application.  
- **Change in Context**: The screen reader or high-contrast theme is activated.  
- **System Reaction**: The interface adjusts the font size, color contrast, and uses semantic tags compatible with screen readers.


### 7. Protection of User's Personal Data
- **Quality Attribute**: Security, Privacy  
- **State and Context**: A user posts a report containing personal data.  
- **Change in Context**: Another user attempts to view the report author's information.  
- **System Reaction**: The phone number and email address are not displayed without explicit consent.

### 8. Prevention of Malicious Posts
- **Quality Attribute**: Security, Moderation  
- **State and Context**: The stream of posts remains within expectations.  
- **Change in Context**: A user attempts to post offensive or fraudulent content.  
- **System Reaction**: The automatic keyword filter is activated; the post is blocked and the moderation team is notified. Other users can report content.



### 9. Secure Authentication Using Institutional Email
- **Quality Attribute**: Security, Authentication  
- **State and Context**: A new user attempts to register.  
- **Change in Context**: Attempts to authenticate with a personal email address or without verification.  
- **System Reaction**: Access is restricted to users verified with a Uniandes institutional account via SSO (OAuth2), preventing unauthorized access.


### 10. Ease of Maintenance and System Evolution
- **Quality Attribute**: Maintainability  
- **State and Context**: The development team is working on adding a new feature (interactive map).  
- **Change in Context**: A new feature is introduced into the system.  
- **System Reaction**: Thanks to the documented modular architecture, the new module integrates without affecting other functionalities or causing errors.


### 11. Compatibility with New Operating System Versions
- **Quality Attribute**: Portability  
- **State and Context**: Users access the application from current versions of iOS and Android.  
- **Change in Context**: Apple and Google release new system updates.  
- **System Reaction**: The development team regularly validates compatibility and updates libraries to ensure continuous operation.


### 12. Resilience to Connection Loss During Posting
- **Quality Attribute**: Reliability, Resilience  
- **State and Context**: A user writes a new report with a photo and description.  
- **Change in Context**: Loses internet connection.  
- **System Reaction**: The post is saved locally and automatically synced once the connection is restored.

# Ethics Video
[Watch the demo in YouTube](https://youtu.be/bER2_BsbPM4)

