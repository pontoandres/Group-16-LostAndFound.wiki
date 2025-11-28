

# Value proposition.

# ---------------------  App flutter

## Previous functionalities fixed.

## Micro-optimizations with profiling before/after.
# Micro-optimization in the Feed (Camilo Rey)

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



