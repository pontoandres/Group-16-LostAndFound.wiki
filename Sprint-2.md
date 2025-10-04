# Implemented Business Questions

## BQ1 – How many lost items are reported each week?
** This question evaluates the frequency of reports created by users and helps measure system usage. The information is obtained from the column lost_items.created_at. The query groups the total number of lost item reports by week to identify patterns in user activity.
SQL query:

** select date_trunc('week', created_at) as week, count(*) as total_reports
from lost_items
group by week
order by week desc;


## BQ2 – Which category of objects is reported the most by users?
**This question identifies which type of objects are most frequently lost. The information is obtained from the column lost_items.category. The query counts how many reports belong to each category to determine which types of objects appear most often.
SQL query:

select category, count(*) as reports
from lost_items
group by category
order by reports desc;


## BQ3 – Which users have reported the highest number of found items?
** This question measures user participation by identifying the most active users who report found items. The information is obtained from the tables found_items and profiles, using the relationship between found_items.user_id and profiles.id. The query counts how many found items each user has reported.
SQL query:

select p.name, count(f.id) as total_found
from found_items f
join profiles p on f.user_id = p.id
group by p.name
order by total_found desc;

# Analytics Pipeline

# Architectural Design
# Arquitectura MVVM en la App
## Es MVVM
## ¿Qué es MVVM?
**MVVM (Model–View–ViewModel)** es un patrón de arquitectura que separa la lógica de negocio y el acceso a datos de la interfaz de usuario (UI).  
Su objetivo es mantener el código ordenado, mantenible y fácil de escalar.

## Componentes

- **Model**  
  Representa los datos y su estructura.  
  Ejemplo: la clase `FeedItem` que mapea registros de la tabla `lost_items` en Supabase.

- **ViewModel**  
  Contiene la lógica de negocio:  
  - Carga y actualiza datos desde Supabase.  
  - Maneja estados como `isLoading` y errores.  
  - Notifica a la interfaz cuando hay cambios (usando `ChangeNotifier`).  
  Ejemplo: la clase `FeedViewModel`.

- **View**  
  Son las pantallas que ve el usuario.  
  - Solo se encargan de mostrar la información y capturar interacciones.  
  - No acceden directamente a la base de datos; usan el ViewModel para obtener datos.  
  Ejemplo: `FeedPage`.


## Ventajas de usar MVVM

- **Mantenibilidad:** si cambia la base de datos o la lógica de negocio, solo modificamos el ViewModel.  
- **Testabilidad:** la lógica puede probarse sin levantar toda la UI.  
- **Reutilización:** un mismo ViewModel puede servir a varias pantallas.  
- **Claridad:** la UI queda limpia, enfocada en el diseño y sin código de acceso a datos.

# List of Implemented Features (IF)

# Ethics Video