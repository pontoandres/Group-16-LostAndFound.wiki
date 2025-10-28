# Implemented Business Questions

## BQ1 – Which faculty has reported the most lost objects at the UniversidaddelosAndes?  
Identify the faculty or academic unit whose students or members register the most reports of lost objects, in order to recognize areas or communities with the highest frequency of loss.

### The “Faculty Statistics” screen was implemented in Flutter (ReportsByFacultyPage), allowing users to visualize the number of reports submitted, grouped by faculty. This screen consumes the remote function get_reports_by_faculty() from Supabase via the RPC client, displaying the retrieved results in a dynamic list with a card-based design.

In the database, the faculty field was added to the profiles table to record the faculty each user belongs to. Additionally, the SQL function get_reports_by_faculty() was created to count the number of reports (lost_items) associated with users from each faculty, grouping and ordering the results by the total number of reports.

In the user registration interface, the logic and input field were added to capture and store the faculty value in Supabase when creating a new account. Finally, a hamburger menu button was incorporated into the main screen (FeedPage), providing quick access to additional sections such as notifications, history, settings, and profile, enhancing the overall navigation experience within the application.

