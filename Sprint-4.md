

# Value proposition.

# ---------------------  App flutter

## Previous functionalities fixed.

## Micro-optimizations with profiling before/after.
## Micro-optimization in the feed (Camilo Rey)
### Initial frame performance analysis
The initial analysis of the Performance Timeline reveals a recurring presence of red boxes (jank) and bars with high times in both the UI Frame Time and Raster Time. These patterns indicate that the interface is experiencing delays in the widget construction and rasterization phases, suggesting an overload on the main thread.

This degradation occurs during the rendering of the main list in the FeedPage module, where each item includes an image, text, and additional logic. Specifically, the complete reconstruction of the list and the direct loading of images from the network generate a significant increase in computational cost per frame, which is reflected in the spikes observed in the timeline.

The code snippet responsible for most of the identified cost is shown below:

\`\`\`dart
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
                  it.imageUrl!,
                  width: 56,
                  height: 56,
                  fit: BoxFit.cover,
                  errorBuilder: (_, __, ___) => const Icon(Icons.broken_image),
                ),
              )
            : const Icon(Icons.search),
        title: Text(it.title),
        subtitle: Text([
          if (it.location != null && it.location!.isNotEmpty) ' ${it.location}',
          if (it.category != null && it.category!.isNotEmpty) ' ${it.category}',
          ' ${it.createdAt.toLocal()}',
        ].where((e) => e.isNotEmpty).join(' · ')),
        onTap: () {
          Navigator.pushNamed(
            context,
            AppRoutes.matchDetail,
            arguments: it,
          );
        },
      ),
    );
  },
);
\`\`\`

# New functionalities (including multithreading, local storage, caching, connectivity).

# New views.

# New Business Questions.



