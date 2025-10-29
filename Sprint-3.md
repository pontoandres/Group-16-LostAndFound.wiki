# Kotlin app
# Fluter app
## bug fix
## 

## Implemented Business Questions

### BQ1 – Which faculty has reported the most lost objects at the UniversidaddelosAndes?  

Identify the faculty or academic unit whose students or members register the most reports of lost objects, in order to recognize areas or communities with the highest frequency of loss.

The “Faculty Statistics” screen was implemented in Flutter (ReportsByFacultyPage), allowing users to visualize the number of reports submitted, grouped by faculty. This screen consumes the remote function get_reports_by_faculty() from Supabase via the RPC client, displaying the retrieved results in a dynamic list with a card-based design.

In the database, the faculty field was added to the profiles table to record the faculty each user belongs to. Additionally, the SQL function get_reports_by_faculty() was created to count the number of reports (lost_items) associated with users from each faculty, grouping and ordering the results by the total number of reports.

In the user registration interface, the logic and input field were added to capture and store the faculty value in Supabase when creating a new account. Finally, a hamburger menu button was incorporated into the main screen (FeedPage), providing quick access to additional sections such as notifications, history, settings, and profile, enhancing the overall navigation experience within the application.

## Concurrency tactics

- Screens by Laura Ceron: 
- Screens by Manolo  Hernandez:
- Screens by Camilo Rey: Login/Register/claim/statistics

### Technique 1 
- In the LoginPage, the async/await concurrency technique was implemented to execute asynchronous operations without blocking the user interface. The authentication process with Supabase is performed through an asynchronous call within the LoginViewModel, temporarily suspending the method’s execution until a response is received from the server. During this period, the application maintains a smooth UI and displays a loading indicator. This implementation ensures a more efficient interaction between the presentation layer and the authentication service, adhering to Flutter’s concurrency principles.

### Technique 2
- In the RegisterPage, the FutureBuilder concurrency technique was implemented to manage the asynchronous registration process without blocking the UI. The FutureBuilder listens to the register() method, which executes in the background, and automatically updates the interface based on the connection state (loading, success, or error). This approach improves responsiveness and provides immediate visual feedback during asynchronous operations, following Flutter’s event-driven concurrency model.

### Technique 3
- In the ReportsByFacultyPage, the StreamBuilder concurrency technique was implemented to update the faculty statistics reactively. This widget listens to a data stream that periodically retrieves results from the Supabase RPC function get_reports_by_faculty. The UI rebuilds automatically as new data arrives, without blocking the main thread. This approach ensures real-time responsiveness and exemplifies Flutter’s reactive concurrency model.

### Technique 4
- In the ClaimObjectScreen, the compute() function was used to execute code in a separate isolate, implementing parallel concurrency. The technique generates a contact message on a background thread, preventing UI freezes during text processing. This approach demonstrates how Flutter handles CPU-intensive operations in parallel, ensuring a fluid user experience even when background computations occur.
## Eventual Connectivity
## Local Storage
## Caching
## Ethics video