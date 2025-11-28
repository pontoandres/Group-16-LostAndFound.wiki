

# Value proposition.

# ---------------------  App flutter

## Previous functionalities fixed.

## Micro-optimizations with profiling before/after.
# Micro-optimization in the Feed (Camilo Rey)

## Initial frame performance analysis

The initial evaluation of the Performance Timeline shows a recurring presence of red bars (jank) and elevated frame times in both the **UI Frame Time** and **Raster Time**. This pattern indicates delays during widget construction and scene rasterization, suggesting an overload of the main thread.

This behavior occurs primarily during the rendering of the main list in the *FeedPage* module. Each list item includes text, an image, and additional layout logic. The complete reconstruction of the list—together with direct network image loading—leads to an increased computational cost per frame, which is reflected in the spikes visible in the performance timeline.

The following code snippet is responsible for most of the identified cost:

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
            '📍 ${it.location}',
          if (it.category != null && it.category!.isNotEmpty)
            '🏷️ ${it.category}',
          '🕒 ${it.createdAt.toLocal()}',
        ].where((e) => e.isNotEmpty).join(' · ')),
      ),
    );
  },
);
```

---

## GPU/Rasterization performance observations

The rasterization timeline displays repeated peaks exceeding the threshold required for smooth rendering. These spikes indicate that the GPU is performing additional work to composite and paint each list element.

The primary contributor to this behavior is the unoptimized loading of remote images inside a scrolling list. Because each image is fetched, decoded, and drawn during scroll operations, raster workload increases significantly, resulting in observable jank.

The following fragment illustrates the source of GPU overload:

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

---

## State update and rebuild overhead

The analysis of the `FeedViewModel` shows that multiple consecutive calls to `notifyListeners()` trigger full widget-tree rebuilds. Combined with synchronous JSON decoding and list replacement, this increases CPU usage and contributes to the rebuild costs detected in the profiler.

Relevant fragment:

```dart
isLoading = true;
notifyListeners();   // Full rebuild

final cached = prefs.getString('feed_cache');
if (cached != null) {
  final decoded = json.decode(cached) as List;
  items
    ..clear()
    ..addAll(decoded.map((e) => FeedItem.fromJson(e)));
  notifyListeners();  // Second rebuild
}

// Network load
items
  ..clear()
  ..addAll((res as List).map((e) => FeedItem.fromJson(e)));
notifyListeners();    // Third rebuild
```


# New functionalities (including multithreading, local storage, caching, connectivity).

# New views.

# New Business Questions.



