# Implemented Business Questions

## BQ1 – How many lost items are reported each week?  
**Type:** *Type 4 – Benefits from data*  

This question evaluates the frequency of reports created by users and helps measure system usage. The information is obtained from the column `lost_items.created_at`. The query groups the total number of lost item reports by week to identify patterns in user activity, providing valuable insights into engagement trends and potential optimization periods.

---

## BQ2 – Which category of objects is reported the most by users?  
**Type:** *Type 4 – Benefits from data*  

This question identifies which types of objects are most frequently lost. The information is obtained from the column `lost_items.category`. The query counts how many reports belong to each category to determine which types of objects appear most often, helping the university and support staff better understand user behavior and item trends.

---

## BQ3 – Which users have reported the highest number of found items?  
**Type:** *Type 4 – Benefits from data*  

This question measures user participation by identifying the most active users who report found items. The information is obtained from the tables `found_items` and `profiles`, using the relationship between `found_items.user_id` and `profiles.id`. The query counts how many found items each user has reported, allowing the system to recognize active contributors in the community.

---

## BQ4 – How can we reduce the time and effort required for users to report lost items while maintaining accuracy and completeness of information?  
**Type:** *Type 2 – Direct user experience improvement*  

This question evaluates the need for users to manually fill out every field when reporting lost items, which was time-consuming and prone to incomplete information. To address this, we built an **AI-powered smart feature** that automatically analyzes photos of lost items and suggests relevant details, dramatically improving the user experience and data quality.

---

## BQ5 – Are there new updates or claims on items users have posted?  
**Type:** *Type 3 – Features analysis*  

This question explores how users can stay informed about the status of their lost items. To achieve this, a `status` attribute was added to the `lost_items` table. Once a lost item is posted, it is initialized with a **“pending”** status that can change as the recovery process evolves (**“claimed,” “verified,” “retrieved”**). This enables tracking and future improvements in notification features.

---

## BQ6 – How often do users experience issues or delays during the authentication and reporting process?  
**Type:** *Type \** (Type 1 – App Telemetry + Type 2 – User Experience Improvement)*  

This question focuses on evaluating the reliability and performance of two critical flows in the app: **user authentication** (login, registration, password reset) and **lost-item reporting**. By tracking failed login attempts, slow API responses, and report submission times, the team can detect usability bottlenecks or backend issues.  
The information comes from Supabase’s authentication logs and timestamps stored in `auth_logs` and `lost_items`. Analyzing this data helps measure stability after the new authentication module implemented in Sprint 2 and guides improvements to optimize performance and reduce friction for users.



# Analytics Pipeline

# Architectural Design
# Our Architecture Is MVVM

## 1. Clear Separation of Responsibilities
Our application codebase is divided into **Model**, **View**, and **ViewModel**, each with a single responsibility:

- **Model**  
  Defines the structure of the data and how it is mapped to the database.  
  In our case, the `FeedItem` (and similar entities) represent items stored in the `lost_items` table in Supabase. They know how to parse JSON data but do not contain business logic or UI.

- **ViewModel**  
  Manages the business logic, data fetching, and state.  
  For example, `FeedViewModel` retrieves items from Supabase, stores them in memory, and updates the UI through reactive mechanisms (`notifyListeners`). ViewModels are independent of the Flutter UI and only expose data that the View can render.

- **View**  
  Handles the presentation layer (Flutter widgets, navigation, and UI interaction).  
  Screens such as `FeedPage`, `ItemDescriptionScreen`, and `ClaimObjectScreen` display data and respond to user actions. They do not communicate directly with Supabase — they interact only with the ViewModel.

This strict separation keeps the codebase organized and makes it clear where each piece of logic belongs.

---

## 2. Reactive Data Flow
Our app uses **Provider + ChangeNotifier** to connect Views and ViewModels:

- The ViewModel notifies the View when data changes using `notifyListeners`.
- Views subscribe to those changes automatically with `context.watch` or `context.read`.
- When the ViewModel updates its state (e.g., after fetching data), the UI refreshes without manual updates.

This reactive pattern is a key principle of MVVM: the View **observes** the ViewModel’s state.

---

## 3. Improved Testability
Because the business logic is contained in ViewModels (not in the UI), it can be tested independently:

- We can test data fetching, transformations, and error handling in isolation without running a Flutter interface.
- Models are simple data classes that can be mocked in tests.
- The UI can be tested separately, focusing only on rendering and navigation.

This makes our project maintainable and reliable over time.

---

## 4. Scalability and Maintainability
- Adding a new feature means creating a **new View + ViewModel** without modifying unrelated parts of the app.
- Services (like authentication and Supabase integration) can be reused by multiple ViewModels.
- Changes to the UI (such as redesigning a page) do not require touching the data or business logic.

This structure is highly scalable as the app grows.

---

## 5. Alignment With Flutter & Kotlin Best Practices  
Both **Flutter** and **Kotlin** implementations of our project follow their respective architectural and state-management best practices, while sharing the same **MVVM principles**:  

- **In Flutter**, we use **Provider + ChangeNotifier** to implement reactive and declarative UIs, ensuring that state changes in the ViewModel automatically update the View without manual intervention.  
- **In Kotlin (Android)**, we leverage **Android Jetpack components** such as **ViewModel**, **LiveData**, and **Room** to achieve lifecycle-aware state management and clean data persistence.  

---

By adhering to these frameworks’ recommended practices:  
- We keep the UI layer declarative, lightweight, and reactive.  
- We minimize tight coupling between UI and business logic.  
- We ensure consistency, maintainability, and clarity across both platforms.  
- We follow architectures widely adopted and supported in the Flutter and Android developer communities.  


## 6. Business Value of Using MVVM
- **Easier to maintain**: Developers can work on UI and data logic independently.
- **Predictable data flow**: Changes to data always happen in the ViewModel, making the app easier to debug.
- **Better team collaboration**: One developer can focus on UI (Views) while another focuses on data and state (ViewModels).
- **Prepared for future features**: The architecture supports adding new screens and modules without reworking the core.

---

## Conclusion
Our app follows the MVVM pattern because:
- Each layer has a **single, clear responsibility**.
- The data flow between layers is **reactive and testable**.
- It is **scalable, maintainable, and aligned with Flutter best practices**.
- It allows the team to work in parallel and build a robust, future-proof application.
 
# Architecture Diagram
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/9eed810f-4c55-4fbe-b8a9-3c4dafdbbcd1" />

## Rationale

The system follows the **MVVM (Model–View–ViewModel)** architectural pattern to ensure a clear separation of responsibilities, maintainability, and scalability. The design is organized into four main layers within the mobile application, plus a cloud backend powered by **Supabase**.

### 1. UI (Presentation Layer)
- Contains all the application screens: Feed, Authentication (Login/Registration/Password Recovery), Lost Item Report, Item Detail, Profile, and Settings.
- Responsible for **displaying information and capturing user interactions** without handling business logic or accessing data directly.
- Communicates only with the **ViewModels**, listening for state changes to update the interface.

### 2. ViewModels (Logic Layer)
- Act as intermediaries between the UI and the data layer.
- Contain the business logic and state management for each feature (e.g., `FeedViewModel`, `LoginViewModel`, `LostReportViewModel`).
- Transform raw data into UI-friendly formats and keep the presentation layer reactive.

### 3. Services (Data Access Layer)
- Abstract the communication with **Supabase** and other external APIs.
- Include specialized services such as:
  - `supabase_auth_service.dart`: handles authentication and password recovery.
  - `lost_items_service.dart`: manages creation, retrieval, and updating of lost items.
- Decouple business logic from infrastructure concerns, simplifying future maintenance.

### 4. Domain Models (Entity Layer)
- Represent the core entities of the system, for example: `LostItem`.
- Provide strongly-typed classes for safe and consistent data manipulation across the app.

### 5. Backend (Supabase Cloud)
- Provides authentication, real-time data, and file storage.
- **Key services used:**
  - **Auth:** user registration, login, and password reset.
  - **Postgres Database:** stores lost items and user profiles.
  - **Storage:** stores images of lost items.
  - **Realtime:** automatically updates the feed when new items are added.

### Data Flow
1. The user interacts with the **UI**, which notifies the corresponding **ViewModel**.
2. The **ViewModel** calls the appropriate service to fetch or send data.
3. The **Service** communicates with **Supabase** for authentication, storage, or database operations.
4. Data flows back to the top: Service → ViewModel → UI.
5. Supabase **Realtime** updates the ViewModel, which refreshes the UI automatically.




 

# List of Implemented Features (IF)

# Analytics Pipeline
<img src="https://github.com/user-attachments/assets/a14e0029-f8f1-4eff-8017-f9046ea464ca" alt="pipeline" width="800"/>


#Flutter SDK
/Users/manolohernandez/Documents/Group-16-LostAndFound/flutter_app/build/app/outputs/flutter-apk/app-release.apk



# Ethics Video
[Watch the ethics video for this sprint](https://youtu.be/Z6jATz_FISk?si=ZmPs_lxik4PiHGD5)