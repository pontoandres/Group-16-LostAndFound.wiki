# Implemented Business Questions

## BQ1 – How many lost items are reported each week?
This question evaluates the frequency of reports created by users and helps measure system usage. The information is obtained from the column lost_items.created_at. The query groups the total number of lost item reports by week to identify patterns in user activity.


## BQ2 – Which category of objects is reported the most by users?
This question identifies which type of objects are most frequently lost. The information is obtained from the column lost_items.category. The query counts how many reports belong to each category to determine which types of objects appear most often.


## BQ3 – Which users have reported the highest number of found items?
This question measures user participation by identifying the most active users who report found items. The information is obtained from the tables found_items and profiles, using the relationship between found_items.user_id and profiles.id. The query counts how many found items each user has reported.

## BQ4

## BQ5

## BQ6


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
flowchart TB
    %% =======================
    %% CAPAS DEL FLUTTER APP
    %% =======================

    subgraph UI["📱 Presentation (lib/presentation)"]
        FEED[FeedPage]
        AUTH[LoginPage, RegisterPage, ForgotPassword, ResetPassword]
        REPORT[LostReportScreen]
        DETAIL[ItemDescriptionScreen, ClaimObjectScreen]
        CONFIG[Config, Notifications, Profile, History, Camera]
    end

    subgraph VM["🧩 ViewModels (lib/viewmodels)"]
        VM_FEED[FeedViewModel]
        VM_AUTH[LoginViewModel, RegisterViewModel, ForgotPasswordVM, ResetPasswordVM]
        VM_REPORT[LostReportViewModel]
    end

    subgraph SVC["⚙️ Services (lib/services)"]
        AUTH_SVC[supabase_auth_service.dart]
        LOST_SVC[lost_items_service.dart]
    end

    subgraph DOMAIN["📦 Domain Models (lib/models)"]
        LOST_MODEL[LostItem]
    end

    %% =======================
    %% SUPABASE BACKEND
    %% =======================
    subgraph SUPABASE["☁️ Supabase Cloud"]
        AUTHB[Auth]
        DB[(Postgres: lost_items, profiles)]
        ST[Storage (images)]
        RT[Realtime]
    end

    %% =======================
    %% FLUJOS
    %% =======================
    UI --> VM
    VM --> SVC
    SVC --> DOMAIN

    %% Servicios se conectan con Supabase
    AUTH_SVC --> AUTHB
    LOST_SVC --> DB
    LOST_SVC --> ST
    LOST_SVC --> RT

    %% Respuestas vuelven hacia arriba
    AUTHB --> AUTH_SVC
    DB --> LOST_SVC
    ST --> LOST_SVC
    RT --> LOST_SVC

    LOST_SVC --> VM_FEED
    AUTH_SVC --> VM_AUTH
    VM_AUTH --> UI
    VM_FEED --> UI
    VM_REPORT --> UI

 

# List of Implemented Features (IF)

# Analytics Pipeline
<img src="https://github.com/user-attachments/assets/a14e0029-f8f1-4eff-8017-f9046ea464ca" alt="pipeline" width="800"/>


#Flutter SDK
/Users/manolohernandez/Documents/Group-16-LostAndFound/flutter_app/build/app/outputs/flutter-apk/app-release.apk



# Ethics Video