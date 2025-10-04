# Implemented Business Questions

# Analytics Pipeline

# Architectural Design
# Arquitectura MVVM en la App
## Es MVVM
## ¿Qué es MVVM?
**MVVM (Model–View–ViewModel)** es un patrón de arquitectura que separa la lógica de negocio y el acceso a datos de la interfaz de usuario (UI).  
Su objetivo es mantener el código ordenado, mantenible y fácil de escalar.

---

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

---

## Ventajas de usar MVVM

- **Mantenibilidad:** si cambia la base de datos o la lógica de negocio, solo modificamos el ViewModel.  
- **Testabilidad:** la lógica puede probarse sin levantar toda la UI.  
- **Reutilización:** un mismo ViewModel puede servir a varias pantallas.  
- **Claridad:** la UI queda limpia, enfocada en el diseño y sin código de acceso a datos.

---

## Resumen

MVVM permite tener una aplicación modular, fácil de mantener y escalar, separando claramente la lógica de negocio y el acceso a datos de la parte visual.  
Es ideal para proyectos que usan **Supabase + Flutter**, ya que mantiene la UI reactiva y sincronizada con los datos en tiempo real.

# List of Implemented Features (IF)

# Ethics Video