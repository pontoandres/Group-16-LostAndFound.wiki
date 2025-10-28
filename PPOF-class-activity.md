# Kotlin

## List of Performance Points of Failure (PPoF)

| **PPoF** | **What Can Go Wrong / Symptoms** |
|-----------|----------------------------------|
| **HTTP: Fetch Lost Items (Feed)** | UI may freeze if the query or JSON parsing runs on the main thread; noticeable lag when loading large data sets; excessive network fetching. |
| **HTTP: Create Lost Item + Upload Image (Storage + PostgREST)** | Image compression and upload can block the UI; missing retry logic; high network/data usage. |
| **HTTP: Authentication (Login / Register / Reset Password)** | Running authentication requests on the main thread may cause UI freezing, delays, or unresponsiveness under poor connectivity. |
| **Local I/O: Capture or Read Photo (Cache Directory)** | Reading or writing large image files on the main thread can trigger ANRs (Application Not Responding errors). |
| **Bitmap Decoding / Usage (Previews and Thumbnails)** | Large bitmaps can cause OutOfMemory (OOM) errors; constant garbage collection during scrolling reduces performance. |
| **Rendering Scrollable Lists (RecyclerView)** | Overuse of `notifyDataSetChanged()` or lack of pagination/diffing leads to UI jank and frame drops. |
| **Long Local Tasks (Image Compression, Hashing, Thumbnail Generation)** | CPU-intensive operations running on the main thread increase latency and battery consumption. |
| **Context-Aware Feature (After 6 PM Inside Campus)** | Running geofencing or time calculations on the main thread causes stutters and high battery drain if not throttled. |
| **Feed Caching (Local or Network)** | Without caching, the app reloads all data on each visit, increasing latency and network consumption. |

---

## Code Locations Involved in Each PPoF

| **PPoF** | **Relevant Code Files / Components** |
|-----------|--------------------------------------|
| **HTTP: Fetch Lost Items (Feed)** | `data/repository/LostItemsRepositoryImpl.kt` – handles Supabase queries and parsing of lost item data.<br>`viewmodel/FeedViewModel.kt` – triggers data loading in background threads.<br>`ui/home/HomeActivity.kt` – displays the feed data in the UI. |
| **HTTP: Create Lost Item + Upload Image** | `data/repository/LostItemsRepositoryImpl.kt` – uploads image to Supabase Storage and inserts metadata into PostgREST.<br>`ui/report/ReportItemActivity.kt` – form used to submit new lost items. |
| **HTTP: Authentication (Login / Register / Reset Password)** | `data/auth/AuthRepository.kt` – performs login, registration, and password reset calls to Supabase Auth.<br>`ui/auth/LoginActivity.kt`, `ui/auth/RegisterActivity.kt`, `ui/auth/ResetPasswordActivity.kt` – manage user input and state. |
| **Local I/O: Capture or Read Photo** | `ui/camera/CameraActivity.kt` – manages camera capture and temporary file creation.<br>`utils/FileUtils.kt` or `utils/ImageUtils.kt` – reads/writes image files to cache directory. |
| **Bitmap Decoding / Usage** | `ui/home/adapter/LostItemsAdapter.kt` – loads and displays images inside RecyclerView using Coil or Glide.<br>`ui/common/BaseActivity.kt` – may handle shared image loading or preview logic. |
| **Rendering Scrollable Lists (RecyclerView)** | `ui/home/adapter/LostItemsAdapter.kt` – binds data to list items.<br>`viewmodel/FeedViewModel.kt` – provides list data to the adapter.<br>`ui/home/HomeActivity.kt` – contains the RecyclerView instance. |
| **Long Local Tasks (Compression, Hashing, Thumbnail Generation)** | `data/repository/LostItemsRepositoryImpl.kt` – image compression before upload.<br>`utils/ImageCompressor.kt` – handles bitmap resizing and quality reduction. |
| **Context-Aware Feature (After 6 PM Inside Campus)** | `ui/common/BaseActivity.kt` – evaluates time and GPS location to trigger contextual notifications. |
| **Feed Caching (Local or Network)** | `data/cache/CacheManager.kt` or local Room database (if implemented).<br>`LostItemsRepositoryImpl.kt` – retrieves cached data before making a network call. |

---

## Threading Decision for Each PPoF

| **PPoF** | **Execution Thread / Method** |
|-----------|-------------------------------|
| **HTTP: Fetch Lost Items (Feed)** | Execute in a **worker thread** using Kotlin Coroutines with `Dispatchers.IO`. Expose results to the UI through `LiveData` or `Flow`. |
| **HTTP: Create Lost Item + Upload Image** | Perform both **compression and upload** in a **worker thread** (`Dispatchers.IO`). For reliability and retries, consider using **WorkManager** to handle the upload job in the background. |
| **HTTP: Authentication (Login / Register / Reset Password)** | Run in a **worker thread** with `Dispatchers.IO` to avoid blocking the UI while waiting for network responses. |
| **Local I/O: Capture or Read Photo** | Handle file operations in a **worker thread** (`Dispatchers.IO`) to prevent ANRs (Application Not Responding). |
| **Bitmap Decoding / Usage (Previews and Thumbnails)** | Use **Coil** or **Glide**, which automatically decode images off the main thread. If manual decoding is needed, wrap it in `withContext(Dispatchers.IO)` or `Dispatchers.Default` depending on whether it’s I/O or CPU bound. |
| **Rendering Scrollable Lists (RecyclerView)** | UI updates must happen on the **main thread**, but use `ListAdapter` or `AsyncListDiffer` to calculate diffs in a **background thread** before updating the RecyclerView. |
| **Long Local Tasks (Image Compression, Hashing, Thumbnail Generation)** | Execute in a **worker thread** using `Dispatchers.Default` for CPU-bound work or `Dispatchers.IO` for file-based operations. |
| **Context-Aware Feature (After 6 PM Inside Campus)** | Perform location and time calculations in a **background thread**. Only send results or notifications back to the **main thread** for UI updates. |
| **Feed Caching (Local or Network)** | Load and write cache data in a **worker thread** (`Dispatchers.IO`), keeping only UI binding on the main thread. |

---

## Optimization Strategy per PPoF

| **PPoF** | **Optimization Strategy** |
|---|---|
| **HTTP: Fetch Lost Items (Feed)** | **Pagination** with Paging 3; **select only needed columns**; enable **HTTP caching** (ETag/If-Modified-Since); **retry with exponential backoff** on transient failures; reasonable **timeouts** (e.g., connect/read 10–15s). Prefer **cache-first** (Room) + refresh-in-background. |
| **HTTP: Create Lost Item + Upload Image** | **JPEG compression** (quality 75–85) and **resize** (max 1280px longest side) before upload; run with **WorkManager** (retries, network constraints, survives app restarts); **show progress**; **fail fast** on unsupported formats; upload **image first**, then write DB record using the returned URL. |
| **HTTP: Authentication** | Run in `Dispatchers.IO`; **debounce** login/register buttons; **short timeouts**; **memoize** minimal user profile after login; **avoid redundant calls** (single source of truth in repo/VM). |
| **Local I/O: Capture/Read Photo** | Use `context.cacheDir` for temporaries; all I/O on `Dispatchers.IO`; **delete temp files** after success; **stream** where possible (avoid loading entire file into memory); validate available storage before writing. |
| **Bitmap Decoding / Usage** | Use **Coil** (or Glide) with **placeholders**, **error drawables**, `size(ViewSizeResolver)` to avoid huge bitmaps; **memory + disk cache** enabled; **no full-res loads**; prefer **RGB_565** when acceptable; avoid expensive transformations on the main thread. |
| **Rendering Scrollable Lists (RecyclerView)** | Replace `notifyDataSetChanged()` with **ListAdapter + DiffUtil**; keep bind logic **minimal**; **view recycling** correct; enable **prefetching** and `setHasFixedSize(true)` when list size is stable; avoid nested weights/overdraw; keep item layouts lightweight. |
| **Long Local Tasks (Compression, Hashing, Thumbnails)** | Move to `Dispatchers.Default/IO`; **chunk** work if possible; reuse buffers; avoid repeated allocations; consider **WorkManager** if task must survive process death; **cancel** work when leaving screen (lifecycle-aware). |
| **Context-Aware Feature (After 6 PM Inside Campus)** | **Throttle**/debounce location updates (e.g., min distance/time); compute rule off-main; **persist last state** to avoid duplicate notifications; respect **battery saver**; request **balanced accuracy** not high-accuracy GPS unless needed. |
| **Feed Caching (Local or Network)** | **Room** as single source of truth + **RemoteMediator** (Paging 3); define **TTL** (e.g., 5–10 min) or manual **pull-to-refresh**; store **thumbnails** locally; **invalidate** cache on create/update/delete events. |

---

### Quick Wins
**Coil (image loading)**
```kotlin
imageView.load(item.imageUrl) {
    crossfade(true)
    placeholder(R.drawable.placeholder)
    error(R.drawable.error)
    size(ViewSizeResolver(imageView)) // avoids loading huge bitmaps
}
```

ListAdapter + DiffUtil
```kotlin
class LostItemsAdapter : ListAdapter<LostItem, VH>(DIFF) {
    companion object {
        val DIFF = object : DiffUtil.ItemCallback<LostItem>() {
            override fun areItemsTheSame(a: LostItem, b: LostItem) = a.id == b.id
            override fun areContentsTheSame(a: LostItem, b: LostItem) = a == b
        }
    }
}
```

Coroutine context (network & I/O off-main)
```kotlin
suspend fun fetchItems(): List<LostItem> = withContext(Dispatchers.IO) {
    supabase.postgrest["lost_items"].select().decodeList<LostItem>()
}
```

JPEG resize before upload
```kotlin
suspend fun prepareForUpload(src: File): File = withContext(Dispatchers.Default) {
    // Decode bounds -> compute inSampleSize -> compress to temp file (quality ~80)
    ImageCompressor.compressToMax(src, maxPx = 1280, quality = 80)
}
```

WorkManager (retries + constraints)
```kotlin
val req = OneTimeWorkRequestBuilder<UploadPhotoWorker>()
    .setConstraints(Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()
    )
    .build()
WorkManager.getInstance(context).enqueue(req)

```

Paging 3 (avoid overfetching)
```kotlin
fun pagedFeed(): Flow<PagingData<LostItem>> =
    Pager(PagingConfig(pageSize = 20, prefetchDistance = 2)) {
        LostItemsPagingSource(supabase)
    }.flow

```

### Acceptance Targets (to Verify Improvements)

| **Metric** | **Target / Expected Behavior** |
|-------------|--------------------------------|
| **Feed loading time** | First page loads in **< 800 ms** on Wi-Fi; subsequent pages in **< 500 ms** or served from cache. |
| **Scroll performance** | **Smooth 60 fps** scrolling on lists with **100+ items** containing images (no visible jank). |
| **Item creation** | UI remains responsive during image upload; **progress bar** visible; **automatic retry** if the network drops. |
| **Memory usage** | No **OutOfMemory (OOM)** errors; minimal garbage collection pauses during scrolling. |

# Flutter

## List of Performance Points of Failure (PPoF)

| **PPoF** | **What Can Go Wrong / Symptoms** |
|-----------|----------------------------------|
| **HTTP: Fetch Lost Items (Feed)** | UI may freeze if the query or JSON parsing runs on the main thread; noticeable lag when loading large data sets; excessive network fetching. |
| **HTTP: Create Lost Item + Upload Image (Storage + PostgREST)** | Image compression and upload can block the UI; missing retry logic; high network/data usage. |
| **HTTP: Authentication (Login / Register / Reset Password)** | Running authentication requests on the main thread may cause UI freezing, delays, or unresponsiveness under poor connectivity. |
| **Local I/O: Capture or Read Photo (Cache Directory)** | Reading or writing large image files on the main thread can trigger ANRs (Application Not Responding errors). |
| **Bitmap Decoding / Usage (Previews and Thumbnails)** | Large bitmaps can cause OutOfMemory (OOM) errors; constant garbage collection during scrolling reduces performance. |
| **Rendering Scrollable Lists (RecyclerView)** | Overuse of `notifyDataSetChanged()` or lack of pagination/diffing leads to UI jank and frame drops. |
| **Long Local Tasks (Image Compression, Hashing, Thumbnail Generation)** | CPU-intensive operations running on the main thread increase latency and battery consumption. |
| **Context-Aware Feature (After 6 PM Inside Campus)** | Running geofencing or time calculations on the main thread causes stutters and high battery drain if not throttled. |
| **Feed Caching (Local or Network)** | Without caching, the app reloads all data on each visit, increasing latency and network consumption. |

---

## Code Locations Involved in Each PPoF

| **PPoF** | **Relevant Code Files / Components** |
|-----------|--------------------------------------|
| **HTTP: Fetch Lost Items (Feed)** | `data/repository/LostItemsRepositoryImpl.kt` – handles Supabase queries and parsing of lost item data.<br>`viewmodel/FeedViewModel.kt` – triggers data loading in background threads.<br>`ui/home/HomeActivity.kt` – displays the feed data in the UI. |
| **HTTP: Create Lost Item + Upload Image** | `data/repository/LostItemsRepositoryImpl.kt` – uploads image to Supabase Storage and inserts metadata into PostgREST.<br>`ui/report/ReportItemActivity.kt` – form used to submit new lost items. |
| **HTTP: Authentication (Login / Register / Reset Password)** | `data/auth/AuthRepository.kt` – performs login, registration, and password reset calls to Supabase Auth.<br>`ui/auth/LoginActivity.kt`, `ui/auth/RegisterActivity.kt`, `ui/auth/ResetPasswordActivity.kt` – manage user input and state. |
| **Local I/O: Capture or Read Photo** | `ui/camera/CameraActivity.kt` – manages camera capture and temporary file creation.<br>`utils/FileUtils.kt` or `utils/ImageUtils.kt` – reads/writes image files to cache directory. |
| **Bitmap Decoding / Usage** | `ui/home/adapter/LostItemsAdapter.kt` – loads and displays images inside RecyclerView using Coil or Glide.<br>`ui/common/BaseActivity.kt` – may handle shared image loading or preview logic. |
| **Rendering Scrollable Lists (RecyclerView)** | `ui/home/adapter/LostItemsAdapter.kt` – binds data to list items.<br>`viewmodel/FeedViewModel.kt` – provides list data to the adapter.<br>`ui/home/HomeActivity.kt` – contains the RecyclerView instance. |
| **Long Local Tasks (Compression, Hashing, Thumbnail Generation)** | `data/repository/LostItemsRepositoryImpl.kt` – image compression before upload.<br>`utils/ImageCompressor.kt` – handles bitmap resizing and quality reduction. |
| **Context-Aware Feature (After 6 PM Inside Campus)** | `ui/common/BaseActivity.kt` – evaluates time and GPS location to trigger contextual notifications. |
| **Feed Caching (Local or Network)** | `data/cache/CacheManager.kt` or local Room database (if implemented).<br>`LostItemsRepositoryImpl.kt` – retrieves cached data before making a network call. |

---

## Threading Decision for Each PPoF

| **PPoF** | **Execution Thread / Method** |
|-----------|-------------------------------|
| **HTTP: Fetch Lost Items (Feed)** | Execute in a **worker thread** using Kotlin Coroutines with `Dispatchers.IO`. Expose results to the UI through `LiveData` or `Flow`. |
| **HTTP: Create Lost Item + Upload Image** | Perform both **compression and upload** in a **worker thread** (`Dispatchers.IO`). For reliability and retries, consider using **WorkManager** to handle the upload job in the background. |
| **HTTP: Authentication (Login / Register / Reset Password)** | Run in a **worker thread** with `Dispatchers.IO` to avoid blocking the UI while waiting for network responses. |
| **Local I/O: Capture or Read Photo** | Handle file operations in a **worker thread** (`Dispatchers.IO`) to prevent ANRs (Application Not Responding). |
| **Bitmap Decoding / Usage (Previews and Thumbnails)** | Use **Coil** or **Glide**, which automatically decode images off the main thread. If manual decoding is needed, wrap it in `withContext(Dispatchers.IO)` or `Dispatchers.Default` depending on whether it’s I/O or CPU bound. |
| **Rendering Scrollable Lists (RecyclerView)** | UI updates must happen on the **main thread**, but use `ListAdapter` or `AsyncListDiffer` to calculate diffs in a **background thread** before updating the RecyclerView. |
| **Long Local Tasks (Image Compression, Hashing, Thumbnail Generation)** | Execute in a **worker thread** using `Dispatchers.Default` for CPU-bound work or `Dispatchers.IO` for file-based operations. |
| **Context-Aware Feature (After 6 PM Inside Campus)** | Perform location and time calculations in a **background thread**. Only send results or notifications back to the **main thread** for UI updates. |
| **Feed Caching (Local or Network)** | Load and write cache data in a **worker thread** (`Dispatchers.IO`), keeping only UI binding on the main thread. |

---

## Optimization Strategy per PPoF

| **PPoF** | **Optimization Strategy** |
|---|---|
| **HTTP: Fetch Lost Items (Feed)** | **Pagination** with Paging 3; **select only needed columns**; enable **HTTP caching** (ETag/If-Modified-Since); **retry with exponential backoff** on transient failures; reasonable **timeouts** (e.g., connect/read 10–15s). Prefer **cache-first** (Room) + refresh-in-background. |
| **HTTP: Create Lost Item + Upload Image** | **JPEG compression** (quality 75–85) and **resize** (max 1280px longest side) before upload; run with **WorkManager** (retries, network constraints, survives app restarts); **show progress**; **fail fast** on unsupported formats; upload **image first**, then write DB record using the returned URL. |
| **HTTP: Authentication** | Run in `Dispatchers.IO`; **debounce** login/register buttons; **short timeouts**; **memoize** minimal user profile after login; **avoid redundant calls** (single source of truth in repo/VM). |
| **Local I/O: Capture/Read Photo** | Use `context.cacheDir` for temporaries; all I/O on `Dispatchers.IO`; **delete temp files** after success; **stream** where possible (avoid loading entire file into memory); validate available storage before writing. |
| **Bitmap Decoding / Usage** | Use **Coil** (or Glide) with **placeholders**, **error drawables**, `size(ViewSizeResolver)` to avoid huge bitmaps; **memory + disk cache** enabled; **no full-res loads**; prefer **RGB_565** when acceptable; avoid expensive transformations on the main thread. |
| **Rendering Scrollable Lists (RecyclerView)** | Replace `notifyDataSetChanged()` with **ListAdapter + DiffUtil**; keep bind logic **minimal**; **view recycling** correct; enable **prefetching** and `setHasFixedSize(true)` when list size is stable; avoid nested weights/overdraw; keep item layouts lightweight. |
| **Long Local Tasks (Compression, Hashing, Thumbnails)** | Move to `Dispatchers.Default/IO`; **chunk** work if possible; reuse buffers; avoid repeated allocations; consider **WorkManager** if task must survive process death; **cancel** work when leaving screen (lifecycle-aware). |
| **Context-Aware Feature (After 6 PM Inside Campus)** | **Throttle**/debounce location updates (e.g., min distance/time); compute rule off-main; **persist last state** to avoid duplicate notifications; respect **battery saver**; request **balanced accuracy** not high-accuracy GPS unless needed. |
| **Feed Caching (Local or Network)** | **Room** as single source of truth + **RemoteMediator** (Paging 3); define **TTL** (e.g., 5–10 min) or manual **pull-to-refresh**; store **thumbnails** locally; **invalidate** cache on create/update/delete events. |

---

### Quick Wins
**Coil (image loading)**
```kotlin
imageView.load(item.imageUrl) {
    crossfade(true)
    placeholder(R.drawable.placeholder)
    error(R.drawable.error)
    size(ViewSizeResolver(imageView)) // avoids loading huge bitmaps
}
```

ListAdapter + DiffUtil
```kotlin
class LostItemsAdapter : ListAdapter<LostItem, VH>(DIFF) {
    companion object {
        val DIFF = object : DiffUtil.ItemCallback<LostItem>() {
            override fun areItemsTheSame(a: LostItem, b: LostItem) = a.id == b.id
            override fun areContentsTheSame(a: LostItem, b: LostItem) = a == b
        }
    }
}
```

Coroutine context (network & I/O off-main)
```kotlin
suspend fun fetchItems(): List<LostItem> = withContext(Dispatchers.IO) {
    supabase.postgrest["lost_items"].select().decodeList<LostItem>()
}
```

JPEG resize before upload
```kotlin
suspend fun prepareForUpload(src: File): File = withContext(Dispatchers.Default) {
    // Decode bounds -> compute inSampleSize -> compress to temp file (quality ~80)
    ImageCompressor.compressToMax(src, maxPx = 1280, quality = 80)
}
```

WorkManager (retries + constraints)
```kotlin
val req = OneTimeWorkRequestBuilder<UploadPhotoWorker>()
    .setConstraints(Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()
    )
    .build()
WorkManager.getInstance(context).enqueue(req)

```

Paging 3 (avoid overfetching)
```kotlin
fun pagedFeed(): Flow<PagingData<LostItem>> =
    Pager(PagingConfig(pageSize = 20, prefetchDistance = 2)) {
        LostItemsPagingSource(supabase)
    }.flow

```

### Acceptance Targets (to Verify Improvements)

| **Metric** | **Target / Expected Behavior** |
|-------------|--------------------------------|
| **Feed loading time** | First page loads in **< 800 ms** on Wi-Fi; subsequent pages in **< 500 ms** or served from cache. |
| **Scroll performance** | **Smooth 60 fps** scrolling on lists with **100+ items** containing images (no visible jank). |
| **Item creation** | UI remains responsive during image upload; **progress bar** visible; **automatic retry** if the network drops. |
| **Memory usage** | No **OutOfMemory (OOM)** errors; minimal garbage collection pauses during scrolling. |
