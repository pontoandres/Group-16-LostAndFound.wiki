# Problem and Solution Description
## Lost and Found Tracker (Problem Description)

Every day at the Universidad de los Andes, students, professors, and staff misplace personal items such as water bottles, umbrellas, clothing, electronics, or academic materials while moving between classrooms, cafeterias, and other facilities. The current recovery process relies mainly on visiting the physical lost-and-found office or spreading information by word of mouth. This system is slow, inefficient, and excludes certain everyday items (like bottles or umbrellas) that the office does not accept.  

As a result, many belongings are never reclaimed, which causes frustration, unnecessary expenses, and waste. The lack of a centralized, accessible platform also makes it difficult for finders to know what to do with items they discover on campus.  

This problem represents a gap in the university’s student services: there is no digital tool to connect those who lose items with those who find them. A solution must ensure quick reporting, reliable verification to prevent false claims, and easy coordination between the community and the official lost-and-found office. 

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

# Context Canvas
<img width="3000"  alt="Context Canvas Group16" src="https://github.com/user-attachments/assets/b847f474-5362-45e9-ac9d-77ee6c88b30a" />

# Business Questions
- What is the average time it takes for a user to upload a post of a lost/found item, and how does it vary by device or network type?
 
- How long on average does it take a student to find a potential match for their lost item after searching?
 
- For items reported lost, what percentage are later reported as recovered, and how many days typically pass between the two events?
 
- How many users leave the process before uploading a photo of the lost/found object?
 
- What categories of items (electronics, books, clothing, ID cards) are most frequently reported lost, and could this insight be shared with student associations or university administration to improve campus policies?
 
- Which search methods (filters by date/location, keyword, or photo-based search) are used most frequently by students?
 
- Which functionalities are used less than twice a week?
 
- Do users tend to stay longer on search results pages with photos, and if so, can this point be leveraged for showing campus service announcements (events, ads for local student businesses)?
 
- Which campus locations generate the highest number of lost item reports, and can this data be used to suggest partnerships with campus facilities (libraries, gyms, cafeterias) for better on-site lost & found stations?
 
- Which user behaviors (time of report, location of post, search method used) are most strongly correlated with a successful recovery of a lost item?

# Problems – Alternatives – Solutions (PAS)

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


# VD Map
- recommendation: the diagram wont be  clearly visible if you are using Github's "Dark Mode"
<img width="1800"  alt="image" src="https://github.com/user-attachments/assets/1ff9d905-00c4-44b8-adad-44fe7d77ba24" />
