# Kotlin app

### Implemented Business Questions

---

### BQ1 -  Which item categories are reported most frequently in the last 30 days?

(Implemented by Ponto Andrés Moreno 202224525 — Android/Kotlin)

Scope. Analytics is backend-only (no UI screen). The app syncs aggregated results in the background and caches them locally. The chart is displayed in Supabase Studio.

### Backend (Supabase) artifacts

VIEW (for charting in Studio):
```sql
create or replace view v_top_categories_30d as
with counts as (
  select coalesce(category,'Uncategorized') as category, count(*)::bigint as total
  from public.lost_items
  where created_at >= now() - interval '30 days'
  group by coalesce(category,'Uncategorized')
),
grand as ( select sum(total)::numeric as grand_total from counts )
select c.category,
       c.total,
       case when g.grand_total>0 then round(100*c.total/g.grand_total,1) else 0 end as share_pct
from counts c cross join grand g
order by c.total desc, c.category
limit 10;
```

Chart: Bar  — X axis: categories | Y axis: total
Screenshot: 
<img width="1352" height="554" alt="Screenshot 2025-10-31 213815" src="https://github.com/user-attachments/assets/221edf4c-b903-417f-a461-b8a561ba4da7" />


---

RPC (used by the app to sync):
```sql
create or replace function reports_per_category(
  p_start timestamptz, p_end timestamptz, p_limit int default 10
)
returns table(category text, total bigint, share numeric)
language sql as $$
  with windowed as (
    select category from public.lost_items
    where created_at >= p_start and created_at < p_end
  ),
  counts as ( select category, count(*)::bigint as total from windowed group by category ),
  grand  as ( select sum(total)::numeric as grand_total from counts )
  select c.category, c.total,
         case when g.grand_total>0 then (c.total/g.grand_total) else 0 end as share
  from counts c cross join grand g
  order by c.total desc, c.category
  limit p_limit;
$$;
grant execute on function reports_per_category(timestamptz,timestamptz,int) to anon, authenticated;
```
---

### Android-side logic (no UI for this BQ — runs in background + caching)

- data/remote/SupabaseBqApi.kt → Calls rpc("reports_per_category", …) using suspend
- data/local/... → Room (BqCategoryEntity, BqCategoryDao, DbProvider)
- data/repository/BqRepository.kt → Coordinates network + Room + TTL
- workers/BqRefreshWorker.kt → Downloads and persists (if network is available)
- workers/BqJobs.kt → enqueueBqRefreshLast30Days(context) (rolling 30-day window)
- data/remote/ConnectivityMonitor.kt → ConnectivityManager.NetworkCallback exposed as Flow
- ui/home/HomeActivity.kt
  - In onCreate() → calls enqueueBqRefreshLast30Days(applicationContext)
  - Re-triggers on reconnect (ConnectivityMonitor.observe(...))
  - Uses Rx (debounce) in feed search bar to meet RxKotlin requirement

---

### BQ2 – How can we automatically generate detailed, searchable descriptions from images to improve item discoverability? (Implemented by Esteban Orjuela)

Users often write minimal or generic descriptions when reporting lost items, which reduces searchability and matching. Because of this, manually creating detailed descriptions is time-consuming and can miss important visual details. Taking this into account, we implemented the "Smart Description Generation" feature under the AI smart feature on our Kotlin app `ImageAnalysisService`, which automatically extracts visual attributes from item photos and generates natural language descriptions and titles.

The service analyzes captured images using pixel-level processing to identify dominant color (e.g., "Black", "Light Blue", "Dark Grey") by sampling RGB values across the image and matching them to color names using distance calculations. On the other hand, condition assessment evaluates image brightness variance and contrast to categorize items as "New/Excellent", "Good", "Fair", or "Used". Also, size estimation is based on image dimensions relative to detected objects. And finally, distinctive features are detected through color variation analysis, identifying patterns such as solid colors vs. multi-colored items and brightness characteristics.

Taking this into account, the title generation was enhanced to include visual attributes, so instead of generic labels like "Phone", titles now incorporate color and condition, producing results such as "Black Smartphone (Good condition)" or "Blue Backpack - Large". This uses a new `generateEnhancedTitle()` method that combines the detected color, normalized item label, condition assessment, and size information into a descriptive title format.

Besides this, description generation was improved through a new `generateDetailedCaption()` method that creates natural language captions, in which these descriptions start with item identification ("A Smartphone in Black"), include condition and size information, list distinctive visual features, and add category-specific context. For example, a generated description might read: "A Smartphone in Black (Good condition) - Medium size with Solid color, Bright appearance. An electronic device that may require verification of serial numbers or unique identifiers."

---
### BQ3 -  What proportion of offline claims created monthly are eventually uploaded, and does this indicate the offline feature is being used as intended?

(Implemented by Juan Andrés Reyes 202210295 — Android/Kotlin)

With this feature, various strategies are being used. Firstly, up to 10 lost items that the user has clicked on will be saved in the app's cache. This allows for offline browsing of items of interest. The user can access freely to both the detail and claim item screens. The latter one being where the user can write a claim for the specific item, which will be saved in the Room database (pending_claims specifically). This covers the side of local storage. Lastly, once the user regains internet connection, the claim request will be automatically uploaded to the Supabase DB.

This feature greatly incentivizes users to open the detail of items that seem similar to them. This is because the offline browsability covers the basic steps of creating a claim request.

<img width="1193" height="94" alt="{169213A4-2B77-4932-8AC9-5956D7C15DEA}" src="https://github.com/user-attachments/assets/814e479d-54f7-4c7e-80b8-0cf1ba691e13" />

#### Visualization of a Claim uploaded via Eventual Connectivity with usage of Cache and Local Storage 

---

### Concurrency / Multithreading (4 Required Techniques)

#### Ponto Andres

1. Callbacks (Lambdas) → ConnectivityManager.NetworkCallback
   - File: data/remote/ConnectivityMonitor.kt
   - We wrap system callbacks (onAvailable / onLost) into a callbackFlow, emitting ConnectionState.
   - Reconnection triggers a BQ refresh (repo/worker).

2. Kotlin Coroutines (suspend / launch / Worker)
   - SupabaseBqApi.fetchTopCategories(...) is a suspend function.
   - BqRepository.refreshIfNeeded(...) runs in a coroutine scope (viewModelScope or Worker).
   - Prevents UI blocking; uses appropriate dispatchers for I/O and parsing.

3. Flow (Kotlin Coroutines Flow)
   - BqCategoryDao.observe(windowStart, windowEnd): Flow<List<...>> — Room emits updates.
   - ConnectivityMonitor.observe(context): Flow<ConnectionState> — detects online/offline state.
   - Enables reactive patterns and future UI widgets.

4. RxJava / RxKotlin
   - In HomeActivity, the search bar uses RxBinding:
     edtSearch.textChanges().debounce(300ms)
   - Allows non-blocking feed filtering.
   - Demonstrates Rx integration at UI level.

#### Esteban Orjuela

1. Callbacks (Lambdas) → ImageAnalysisService.extractAttributesWithCallback<br><br>
File: `services/ImageAnalysisService.kt`
* Wraps image attribute extraction into a callback API. 
* Executor runs pixel analysis on a background thread.
* Handler posts results to the main thread via callback.

2. Kotlin Coroutines (suspend / launch / async)<br><br>
Files:
* `services/ImageAnalysisService.kt` (analyzeImage)
* `ui/report/ReportLostItemViewModel.kt` (submitLostItem)<br>

   Uses explicit dispatchers:
* `Dispatchers.IO` for file I/O
* `Dispatchers.Default` for CPU work (image processing, attributes)
* `async()` for parallel ML Kit analyses (labeling + object detection)
* `withContext()` to switch dispatchers<br><br>
   Prevents UI blocking and uses appropriate dispatchers for I/O, CPU, and UI.

3. Flow (Kotlin Coroutines Flow)<br><br>
File: `services/ImageAnalysisService.kt`
* `analyzeImageWithFlow()` returns `Flow<AnalysisProgress>` streaming real-time analysis progress. 
* Uses `flowOn(Dispatchers.Default)` for the producer. 
* Emits `Loading, AttributesExtracted, Complete, Error states`.
* Enables reactive UI updates and progress indicators.

4. RxJava / RxKotlin<br><br>
File: `data/repository/LostItemsRepositoryImpl.kt`
* `uploadImageWithRxJava()` uses RxJava `Single<String>` for image uploads.
* `subscribeOn(Schedulers.io())` for work
* `observeOn(AndroidSchedulers.mainThread())` for results. 
* Demonstrates RxJava for async file uploads with explicit threading control.

---

### Kotlin — Eventual Connectivity (ECn)

- Detection: ConnectivityMonitor emits Available / Unavailable.
- Deferred execution: BqRefreshWorker uses Constraints(NetworkType.CONNECTED); if offline, the job stays queued and runs when connection is restored.
- Retries: Uses exponential backoff via WorkRequest.
- Functionality: BQ syncing is best-effort and transparent to users; app works using cached data if offline.

#### Andrés Reyes
* `ConnectivityReceiver.kt` class constantly checks for network connectivity updates. Logs when the device is offline for ease of debugging. When back online, tries uploading the Pending Claims that are stored locally in the device.

---

### Kotlin — Local Storage

- Room Table: bq_categories(category, total, share, window_start, window_end, updated_at)
- Purpose: Store latest 30-day snapshot of category stats for offline availability and minimal audit trail (updated_at).
- TTL (Repository): If data is fresh, skip remote fetch.

#### Andrés Reyes
* `AppDatabase.kt` Where the local database is created.
* `PendingClaim.kt` Data-class with the same shape as the `Claim.kt` data-class, with the main difference being the Id.
* `PendingClaimOff.kt` Data-class similar to `PendingClaim.kt`, however there's no Id. This decision was made for ease of uploading the claim eventually to the database.
* `PendingClaimDao.kt` Data Access Object for Pending Claims. 
* `ClaimObjectActivity.kt` Handles the save in case of no connectivity to the internet. Also notifies the user with a Toast about the save and eventual upload.

---

### Kotlin — Caching

- Read-through cache using Room:
  - Refresh from Supabase → persist in local Room DB.
  - If no internet, latest stored data is served.
  - Ensures consistency with backend VIEW and avoids RPC spam.

#### Andrés Reyes
`ItemDetailActivity.kt` Handles the cache saving of clicked Lost Items. Ensures enough data is saved for usage of other functionalities.
`HomeActivity.kt` Cached items are loaded upon a failure to load the Lost Items in the database. It is also important the values sent through Intent, since these are of high relevance for the detail screen to be able to save.
---

### How to Reproduce (TA Checklist)

### Supabase (backend)

1. Execute the SQL for the VIEW and RPC above.
2. Go to SQL Editor → Chart, run:
   select * from v_top_categories_30d;
   Save as a chart.


### Android App

1. Launch HomeActivity on a real device.
2. Check logs for BqRefreshWorker running (on launch and reconnection).
3. Disconnect and reconnect internet → refresh should auto-trigger (ECn).
4. Check Room DB is updated (log output from BqRepository / Worker).


# Fluter app

### Implemented Business Questions
### BQ1 – Which faculty has reported the most lost objects at the UniversidaddelosAndes?   (implemented by camilo Rey)

Identify the faculty or academic unit whose students or members register the most reports of lost objects, in order to recognize areas or communities with the highest frequency of loss.

The “Faculty Statistics” screen was implemented in Flutter (ReportsByFacultyPage), allowing users to visualize the number of reports submitted, grouped by faculty. This screen consumes the remote function get_reports_by_faculty() from Supabase via the RPC client, displaying the retrieved results in a dynamic list with a card-based design.

In the database, the faculty field was added to the profiles table to record the faculty each user belongs to. Additionally, the SQL function get_reports_by_faculty() was created to count the number of reports (lost_items) associated with users from each faculty, grouping and ordering the results by the total number of reports.

In the user registration interface, the logic and input field were added to capture and store the faculty value in Supabase when creating a new account. Finally, a hamburger menu button was incorporated into the main screen (FeedPage), providing quick access to additional sections such as notifications, history, settings, and profile, enhancing the overall navigation experience within the application.

### BQ2 – Which category of objects is most frequently reported as lost by users of the Universidad de los Andes community?

(implemented by Manolo Hernández)

The goal of this analysis is to identify the category of objects that are most frequently reported as lost by users within the university. This allows the system to determine which types of belongings are more prone to being misplaced and to provide insights for improving preventive strategies and awareness among the university community.

The “Category Statistics” screen was developed in Flutter (CategoryStatisticsPage), enabling users to visualize the number of lost items grouped by category. This interface retrieves data from Supabase using a dedicated RPC function named get_reports_by_category(), which performs an SQL query that aggregates all reports from the lost_items table according to their category and orders them by the total count of reports. The resulting data is then displayed dynamically through a card-based UI, providing a clear and accessible view of the most common categories of lost items.

On the database side, the function get_reports_by_category() was implemented in Supabase to count and group lost items based on their category attribute. Items with no category assigned are automatically classified as “Uncategorized” to maintain data consistency. This logic ensures that every reported item is represented in the analytics, even if incomplete data is provided by the user.

Finally, the “Category Statistics” option was integrated into the application’s main navigation menu (Drawer) for easy access. This integration enhances the user experience by offering quick access to both faculty-based and category-based statistics, contributing to a more complete understanding of the lost-and-found trends within the Uniandes ecosystem.

### BQ3 — Which faculty has changed their password the most at the Universidad de los Andes?

*(implemented by Laura Cerón)*

Identify the faculty or academic unit whose members complete the highest number of password changes. This metric helps us spot adoption of security best-practices, the effectiveness of account-hygiene messages, and possible hotspots of forgotten-password incidents.

**“Password Change Statistics” screen (Flutter).**
A new screen, `PasswordChangesByFacultyPage`, was added under `lib/presentation/statistics/`. It consumes the Supabase RPC `get_password_changes_by_faculty()` and renders a dynamic card list ordered by the total number of **successful password updates** per faculty. An extra drawer entry (“Password Change Statistics”) was included to reach this view quickly from the main menu.

**Instrumentation in the app (ViewModels).**

* In `ResetPasswordViewModel`, after a successful `auth.updateUser(UserAttributes(password: ...))`, the app **inserts an audit record** into `password_audit` with `user_id` and `changed_at`. This guarantees we only count *completed* changes.
* (Optional, complementary) In `ForgotPasswordViewModel` we also log **recovery requests** into `password_audit_requests` (email + timestamp). These are *not* counted for this BQ but provide context about demand and friction before the actual change.

**Database changes (Supabase).**

1. Table `password_audit (id, user_id, changed_at)` with RLS.
2. (If profiles already store faculty) a SQL **view or join** links `password_audit.user_id` → `profiles (faculty)`.
3. RPC `get_password_changes_by_faculty()` that returns rows `{ faculty, total_changes }`, grouping by faculty and ordering by `total_changes DESC`.

**Offline & caching (eventual connectivity).**
The screen listens to connectivity via `connectivity_plus`. When offline, it shows a banner and falls back to a small local cache (`password_changes_cache` + `password_changes_cache_date` in `SharedPreferences`) so the last computed ranking remains visible until the device reconnects.


- Screens by Laura Ceron: forgotPassword / Statistics PasswordChangesByFacultyPage
- Screens by Manolo  Hernandez:LostReport/ catgory statistics
- Screens by Camilo Rey: Login/Register/claim/statistics

## Concurrency tactics
## LostReport Concurrency

###Technique 1 

In ForgotPasswordViewModel.recover(), the async/await pattern is used to sequence the whole flow: connectivity check → Supabase password-reset call → local write to SharedPreferences → (best-effort) audit insert. While these operations run, the ViewModel toggles isLoading so the button disables and a loader is shown, keeping the UI responsive and avoiding main-thread stalls. This cleanly encapsulates asynchronous network I/O and side-effects behind a single awaitable action. (Implemented by Laura Cerón)

###Technique 2 

The email field is pre-filled with a FutureBuilder that listens to prefillEmailFuture (which reads last_logged_email from SharedPreferences). The screen builds immediately, then rebuilds when the future completes—showing the cached email without blocking the first frame. This improves perceived performance and supports offline use because the pre-fill doesn’t rely on the network. (Implemented by Laura Cerón)

###Technique 3 

A StreamBuilder subscribes to offlineStream (derived from Connectivity().onConnectivityChanged). When the device loses or regains connectivity, the stream emits and the UI reacts in real time: a MaterialBanner warns the user and the action button gets effectively disabled via isLoading/guards. No manual refresh is needed; the view stays consistent with the device’s state. (Implemented by Laura Cerón)

###Technique 4 

Before sending the request, email validation runs inside a background isolate using compute(_validateEmailIsolate, …). Moving the regex parsing and normalization off the main thread prevents micro-jank on low-end devices and keeps typing and scrolling smooth, even if validation grows more complex later. This shows true parallel concurrency in Flutter by offloading CPU work away from the UI isolate. (Implemented by Laura Cerón)

### Technique 1
In the ReportLostItemPage, the async/await concurrency technique was used to execute asynchronous operations when uploading images and sending the lost item report to Supabase.
This allows the submit() method inside the LostReportViewModel to wait for the database and storage responses without freezing the UI.
During these operations, the interface remains responsive and displays a loading indicator while asynchronous tasks (such as image upload or record creation) are being processed.
This ensures smooth user interaction and adheres to Flutter’s event-driven concurrency model.
(Implemented by Manolo Hernández)

### Technique 2

The FutureBuilder concurrency technique was integrated to handle asynchronous initialization processes, such as loading user session data from Supabase before the report form becomes active.
This allows the UI to rebuild automatically based on the connection state—showing loading states, errors, or ready data without blocking the main thread.
It provides immediate feedback to users during network-dependent operations and improves responsiveness across the app.
(Implemented by Manolo Hernández)

### Technique 3

The StreamBuilder concurrency technique was implemented to enable real-time updates of the lost item feed after a report is submitted.
This listens to the Supabase lost_items table through a subscription channel in the LostItemsService.
When a new record is inserted, the UI automatically refreshes with the new data, ensuring a reactive experience without manually refreshing the screen.
This demonstrates Flutter’s reactive concurrency principles for real-time applications.
(Implemented by Manolo Hernández)

### Technique 4

On the same screen, the compute() function was used to process image compression in an isolated thread before uploading to Supabase Storage.
This implements parallel concurrency, offloading heavy CPU work (like image byte processing) to another isolate.
It prevents UI blocking while processing large image files and ensures that even with high-resolution photos, the interface remains smooth and interactive.
(Implemented by Manolo Hernández)

### Technique 1 
- In the LoginPage, the async/await concurrency technique was implemented to execute asynchronous operations without blocking the user interface. The authentication process with Supabase is performed through an asynchronous call within the LoginViewModel, temporarily suspending the method’s execution until a response is received from the server. During this period, the application maintains a smooth UI and displays a loading indicator. This implementation ensures a more efficient interaction between the presentation layer and the authentication service, adhering to Flutter’s concurrency principles. (implemented by camilo Rey)

### Technique 2
- In the RegisterPage, the FutureBuilder concurrency technique was implemented to manage the asynchronous registration process without blocking the UI. The FutureBuilder listens to the register() method, which executes in the background, and automatically updates the interface based on the connection state (loading, success, or error). This approach improves responsiveness and provides immediate visual feedback during asynchronous operations, following Flutter’s event-driven concurrency model. (implemented by camilo Rey)


### Technique 3
- On the ReportsByFacultyPage, the StreamBuilder concurrency technique was implemented to reactively update faculty statistics. This widget listens to a data stream that periodically retrieves the results of the Supabase RPC function `get_reports_by_faculty`. The user interface is automatically rebuilt as new data arrives, without blocking the main thread. This allows for real-time response and exemplifies Flutter's reactive concurrency model. (implemented by camilo Rey)


### Technique 4
- On the ClaimObjectScreen, the `compute()` function was used to execute code in an isolated environment, implementing parallel concurrency. This technique generates a contact message on a background thread, preventing the user interface from being blocked during text processing. This demonstrates how Flutter handles CPU-intensive operations in parallel, enabling a smooth user experience even when calculations are performed in the background. (implemented by camilo Rey)
## LostReport Eventual Connectivity


The implementation focused on ensuring that users can still interact with the Lost Item reporting feature even when their device temporarily loses internet connection or operates under unstable network conditions. To accomplish this, full support for connectivity detection and user feedback was added through the integration of the connectivity_plus Flutter library.

The connectivity_plus package was used to perform real-time detection of the device’s network state, allowing the app to identify whether the user is connected via Wi-Fi, mobile data, or has no connection at all. This information was leveraged within the LostReportViewModel, where a verification is executed before attempting to upload any data to Supabase. If the user is offline, the system prevents the operation from executing and instead displays a contextual message through a SnackBar, indicating that it is not possible to post the item due to the absence of an internet connection. This design prevents unnecessary network calls, reduces error handling overhead, and enhances the user experience by providing immediate feedback.

Within the LostReportViewModel, the connectivity verification occurs in the submit(BuildContext context) method, which first calls a private helper _hasInternet(). This method checks the current connectivity status using the Connectivity().checkConnectivity() function and performs a quick validation against a reachable remote address (example.com). If no connection is detected, the submission process is halted and the user receives a visual alert reading:

"You can’t post an item because you don’t have Internet."

This interaction pattern aligns with the principle of eventual connectivity, allowing the application to handle connectivity interruptions gracefully. Instead of throwing network errors or silently failing, the system communicates the problem clearly to the user, ensuring that the application remains stable and responsive even in offline scenarios.

Moreover, this structure sets the foundation for future enhancements such as offline caching or queued submissions. By isolating the network validation logic inside the ViewModel, the app can later evolve to store temporary reports locally and synchronize them automatically when connectivity is restored. This modular design not only reinforces resilience but also adheres to Flutter’s event-driven architecture, enabling responsive UI behavior across varying connectivity states.

(implemented by Manolo Hernández)
## Eventual Connectivity 


The solution was to implement full support for offline functionality and disconnection within the application, ensuring users can continue using core features even if they lose their internet connection or are in environments with unstable connectivity. To achieve this, two Flutter libraries were integrated: connectivity_plus and shared_preferences. 

The connectivity_plus library was downloaded and installed to enable real-time detection of the device's network status. This tool identifies whether the user is connected to the internet via Wi-Fi, mobile data, or has no connection at all. Shared_preferences, on the other hand, was used to create a persistent local storage system that temporarily saves relevant information, such as user credentials or registration forms, to provide a seamless experience even when the remote server (Supabase) is unavailable. Both libraries were installed using the commands `flutter pub add connectivity_plus` and `flutter pub add shared_preferences`.

To structure this functionality, a new file called network_monitor.dart was first created within the services folder. This file implements a class called NetworkMonitor, which centralizes network detection logic using a Stream that emits updates whenever the device changes state, for example, when it goes from connected to disconnected. This service acts as a monitoring layer that can be reused from any screen in the application, allowing for dynamic reactions to connectivity changes. Thanks to this component, it's possible to display visual alerts or modify the behavior of certain buttons depending on the current connection status.

Subsequently, direct modifications were applied to several screens in the main flow: LoginPage, RegisterPage, and the screens related to the object feed and faculty statistics. On the login screen (login_page.dart), a network check was added using Connectivity().checkConnectivity() before attempting to authenticate to Supabase. If there is no connection, the system checks if a user previously stored in SharedPreferences exists. If a registered email address is found, direct access to the feed is granted, enabling a controlled offline mode where the user can browse previously loaded content without reconnecting. If no saved user exists, the application displays a message indicating that offline login is unavailable and a connection is required. Additionally, when the user successfully logs in online, their email address is stored locally in SharedPreferences to enable future offline sessions.

On the registration screen (register_page.dart), a pending registration caching strategy was implemented. When a user attempts to create an account and lacks an internet connection, the application does not discard the entered information but saves all form data (email, password, name, university code, and faculty) in local memory using SharedPreferences. A message is displayed indicating that the registration was stored locally and will be automatically sent once the internet connection is restored. When the application detects connectivity again, the pending registration is automatically executed with the saved data, and after the process is complete, the stored information is deleted. This logic was implemented directly within the _RegisterPageContentState class and initialized in the initState() method, ensuring that the synchronization attempt is executed as soon as the screen loads. This introduced a form of eventual resilience, where user actions are not lost but rather postponed until the network environment is favorable.

Finally, on the Feed and ReportsByFaculty screens, the connectivity system can also be leveraged to manage visual alerts or determine whether to display cached data in case of a connection failure. Specifically, in the FeedViewModel, these mechanisms can be used to store lost objects retrieved from the server and keep them locally available, so the user can continue to view reports without relying on an active connection. (implemented by camilo Rey)

## Local Storage

- LoginPage
Local persistence was implemented using SharedPreferences to store the last entered email address (last_logged_email) and automatically load it when the screen starts. The authenticated user (user_email) is also preserved to enable offline access when there is no network connection.(implemented by camilo Rey)

- RegisterPage
Local persistence was added using SharedPreferences to save the data of the last successfully created user (last_registered_user) and prefill these values when reopening the screen. The functionality to store pending registrations in case of no connection is also maintained.(implemented by camilo Rey)

- ReportsByFacultyPage
Local storage was implemented with SharedPreferences to save the results of the RPC get_reports_by_faculty (faculty_cache) and the update date (faculty_cache_date). In case of network loss, the screen displays the previously stored data. (implemented by camilo Rey)

- ClaimObjectScreen
Local persistence was added using SharedPreferences to save the information of the last viewed contact (last_contact_name, last_contact_email), allowing basic contact data to remain accessible from the device. (implemented by camilo Rey)
- LostReportPage 
Local persistence was implemented using SharedPreferences to temporarily store unsent report data (lost_report_draft), including the title, description, category, location, date, and image (in base64 format). When the user reopens the screen, the unfinished report is automatically restored, enabling continuation of the report even after losing the internet connection or closing the app. Once the report is successfully submitted to Supabase, the locally stored draft is cleared. (implemented by Manolo Hernández)

- ForgotPasswordPage 
Implemented with SharedPreferences to cache the last entered email (last_logged_email). On screen load, the email is prefilled via a FutureBuilder. While typing, the app auto-saves the email (debounced 600 ms). After a successful recovery request, the cached value is updated. This improves UX and works even when offline because the prefill does not require network. (implemented by Laura Cerón)

## Caching
A caching mechanism was implemented in the LostReportViewModel using SharedPreferences to locally store unsent report data and maintain application state between sessions. This approach ensures that user input (such as title, description, category, location, image, and date) is preserved even when the app is closed or when there is no internet connection.
Once connectivity is restored and the report is successfully submitted, the cached data is automatically cleared, preventing redundant uploads.
This strategy improves user experience by providing offline continuity and temporary local data caching for pending reports. (implemented by Manolo Hernández)

## Pipeline diagram
<img width="768" height="512" alt="PIPELINE2" src="https://github.com/user-attachments/assets/53405f6d-3d63-4b32-af81-c6ca0746b575" />

## APK Kotlin
[APK Kotlin]()

## APK Flutter
[APK Flutter](https://github.com/user-attachments/files/23280978/app-release.zip)

## Design solutions with eventual connectivity 
[Solutions with eventual connectvity](https://github.com/pontoandres/Group-16-LostAndFound/wiki/(class-activity)-Aspects-to-be-considered-when-designing-the-connectivity-strategy)

## Ethics video
[Ethics video](https://youtu.be/nSTEiTtvI3k)