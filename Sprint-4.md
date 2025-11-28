

# Value proposition.

# ---------------------  App flutter

## Previous functionalities fixed.

## Micro-optimizations with profiling before/after.
## Micro-optimization in the Feed (Camilo Rey)
![Imagen de WhatsApp 2025-11-27 a las 21 34 13_e8eac5ee](https://github.com/user-attachments/assets/87a3efae-6e27-48b5-b67e-2426b7dd7410)


## Initial frame performance analysis

The initial analysis of the Performance Timeline reveals a recurring presence of red boxes (jank) and bars with high times in both the UI Frame Time and Raster Time. These patterns indicate that the interface is experiencing delays in the widget construction and rasterization phases, suggesting an overload on the main thread.

This degradation occurs during the rendering of the main list in the FeedPage module, where each item includes an image, text, and additional logic. Specifically, the complete reconstruction of the list and the direct loading of images from the network generate a significant increase in computational cost per frame, which is reflected in the spikes observed in the timeline.

The code snippet responsible for most of the identified cost is shown below:


```dart
return ListView.separated(
  padding: const EdgeInsets.all(12),
  itemCount: vm.items.length,
  separatorBuilder: (_, __) => const SizedBox(height: 10),
  itemBuilder: (_, i) {
    final it = vm.items[i];
    return Card(
      child: ListTile(
        leading: it.imageUrl != null
            ? ClipRRect(
                borderRadius: BorderRadius.circular(6),
                child: Image.network(
                  it.imageUrl!,          // Direct network image load per frame
                  width: 56,
                  height: 56,
                  fit: BoxFit.cover,
                  errorBuilder: (_, __, ___) =>
                      const Icon(Icons.broken_image),
                ),
              )
            : const Icon(Icons.search),
        title: Text(it.title),
        subtitle: Text([
          if (it.location != null && it.location!.isNotEmpty)
            ' ${it.location}',
          if (it.category != null && it.category!.isNotEmpty)
            ' ${it.category}',
          ' ${it.createdAt.toLocal()}',
        ].where((e) => e.isNotEmpty).join(' · ')),
      ),
    );
  },
);
```


## GPU/Rasterization performance observations
![Imagen de WhatsApp 2025-11-27 a las 21 37 55_aae740ac](https://github.com/user-attachments/assets/eb897f47-0e8b-4ae5-8ad2-86ac263b71f0)
[dart_devtools_2025-11-27_21_36_59.093.json](https://github.com/user-attachments/files/23819647/dart_devtools_2025-11-27_21_36_59.093.json)

The rasterization time measurement reveals multiple spikes exceeding the recommended limits for maintaining a smooth experience. This behavior indicates that the rendering engine is performing additional work to compose each list item, increasing the time required by the GPU to rasterize the scene.

This situation arises primarily from the unoptimized loading of remote images into the ListView, forcing the rasterizer to process each raw image during scrolling. Because the images are downloaded and decoded in real time, the rasterization becomes inconsistent, resulting in noticeable delays in the form of janks.

The code snippet associated with this additional GPU workload is shown below:

```dart
child: Image.network(
  it.imageUrl!,          // High raster cost during scrolling
  width: 56,
  height: 56,
  fit: BoxFit.cover,
  errorBuilder: (_, __, ___) =>
      const Icon(Icons.broken_image),
),
```


Analysis of the FeedViewModel module reveals that each state update triggers a complete page rebuild, since the notifyListeners() method impacts the entire widget tree associated with the ChangeNotifierProvider.

The load() function executes cache reads, connectivity checks, Supabase requests, and data decoding operations, all on the main thread. This behavior significantly increases CPU usage during the state update phase and contributes to the costly rebuilds identified in the profiler.

The snippet responsible for the increased CPU usage is as follows:

```dart
Future<void> load() async {
  isLoading = true;
  error = null;
  notifyListeners();   // Triggers a full rebuild
  
  final prefs = await SharedPreferences.getInstance();
  final cached = prefs.getString('feed_cache');
  if (cached != null) {
    try {
      final decoded = json.decode(cached) as List;
      items
        ..clear()
        ..addAll(decoded.map((e) => FeedItem.fromJson(e)));
      notifyListeners();   // Second immediate rebuild
    } catch (_) {}
  }

  final connectivity = await Connectivity().checkConnectivity();
  if (connectivity == ConnectivityResult.none) {
    isLoading = false;
    notifyListeners();     // Third rebuild
    return;
  }

  try {
    final res = await Supabase.instance.client
        .from('lost_items')
        .select(...)
        .order('created_at', ascending: false);

    items
      ..clear()
      ..addAll((res as List).map((e) => FeedItem.fromJson(e)));

    await prefs.setString('feed_cache', ...);
  } finally {
    isLoading = false;
    notifyListeners();     // Fourth rebuild
  }
}
```


Performance Impact Analysis
![Imagen de WhatsApp 2025-11-28 a las 04 37 42_ed07079b](https://github.com/user-attachments/assets/5e1baab5-6ebb-4b27-a618-c45c6c13974a)

Comparing the metrics captured before and after micro-optimization reveals a significant reduction in jank and UI Frame and Raster Frame times. The previous log showed multiple spikes exceeding the 13 ms threshold and consistent red bars, indicating that the interface was overloaded during list reconstruction and remote image processing.

After applying the optimization, the graph shows a stable pattern with considerably lower values, no critical spikes, and the elimination of slow frames. This corresponds to a decrease in the work performed on the main thread during scrolling and widget construction.

Technical Cause of the Initial Problem

The performance degradation was associated with two main factors:

Direct loading of images from the network using Image.network, which forced the rasterizer to decode images in real time for each visible element.

Complete widget tree reconstructions, as notifyListeners() regenerated the entire FeedBody without discriminating between changes.

These behaviors increased composition and rasterization times, generating the slow frames reported in the profiler.

Optimización implementada

El incremento en el rendimiento se obtiene a partir de dos intervenciones directas en el módulo.

1. Sustitución de Image.network por CachedNetworkImage

Esta modificación permite:

Evitar descargas repetidas de imágenes.

Reutilizar versiones ya decodificadas desde memoria o disco.

Reducir el trabajo de rasterización durante el desplazamiento.

Mantener la carga de imágenes fuera del hot path de renderizado.

El siguiente fragmento corresponde a la implementación optimizada:

leading: it.imageUrl != null
    ? ClipRRect(
        borderRadius: BorderRadius.circular(6),
        child: CachedNetworkImage(
          imageUrl: it.imageUrl!,
          width: 56,
          height: 56,
          fit: BoxFit.cover,
          placeholder: (_, __) => const SizedBox(
            width: 24,
            height: 24,
            child: CircularProgressIndicator(strokeWidth: 2),
          ),
          errorWidget: (_, __, ___) => const Icon(Icons.broken_image),
        ),
      )
    : const Icon(Icons.search),

2. Uso de context.select() para limitar reconstrucciones

Se reemplazó la lectura global del ViewModel por selectores específicos, con el fin de evitar reconstrucciones completas del árbol de widgets ante cambios no relacionados.

Los selectores utilizados fueron:

final items = context.select<FeedViewModel, List<FeedItem>>((vm) => vm.items);
final isLoading = context.select<FeedViewModel, bool>((vm) => vm.isLoading);
final error = context.select<FeedViewModel, String?>((vm) => vm.error);


Esto garantiza que cada widget solo se reconstruya cuando cambia exactamente el valor que observa, reduciendo así el trabajo en el hilo principal y mejorando la estabilidad del renderizado.

# New functionalities (including multithreading, local storage, caching, connectivity).

# New views.

# New Business Questions.



