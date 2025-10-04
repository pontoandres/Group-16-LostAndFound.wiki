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
# Arquitectura MVVM en la App
### It’s MVVM (Model View ViewModel)
## What is MVVM?
**MVVM (Model–View–ViewModel)** is an architectural pattern that separates business logic and data access from the user interface (UI).  
Its goal is to keep the code organized, maintainable, and easy to scale.

## Components

- **Model**  
  Represents the data and its structure.  
  Example: the `FeedItem` class that maps records from the `lost_items` table in Supabase.

- **ViewModel**  
  Contains the business logic:  
  - Loads and updates data from Supabase.  
  - Manages states such as `isLoading` and errors.  
  - Notifies the interface when changes occur (using `ChangeNotifier`).  
  Example: the `FeedViewModel` class.

- **View**  
  The screens the user sees.  
  - Only responsible for displaying information and capturing interactions.  
  - Does not access the database directly; it uses the ViewModel to obtain data.  
  Example: `FeedPage`.

## Advantages of using MVVM

- **Maintainability:** if the database or business logic changes, only the ViewModel needs to be updated.  
- **Testability:** logic can be tested without launching the entire UI.  
- **Reusability:** a single ViewModel can serve multiple screens.  
- **Clarity:** the UI stays clean, focused on design, and free of data access code.  


# List of Implemented Features (IF)

#Analytics Pipeline

[pipeline.pdf](https://github.com/user-attachments/files/22704374/pipeline.pdf)
<img width="1538" height="735" alt="supabase-schema-qpfqpjrpjqjtgerbpjtt" src="https://github.com/user-attachments/assets/10ebc1c2-44f3-4e8e-8309-7159ba358364" />

# Ethics Video