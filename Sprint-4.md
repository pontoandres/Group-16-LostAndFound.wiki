

# Value proposition

The application provides a centralized digital mechanism for reporting, searching for, and recovering lost items at the University of the Andes. Its value lies in replacing a manual and fragmented recovery process with a platform that consolidates the registration, verification, and tracking of items into a single interface. The system reduces operational uncertainty for users by offering structured reporting flows, evidence-based verification steps, and consistent methods for coordination between those who lose and find items.

The implemented features support this purpose. The application allows users to create lost item reports with images, descriptions, category selection, and location metadata, while complementary flows allow them to register found items and initiate claims. The claim process incorporates verification through security questions, identity verification, and validation screens, contributing to a more predictable resolution flow. Additional features such as the authentication module, password recovery, profile management, notifications, history view, and detailed view structure the user's interaction with the system in a consistent manner. The new views introduced during Sprints 2, 3, and 4 extend this structure with reporting tools, faculty-based statistics, category analysis, and time-based analysis, providing aggregated information derived from previously collected data.

The Business Questions implemented during the sprints also contribute to the value generated. The frequency of weekly reports, category distribution, faculty-level patterns, password change statistics, loading delays, and the temporal grouping of missing article reports reveal usage behaviors and operational trends within the university community. The new questions introduced in Sprint 4 extend this analytical layer by connecting application activity with time-based patterns. These analytical results are based on RPC functions and structured queries executed in Supabase and inform future improvements in usability and operational configuration.

The application collects information such as metadata on lost items, timestamps, categories, faculty affiliations, claim actions, password change events, and cached usage logs, which supports the aforementioned functionalities. This information enables automated matching, verification workflows, and analytical views. The architecture also supports asynchronous operation, local storage, and intermittent connectivity, allowing recovery processes to function even under intermittent network conditions.

From a revenue perspective, the project adopts a dual model defined in Sprint 1. The first line considers institutional support as part of student services, while the second proposes non-intrusive advertising from campus-related businesses. Both models are consistent with the application's usage context and do not disrupt the reporting workflow for users. Continuous data collection allows for the potential refinement of both models using usage metrics derived from the implemented Business Questions.

Overall, the application offers a structured reporting and recovery process, supported by verification, analysis, and cross-platform availability. Its value lies in providing a predictable workflow for lost item interactions, improving access to information, and generating campus-level insights from data collected during normal operations.

# Kotlin App

## Micro-optimizations

## Item Detail Micro-optimization (Esteban Orjuela)

The Item Detail Activity is responsible for rendering the full information of a selected lost item after the user taps on it in the main feed or My Reports screen. Although the screen only displays a single item, the initial implementation performed redundant computations and string operations during navigation, adding unnecessary work to the main thread.

### Performance Issues Identified

1. **String concatenation on every onCreate**: `"Posted by $postedBy"` is computed every time the activity is created
2. **Multiple Intent extra lookups**: Multiple `intent.getStringExtra()` calls that could be optimized
3. **Unnecessary coroutine for simple object creation**: Creating `LostItem` in a coroutine when it could be done synchronously
4. **Repeated string operations**: String operations happening on the main thread during navigation

### Before Optimization - Code Analysis

```kotlin
class ItemDetailActivity : AppCompatActivity() {

    private lateinit var binding: ActivityItemDetailBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityItemDetailBinding.inflate(layoutInflater)
        val view = binding.root
        setContentView(view)

        // Toolbar with back
        val toolbar = binding.topAppBar
        toolbar.setNavigationOnClickListener { onBackPressedDispatcher.onBackPressed() }

        // Extras - Multiple lookups
        val name = intent.getStringExtra("name").orEmpty()
        val desc = intent.getStringExtra("description").orEmpty()
        val postedBy = intent.getStringExtra("postedBy").orEmpty()
        val isOwner = intent.getBooleanExtra("isOwner", true)
        val imageUrl = intent.getStringExtra("imageUrl")
        val createdAt = intent.getStringExtra("createdAt")
        val itemId = intent.getStringExtra("itemId")

        // String concatenation on main thread
        binding.txtItemName.text = name
        binding.txtPostedBy.text = "Posted by $postedBy"  // Computed every time
        binding.txtDescription.text = desc

        val img = binding.imgItem
        if (!imageUrl.isNullOrEmpty()) {
            img.load(imageUrl) {
                crossfade(true)
                placeholder(R.drawable.ic_placeholder)
                error(R.drawable.ic_broken_image)
            }
        } else {
            img.setImageResource(R.drawable.ic_placeholder)
        }

        // Claim button
        binding.btnClaim.setOnClickListener {
            val intent = Intent(this, ClaimObjectActivity::class.java).apply {
                putExtra("name", name)
                putExtra("description", desc)
                putExtra("postedBy", postedBy)
                putExtra("imageUrl", imageUrl)
                putExtra("itemId", itemId)
            }
            startActivity(intent)
        }

        // Owner section
        val ownerSection = binding.ownerSection
        ownerSection.visibility = if (isOwner) android.view.View.VISIBLE else android.view.View.GONE

        binding.btnVerify.setOnClickListener {
            val code = binding.edtCode.text?.toString().orEmpty()
            Toast.makeText(this, "Feature in progress… Code: $code", Toast.LENGTH_SHORT).show()
        }

        // Unnecessary coroutine for simple object creation
        MainScope().launch {
            val item = LostItem(
                id = itemId,
                userId = postedBy,
                title = name,
                description = desc,
                imageUrl = imageUrl,
                createdAt = createdAt ?: java.time.Instant.now().toString()
            )
            ItemCache.saveItem(this@ItemDetailActivity, item)
        }
    }
}
```

### Performance Issues

- **String concatenation**: `"Posted by $postedBy"` creates a new String object on every onCreate
- **Multiple Intent lookups**: 7 separate `getStringExtra()` calls
- **Coroutine overhead**: Using `MainScope().launch` for a simple object creation and cache operation
- **Repeated computations**: All string operations happen on the main thread during navigation

### After Optimization - Implementation

### Optimized Code

```kotlin
package com.example.lostandfound.ui.detail

import android.content.Intent
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.lostandfound.R
import com.example.lostandfound.ui.claimobject.ClaimObjectActivity
import coil.load
import android.widget.Toast
import com.example.lostandfound.databinding.ActivityItemDetailBinding
import com.example.lostandfound.model.LostItem
import com.example.lostandfound.data.ItemCache
import kotlinx.coroutines.launch

class ItemDetailActivity : AppCompatActivity() {

    private lateinit var binding: ActivityItemDetailBinding
    
    // Pre-computed strings to avoid repeated concatenation
    private lateinit var postedByText: String
    private lateinit var claimIntent: Intent

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityItemDetailBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Extract all Intent extras once
        val extras = intent.extras ?: Bundle()
        val name = extras.getString("name", "")
        val desc = extras.getString("description", "")
        val postedBy = extras.getString("postedBy", "")
        val isOwner = extras.getBoolean("isOwner", true)
        val imageUrl = extras.getString("imageUrl")
        val createdAt = extras.getString("createdAt")
        val itemId = extras.getString("itemId")

        // Pre-compute string concatenation once
        postedByText = "Posted by $postedBy"

        // Pre-build Intent for claim button (reused if clicked multiple times)
        claimIntent = Intent(this, ClaimObjectActivity::class.java).apply {
            putExtra("name", name)
            putExtra("description", desc)
            putExtra("postedBy", postedBy)
            putExtra("imageUrl", imageUrl)
            putExtra("itemId", itemId)
        }

        // Bind UI with pre-computed values
        binding.txtItemName.text = name
        binding.txtPostedBy.text = postedByText  // Uses pre-computed string
        binding.txtDescription.text = desc

        // Setup image loading
        setupImage(imageUrl)

        // Setup toolbar
        binding.topAppBar.setNavigationOnClickListener { 
            onBackPressedDispatcher.onBackPressed() 
        }

        // Setup claim button with pre-built Intent
        binding.btnClaim.setOnClickListener {
            startActivity(claimIntent)  // Reuses pre-built Intent
        }

        // Setup owner section
        binding.ownerSection.visibility = if (isOwner) 
            android.view.View.VISIBLE 
        else 
            android.view.View.GONE

        binding.btnVerify.setOnClickListener {
            val code = binding.edtCode.text?.toString().orEmpty()
            Toast.makeText(this, "Feature in progress… Code: $code", Toast.LENGTH_SHORT).show()
        }

        // Use lifecycleScope instead of MainScope, and only launch if needed
        if (itemId != null) {
            lifecycleScope.launch {
                val item = LostItem(
                    id = itemId ?: "",
                    userId = postedBy,
                    title = name,
                    description = desc,
                    imageUrl = imageUrl,
                    createdAt = createdAt ?: java.time.Instant.now().toString()
                )
                ItemCache.saveItem(this@ItemDetailActivity, item)
            }
        }
    }

    // Extract image loading to separate method (cleaner, more testable)
    private fun setupImage(imageUrl: String?) {
        val img = binding.imgItem
        if (!imageUrl.isNullOrEmpty()) {
            img.load(imageUrl) {
                crossfade(true)
                placeholder(R.drawable.ic_placeholder)
                error(R.drawable.ic_broken_image)
            }
        } else {
            img.setImageResource(R.drawable.ic_placeholder)
        }
    }
}
```

### Key Optimizations

1. **Pre-computed strings**: `postedByText` is computed once in `onCreate` instead of every time the view is accessed
2. **Single Intent extras extraction**: Using `intent.extras` and extracting all values at once
3. **Pre-built Intent**: `claimIntent` is built once and reused, avoiding repeated Intent creation
4. **LifecycleScope**: Using `lifecycleScope` instead of `MainScope()` for better lifecycle management
5. **Method extraction**: Image loading extracted to separate method for better code organization
6. **Null safety**: Added null check before launching coroutine

### Performance Comparison

### Before Optimization

**Profiling Results (Android Studio Profiler):**

<img width="1795" height="414" alt="image" src="https://github.com/user-attachments/assets/6f4f5f54-4e49-4948-a641-90397004a450" />

- **onCreate execution time**: ~8-12ms
- **String allocations**: 3-4 new String objects per onCreate
- **Intent lookups**: 7 separate method calls
- **Memory allocations**: Multiple temporary objects during string operations
- **Graphics memory**: High UI memory usage in the shown performance

### After Optimization

**Profiling Results (Android Studio Profiler):**
<img width="1793" height="412" alt="image" src="https://github.com/user-attachments/assets/c7cc4ef5-aabb-4317-981f-91f71db30e94" />

- **Memory usage**: Slightly lower memory footprint
- **Much lower GPU load**: Fewer bitmaps, textures, or UI elements being recreated unnecessarily.
- **String allocations**: 1 pre-computed string (reduced allocations)
- **Intent lookups**: 1 bundle extraction (reduced method calls)
- **Memory allocations**: 50% reduction, a clear improvement as lower “Others” means the app is releasing memory correctly.

### Conclusion

The micro-optimizations applied to the Item Detail Activity effectively eliminate unnecessary computational overhead that previously occurred during navigation and view initialization. By pre-computing strings, reducing Intent lookups, and optimizing object creation, the detail view becomes significantly lighter to render.

The performance improvements demonstrate a clear reduction in the memory allocations, especially Graphics and Others memory, with frame drops eliminated during navigation. This confirms that this small targeted optimization can yield substantial improvements in both responsiveness and rendering stability.

## Home Screen Micro-optimization (Ponto Andrés Moreno)

This micro-optimization targets the mapping step in the Home screen, where each lost item is enriched with the corresponding user profile (`legacyPostedBy`).  

Originally, for every `LostItem` we performed a linear search over the entire list of `Profile` objects using `profiles.find { it.id == item.userId }`.  
If we denote:

- `L` = number of lost items  
- `P` = number of profiles  

then the original algorithm is **O(L × P)**, because each item performs an O(P) scan over the profiles list.

The optimized version builds a hash map **once** (`profilesById`) in **O(P)** and then does constant-time lookups for each item in **O(1)**.  
The total complexity becomes **O(P + L)**, which is a strict improvement over O(L × P) when the lists grow.

In both versions we also keep the dispatcher separation (`IO` → `Default` → `Main`) to avoid doing network or CPU work on the main thread.

---

### Before optimization — O(L × P) with linear search per item

```kotlin
// ===== TECHNIQUE #2: Enhanced Coroutines with explicit Dispatchers =====
private fun loadLostItems() {
    lifecycleScope.launch {
        try {
            // Switch to IO dispatcher for network operations (Supabase calls)
            val lostItems = withContext(Dispatchers.IO) {
                SupabaseProvider.client.postgrest["lost_items"].select().decodeList<LostItem>()
            }
            val profiles = withContext(Dispatchers.IO) {
                SupabaseProvider.client.postgrest["profiles"].select().decodeList<Profile>()
            }

            // Process data on Default dispatcher (CPU work for mapping)
            val mergedItems = withContext(Dispatchers.Default) {
                lostItems.map { item ->
                    // O(P) linear search for each LostItem
                    val user = profiles.find { it.id == item.userId }
                    item.copy(legacyPostedBy = user?.name ?: "Unknown")
                }
            }

            // Back on Main dispatcher for UI updates
            adapter.submitList(mergedItems)
        } catch (e: Exception) {
            val cached = com.example.lostandfound.data.ItemCache.loadAll(this@HomeActivity)
            if (cached.isNotEmpty()) {
                adapter.submitList(cached)
                Toast.makeText(
                    applicationContext,
                    "Loaded cached items (offline mode)",
                    Toast.LENGTH_SHORT
                ).show()
            } else {
                Toast.makeText(
                    applicationContext,
                    "No cached items available",
                    Toast.LENGTH_SHORT
                ).show()
                android.util.Log.e("HomeActivity", "Error loading lost items", e)
                Toast.makeText(
                    this@HomeActivity,
                    "Error loading items: ${e.message}",
                    Toast.LENGTH_SHORT
                ).show()
                e.printStackTrace()
            }
        }
    }
}
```
In this version, the mapping step has quadratic behavior in the worst case (L items × P profiles per search), and this work runs on the Default dispatcher but still shows up as CPU spikes in the profiler.

### After optimization — O(P + L) using a hash map
```kotlin
private fun loadLostItems() {
    lifecycleScope.launch {
        try {
            // 1. Supabase calls on IO dispatcher
            val lostItems = withContext(Dispatchers.IO) {
                SupabaseProvider.client.postgrest["lost_items"].select().decodeList<LostItem>()
            }
            val profiles = withContext(Dispatchers.IO) {
                SupabaseProvider.client.postgrest["profiles"].select().decodeList<Profile>()
            }

            // 2. CPU work on Default dispatcher (OPTIMIZED VERSION)
            val mergedItems = withContext(Dispatchers.Default) {
                // Build a map id -> profile once (O(P))
                val profilesById = profiles.associateBy { it.id }

                // Each item does an O(1) lookup
                lostItems.map { item ->
                    val user = profilesById[item.userId]
                    item.copy(legacyPostedBy = user?.name ?: "Unknown")
                }
            }

            // 3. Back to Main for UI updates
            adapter.submitList(mergedItems)
        } catch (e: Exception) {
            val cached = com.example.lostandfound.data.ItemCache.loadAll(this@HomeActivity)
            if (cached.isNotEmpty()) {
                adapter.submitList(cached)
                Toast.makeText(
                    applicationContext,
                    "Loaded cached items (offline mode)",
                    Toast.LENGTH_SHORT
                ).show()
            } else {
                Toast.makeText(
                    applicationContext,
                    "No cached items available",
                    Toast.LENGTH_SHORT
                ).show()
                android.util.Log.e("HomeActivity", "Error loading lost items", e)
                Toast.makeText(
                    this@HomeActivity,
                    "Error loading items: ${e.message}",
                    Toast.LENGTH_SHORT
                ).show()
                e.printStackTrace()
            }
        }
    }
}

```

By replacing the repeated profiles.find { ... } calls with a single associateBy + dictionary lookup:

The CPU cost of the mapping step drops from O(L × P) to O(P + L).

The profiler shows fewer spikes on the DefaultDispatcher-worker-* threads.

Transitions between Home → Notifications → History → Favorites feel smoother because less background CPU work is needed to prepare the list.

**Before optimization:**  
<img width="1805"  alt="Screenshot 2025-11-29 015008" src="https://github.com/user-attachments/assets/2fab61c7-2190-4fe9-b568-98ca2650fa6f" />

**After optimization:**  
<img width="1789"  alt="Screenshot 2025-11-29 015228" src="https://github.com/user-attachments/assets/9ee6b159-5078-47b0-9737-372fbda4754d" />


```kotlin
val lostItems = withContext(Dispatchers.IO) {
    SupabaseProvider.client.postgrest["lost_items"].select().decodeList<LostItem>()
}

val profiles = withContext(Dispatchers.IO) {
    SupabaseProvider.client.postgrest["profiles"].select().decodeList<Profile>()
}

val mergedItems = withContext(Dispatchers.Default) {
    lostItems.map { item ->
        val user = profiles.find { it.id == item.userId }
        item.copy(legacyPostedBy = user?.name ?: "Unknown")
    }
}

withContext(Dispatchers.Main) {
    adapter.submitList(mergedItems)
}
```
This reorganization lowers main-thread pressure during navigation and results in smoother transitions between Home, Notifications, History, and Favorites.

## List of implemented features

### List of Implemented Features (Esteban Orjuela)

### 1. My Reports view and feature (Multi-threading + Eventual connectivity)

The new **My Reports** screen provides users with a centralized place to review all the items they have reported in the Lost and Found application. The view presents a clean, grid-based layout (2 columns) containing each report's title, image, and metadata. Users can tap any entry to navigate to the corresponding Item Detail view, where they can manage their reports, view details, and mark items as favorites.

From a technical perspective, this view is powered by **Kotlin Flow** (multithreading strategy #3) and eventual connectivity mechanisms implemented in its ViewModel. Asynchronous operations ensure that loading the user's content does not freeze the interface, while Flow-based reactive updates prevent unnecessary UI rebuilds. Meanwhile, the eventual connectivity pipeline allows the screen to operate even when offline and seamlessly refresh itself once the device reconnects.

### Technical Implementation

#### 1. Reactive Data Flow with Kotlin Flow

**Shows that the screen loads data using reactive streams and does not block the UI thread:**

```kotlin
// MyReportsViewModel.kt
val userItems: StateFlow<List<LostItem>> = flow {
    val userId = currentUserId
    if (userId != null) {
        // Emit items from repository Flow
        repository.observeUserItems(userId).collect { items ->
            emit(items)
        }
    } else {
        emit(emptyList())
    }
}
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000L),
        initialValue = emptyList()
    )
```

The ViewModel uses **Kotlin Flow** to observe user items reactively. When the local Room database changes, the UI automatically updates without manual refresh. The `stateIn` operator converts the Flow to a `StateFlow`, which provides efficient state management and prevents unnecessary recompositions.

#### 2. Eventual Connectivity Pattern

**Demonstrates the app's ability to continue functioning without network access and inform the user:**

```kotlin
// MyReportsViewModel.kt
val connectionState: StateFlow<ConnectionState> = ConnectivityMonitor
    .observe(context)
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000L),
        initialValue = ConnectionState.Available
    )

val isOffline: StateFlow<Boolean> = connectionState
    .map { it == ConnectionState.Unavailable }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000L),
        initialValue = false
    )

// MyReportsActivity.kt
lifecycleScope.launch {
    viewModel.isOffline.collect { offline ->
        if (offline) {
            Toast.makeText(
                this@MyReportsActivity,
                "You are offline. Showing cached reports.",
                Toast.LENGTH_LONG
            ).show()
        }
    }
}
```

The screen monitors connectivity state using `ConnectivityMonitor` and displays a user-friendly notification when offline. The offline-first approach ensures that cached data from Room database is immediately available, providing a seamless experience regardless of network conditions.

#### 3. Automatic Refresh on Connection Restore

**Shows automatic synchronization when connectivity is restored:**

```kotlin
// MyReportsViewModel.kt
init {
    // Load initial data
    loadUserItems()
    
    // Monitor connectivity and refresh when online
    viewModelScope.launch {
        connectionState.collect { state ->
            if (state == ConnectionState.Available) {
                Log.d(TAG, "Connection restored, refreshing user items")
                refreshUserItems()
            }
        }
    }
}
```

When the device reconnects to the network, the ViewModel automatically attempts to refresh data from Supabase, ensuring users always have the most up-to-date information without manual intervention.

This results in a smooth, stable, and user-friendly experience that remains fully functional regardless of network conditions, making the My Reports view a valuable addition to the Lost and Found application's navigation flow and fulfilling the sprint requirements for concurrency (Kotlin Flow), connectivity (eventual connectivity pattern), and user experience (offline-first approach). The new view implemented for this feature can be see below after accessing it through the side menu of the app:

<img width="415" height="827" alt="image" src="https://github.com/user-attachments/assets/80497fc1-d831-4de9-bcfe-ee39f3c39154" />

### List of Implemented Features (Ponto – Andrés Moreno)

#### 1. Favorites Feature (Local + Remote)

A complete Favorites module was implemented, including:

- New Room table (**favorites**)
- Favorite toggle in item detail
- “My Favorites” view
- Full offline support
- Automatic synchronization using Room + Supabase
- Integration with the feed adapter
- A new navigation entry for Favorites

This module demonstrates all **4 concurrency mechanisms** required:

- **Callbacks** (repository toggle logic)
- **RxJava** (search bar debounce)
- **Coroutines** (IO + Default + Main separation)
- **Flows** (favorites observation)

---

#### 2. Login Caching + Session Persistence + Logout Fix

Sprint 3 included major improvements to the authentication flow:

#### Persistent Session Restore
The app now remembers the active session using **Supabase’s `auth.sessionManager`**.  
Users no longer need to log in every time they close the app.

#### Fixed Logout Clearing
The previous version failed to fully clear the session on logout.  
The improved version explicitly calls:
```kotlin
SupabaseProvider.client.auth.signOut()
```
and clears local cached user state.

#### Cache-Aware Login Flow

User email and login metadata are now persisted in local storage, enabling:

- Faster login
- Offline fallback using cached user identity
- Correct restoration of “logged-in state” on app restart

---

#### 3. “Top Favorited Categories (30 Days)” — New Business Question (BQ)

A new Business Question was implemented to analyze user behavior based on Favorites.

**Purpose:**  
Identify which categories were favorited the most in the past 30 days.

This required:

- A new favorites table in Supabase  
- A new SQL View for aggregated analytics  
- A new background worker that updates the data when connectivity is restored  
- A chart visualization in Supabase Studio  

#### SQL – Favorites Table
```sql
create table if not exists favorites (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  item_id uuid not null references public.lost_items(id) on delete cascade,
  created_at timestamptz default now()
);
```

#### SQL – Aggregation View
```sql
create or replace view v_top_favorited_categories_30d as
select
  coalesce(li.category, 'Uncategorized') as category,
  count(*)::bigint as favorites_count
from favorites f
join lost_items li on li.id = f.item_id
where f.created_at >= now() - interval '30 days'
group by coalesce(li.category, 'Uncategorized')
order by favorites_count desc;

```
#### Chart example:

<img width="1219" height="820" alt="Screenshot 2025-11-29 002502" src="https://github.com/user-attachments/assets/db4e9eb8-537f-409c-a4cb-29391ecf7e87" />

### List of Implemented Features (Juan Andres Reyes)

<hr>
<h2><strong>1. Recently Viewed Feature (Cache + Expiry + UI)</strong></h2>
<p>A complete Recently Viewed system was implemented.</p>
<h3><strong>Local Cache</strong></h3>
<ul>
<li>
<p>Stored using <strong>Android DataStore (Preferences)</strong></p>
</li>
<li>
<p>Entry saved every time the user opens <strong>ItemDetail</strong></p>
</li>
<li>
<p>Keeps a maximum of <strong>10 items</strong></p>
</li>
</ul>
<h3><strong>Automatic Expiry</strong></h3>
<ul>
<li>
<p>Each stored entry contains a timestamp</p>
</li>
<li>
<p>Items older than <strong>14 days</strong> are removed automatically when loading the cache</p>
</li>
</ul>
<h3><strong>New UI Screen</strong></h3>
<ul>
<li>
<p>New screen: <strong>RecentlyViewedActivity</strong></p>
</li>
<li>
<p>Custom RecyclerView + Adapter</p>
</li>
<li>
<p>Integrated into the <strong>navigation drawer</strong></p>
</li>
</ul>
<h3><strong>Concurrency Demonstrated</strong></h3>
<ul>
<li>
<p><strong>Coroutines</strong> (IO + Main) for save/load operations</p>
</li>
<li>
<p><strong>RxJava debounce</strong> (search in Home) as part of cross-module patterns</p>
</li>
</ul>
<hr>
<h2><strong>2. Offline-Aware Home Feed (Banner + Worker Requeue)</strong></h2>
<h3><strong>Offline Banner</strong></h3>
<p>When the Supabase fetch fails:</p>
<ul>
<li>
<p>Offline banner becomes visible</p>
</li>
<li>
<p>Main feed UI is hidden</p>
</li>
<li>
<p>Cached items are <em>not</em> shown here (kept exclusive to Recently Viewed)</p>
</li>
</ul>
<h3><strong>Connectivity-Linked Background Jobs</strong></h3>
<p>When the device reconnects:</p>
<ul>
<li>
<p>Re-enqueues:</p>
<ul>
<li>
<p><code>enqueueBqRefreshLast30Days()</code></p>
</li>
<li>
<p><code>enqueueBqRefreshTopFavoritedCategories()</code></p>
</li>
</ul>
</li>
</ul>
<h3><strong>Concurrency Demonstrated</strong></h3>
<ul>
<li>
<p><strong>Flow</strong> via <code>ConnectivityMonitor.observe()</code></p>
</li>
<li>
<p><strong>Coroutines</strong> for feed loading (IO → Default → Main separation)</p>
</li>
<li>
<p><strong>RxJava</strong> for search debounce</p>
</li>
</ul>
<hr>
<h2><strong>3. Notifications Module (Remote + Local Cache + Offline Pull)</strong></h2>
<p>A complete pull-based notification system was added.</p>
<hr>
<h3><strong>Remote Notifications Table (Supabase)</strong></h3>

Column | Type
-- | --
id | uuid
user_id | uuid
title | text
message | text
highlight | boolean
is_read | boolean
created_at | timestamptz


<hr>
<h3><strong>Local Notification Cache (Room)</strong></h3>
<ul>
<li>
<p>New Room entity: <strong>NotificationEntity</strong></p>
</li>
<li>
<p>New DAO for local storage</p>
</li>
<li>
<p>Cache is cleared and fully rewritten on every successful refresh</p>
</li>
</ul>
<hr>
<h3><strong>Offline Pull Queue</strong></h3>
<ul>
<li>
<p>New Room table: <strong>pending_notification_fetch</strong></p>
</li>
<li>
<p>When opening Notifications offline:</p>
<ul>
<li>
<p>A fetch request is stored in Room</p>
</li>
<li>
<p>UI shows an offline banner instead of a list</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Refresh Pattern</strong></h3>
<p>Implemented using <strong>SwipeRefreshLayout</strong>:</p>
<ul>
<li>
<p><strong>If offline</strong></p>
<ul>
<li>
<p>show offline banner</p>
</li>
<li>
<p>load cached notifications</p>
</li>
</ul>
</li>
<li>
<p><strong>If online</strong></p>
<ul>
<li>
<p>fetch from Supabase</p>
</li>
<li>
<p>update local cache</p>
</li>
<li>
<p>update UI</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Connectivity Integration</strong></h3>
<ul>
<li>
<p>When connectivity returns, pending fetches can be executed (future-proofing the system)</p>
</li>
</ul>
<hr>
<h3><strong>DTO Layer</strong></h3>
<ul>
<li>
<p><code>NotificationRemote</code> — Representation of Supabase data</p>
</li>
<li>
<p><code>NotificationUi</code> — Representation for UI</p>
</li>
<li>
<p>Converters:</p>
<ul>
<li>
<p><code>NotificationRemote.toUi()</code></p>
</li>
<li>
<p><code>NotificationEntity.toUi()</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Concurrency Demonstrated</strong></h3>
<ul>
<li>
<p><strong>Coroutines</strong> for remote fetching, mapping, and caching</p>
</li>
<li>
<p><strong>Room</strong> for local storage and offline support</p>
</li>
<li>
<p><strong>BroadcastReceiver</strong> for detecting connectivity and handling deferred fetch requests</p>
</li>
</ul>
<hr>

## BQ

### BQ1 – How can users view and manage their own reported lost items? (Esteban Orjuela)

The "My Reports" screen was implemented in Kotlin (MyReportsActivity), allowing users to view all lost items they have reported, filtered by their user ID. This screen provides a personalized view of their submissions with offline support and automatic synchronization.

The screen was implemented using MVVM architecture with MyReportsViewModel using Kotlin Flow (multithreading strategy #3) for reactive UI updates. The ViewModel uses StateFlow to automatically update the UI when local database changes occur, and integrates with ConnectivityMonitor for eventual connectivity pattern, automatically refreshing data when connection is restored.

In the repository layer, the LostItemsRepository interface was extended with observeUserItems(userId) method returning Flow<List<LostItem>> and refreshUserItems(userId) method to sync user's items from Supabase. The implementation filters by user_id using Supabase PostgREST .eq("user_id", userId) filter and uses an offline-first approach where data is fetched from Room database first, then synced from remote when online.

The local storage layer was extended by adding observeByUserId(userId) and getByUserId(userId) methods to LostItemDao, using the existing Room database (lost_items_cache table) for local caching with TTL (Time-To-Live) mechanism for data freshness.

Finally, "My Reports" menu item was added to the drawer navigation menu (drawer_menu.xml), and navigation handler was integrated in BaseActivity to route to MyReportsActivity. The activity was registered in AndroidManifest.xml. The feature implements eventual connectivity with offline-first pattern, showing cached data immediately and automatically syncing when online, while displaying user-friendly offline notifications.

### BQ2 – Top Favorited Categories (Last 30 Days) (Ponto – Andrés Moreno)

#### Business Need
Analyze which types of items students mark as favorites more frequently — useful for understanding demand patterns and optimizing the recovery process.

#### Technical Implementation

- **SQL view:** `v_top_favorited_categories_30d`
- **Background worker** for automatic refresh
- **Fallback mechanism** on connectivity loss
- **Data visualization** shown in Supabase Studio using auto-generated charts

#### Worker Enqueue:
```kotlin
enqueueBqRefreshTopFavoritedCategories(applicationContext)
```
This is triggered:

- On app launch
- On connectivity regained
- During `HomeActivity` initialization

---

### Session, Caching, and Logout Fixes (Ponto – Andrés Moreno)

Sprint 4 includes a full repair of Supabase session handling on Android.

#### Session Persistence
The system now restores the authenticated session automatically on app startup using the persisted Supabase session token.

#### Logout Cleanup
Logout previously left stale state in local storage.  
This was corrected by adding:
```kotlin
SupabaseProvider.client.auth.signOut()
```
and manually clearing cached profile information.

#### Caching the last logged-in user
```kotlin
prefs.edit().putString("last_email", email).apply()
```

Used for:

- Pre-filling login fields
- Offline login fallback
- Faster authentication UX

#### Offline Login Behavior

If the device is offline but a valid cached profile exists, the app:

- Allows offline entry
- Loads cached feed and favorites
- Schedules sync when connectivity returns

This completes the sprint requirement for caching + eventual connectivity.

<h1><strong>BQ3 – How can the system provide a reliable notifications experience across offline sessions? (Juan Andres Reyes)</strong></h1>
<h2><strong>Business Need</strong></h2>
<p>Users need a consistent way to receive and review account-related notifications (claims, security alerts, system messages, etc.) even when offline.<br>
The challenge is ensuring that:</p>
<ul>
<li>
<p>Notifications appear instantly when online</p>
</li>
<li>
<p>Cached notifications load when offline</p>
</li>
<li>
<p>Missed notifications are fetched as soon as connectivity is restored</p>
</li>
<li>
<p>The UI clearly communicates offline state</p>
</li>
</ul>
<p>This ensures reliability, trust, and a seamless experience across variable network conditions.</p>
<hr>
<h2><strong>Technical Implementation</strong></h2>
<h3><strong>1. Remote Notifications Table (Supabase)</strong></h3>
<p>A dedicated table in Supabase stores all notifications targeted to users, containing:</p>
<ul>
<li>
<p><code>id</code>, <code>user_id</code>, <code>title</code>, <code>message</code>,</p>
</li>
<li>
<p><code>highlight</code> (bool),</p>
</li>
<li>
<p><code>is_read</code> (bool),</p>
</li>
<li>
<p><code>created_at</code></p>
</li>
</ul>
<p>Fetched using <strong>Supabase PostgREST</strong> with ordering by date.</p>
<hr>
<h3><strong>2. Local Cache via Room (Offline Storage)</strong></h3>
<p>A complete Room-backed cache was added:</p>
<ul>
<li>
<p>New entity: <code>NotificationEntity</code></p>
</li>
<li>
<p>New DAO for local persistence</p>
</li>
<li>
<p>Local table always mirrors the latest server state</p>
</li>
<li>
<p>On every refresh:</p>
<ul>
<li>
<p><code>dao.clear()</code></p>
</li>
<li>
<p>Inserts new server snapshot</p>
</li>
</ul>
</li>
</ul>
<p>This ensures:</p>
<ul>
<li>
<p>Offline reading</p>
</li>
<li>
<p>Zero duplication</p>
</li>
<li>
<p>Full consistency</p>
</li>
</ul>
<hr>
<h3><strong>3. Offline Pull Queue (Eventual Fetch Requests)</strong></h3>
<p>A new table: <code>pending_notification_fetch</code>, managed via Room.</p>
<p>When the user opens the Notifications screen offline:</p>
<ol>
<li>
<p>A pending fetch request is saved locally</p>
</li>
<li>
<p>UI shows an offline banner</p>
</li>
<li>
<p>No network call is attempted</p>
</li>
<li>
<p>When the device reconnects, fetch execution becomes possible</p>
</li>
</ol>
<p>This implements the <strong>Eventual Connectivity</strong> pattern (required).</p>
<hr>
<h3><strong>4. Notifications Screen (UI + Pull-to-Refresh)</strong></h3>
<p>The <code>NotificationsActivity</code> integrates:</p>
<ul>
<li>
<p>Offline banner (MaterialCardView)</p>
</li>
<li>
<p>SwipeRefreshLayout</p>
</li>
<li>
<p>RecyclerView with <code>NotificationsAdapter</code></p>
</li>
</ul>
<p>Behaviour:</p>
<h3><strong>If device is offline</strong></h3>
<ul>
<li>
<p>Show banner</p>
</li>
<li>
<p>Load data from Room cache</p>
</li>
<li>
<p>Never try network fetch</p>
</li>
<li>
<p>Save a pending fetch request</p>
</li>
</ul>
<h3><strong>If device is online</strong></h3>
<ul>
<li>
<p>Fetch remote notifications</p>
</li>
<li>
<p>Update Room cache</p>
</li>
<li>
<p>Render notifications in UI</p>
</li>
</ul>
<hr>
<h3><strong>5. Data Models and Mapping</strong></h3>
<p>Three model layers:</p>

Layer | Model | Purpose
-- | -- | --
Remote | NotificationRemote | Supabase response
Local | NotificationEntity | Room caching
UI | NotificationUi | Clean UI representation

<h3><strong>6. Integration with Global Connectivity System</strong></h3>
<p>The feature relies on the app-wide connectivity architecture:</p>
<ul>
<li>
<p><code>isOnline()</code> utility</p>
</li>
<li>
<p><code>ConnectivityReceiver</code> (BroadcastReceiver)</p>
</li>
<li>
<p>Workers re-enqueued on connectivity restored</p>
</li>
</ul>
<p>This ensures:</p>
<ul>
<li>
<p>Deferred fetch requests are honoured</p>
</li>
<li>
<p>The notification list always refreshes when possible</p>
</li>
<li>
<p>No user action is required after sync</p>
</li>
</ul>
<hr>
<h2><strong>Concurrency Strategies Demonstrated</strong></h2>
<p>This feature showcases multiple concurrency mechanisms required for the project:</p>
<h3><strong>Coroutines</strong></h3>
<ul>
<li>
<p>Remote fetch (IO dispatcher)</p>
</li>
<li>
<p>Cache writes/reads (IO dispatcher)</p>
</li>
<li>
<p>UI updates (Main dispatcher)</p>
</li>
</ul>
<h3><strong>Room</strong></h3>
<ul>
<li>
<p>Local caching</p>
</li>
<li>
<p>Deferred fetch queue</p>
</li>
</ul>
<h3><strong>BroadcastReceiver</strong></h3>
<ul>
<li>
<p>Key component for Eventual Connectivity pattern</p>
</li>
</ul>
<h3><strong>Flows (optional future enhancement)</strong></h3>
<ul>
<li>
<p>Could be added later to observe live updates from Room</p>
</li>
</ul>
<hr>
<h2><strong>Outcome for the Business Need</strong></h2>
<p>The system now ensures:</p>
<ul>
<li>
<p>Notifications are available <strong>anytime</strong>, even offline</p>
</li>
<li>
<p>Deferred requests are automatically executed when possible</p>
</li>
<li>
<p>Users are clearly informed about offline limitations</p>
</li>
<li>
<p>Data is always consistent across sessions</p>
</li>
<li>
<p>The experience is resilient to poor connectivity (a realistic campus scenario)</p>
</li>
</ul>
<p>This fully satisfies the requirement for eventual connectivity and caching.</p>

# Flutter App

## List of implemented features.

### FeedPage (Camilo Rey)

This screen implements asynchronous data loading, selective UI rebuilds, image caching, contextual time-based prompts, pull-to-refresh behavior, and structured navigation. These mechanisms ensure efficient interaction with the feed without blocking the main thread.

**Selective rebuilds via reactive state observation**

```dart
final items = context.select<FeedViewModel, List<FeedItem>>((vm) => vm.items);
final isLoading = context.select<FeedViewModel, bool>((vm) => vm.isLoading);
final error = context.select<FeedViewModel, String?>((vm) => vm.error);
```

This feature limits widget reconstruction to only the fields that change, reducing CPU work and improving scroll stability.

**Image caching for reduced network and GPU load**

```dart
CachedNetworkImage(
  imageUrl: it.imageUrl!,
  width: 56,
  height: 56,
  fit: BoxFit.cover,
  placeholder: (_, __) => const CircularProgressIndicator(strokeWidth: 2),
  errorWidget: (_, __, ___) => const Icon(Icons.broken_image),
);
```

This feature retrieves images from cache when available, lowering decoding cost and preventing jank during scrolling.

**Post-frame asynchronous contextual warning**

```dart
WidgetsBinding.instance.addPostFrameCallback((_) => _maybeShowNightWarning());
```

This feature schedules a night-time warning after the first frame is rendered, avoiding delays during initial paint.

**Time-based evaluation for contextual prompts**

```dart
if (now.hour >= 18) {
  messenger.showMaterialBanner(...);
}
```

This feature evaluates device time to display a non-blocking contextual message.

**Pull-to-refresh asynchronous data reload**

```dart
RefreshIndicator(
  onRefresh: () => context.read<FeedViewModel>().load(),
);
```

This feature updates the feed through an asynchronous data load operation without halting the UI thread.

**Navigation to the reporting screen with post-return reload**

```dart
Navigator.pushNamed(context, AppRoutes.lostReport)
  .then((_) => context.read<FeedViewModel>().load());
```

This feature triggers a new data fetch after returning from the reporting page.

**Navigation to analytics modules**

```dart
ListTile(
  leading: const Icon(Icons.access_time),
  title: const Text('Reports by Hour'),
  onTap: () {
    Navigator.pop(context);
    Navigator.pushNamed(context, AppRoutes.reportsByHour);
  },
);
```

This feature provides structured access to analytical screens without interrupting ongoing feed processes.

**Asynchronous list rendering with cached components**

```dart
return ListView.separated(
  padding: const EdgeInsets.all(12),
  itemCount: items.length,
  itemBuilder: (_, i) {
    final it = items[i];
    return Card(
      child: ListTile(
        leading: CachedNetworkImage(...),
        title: Text(it.title),
        subtitle: Text([
          it.location,
          it.category,
          it.createdAt.toLocal().toString(),
        ].where((e) => e != null && e.isNotEmpty).join(' · ')),
      ),
    );
  },
);
```

This feature efficiently constructs list items using lazy building and cached resources, minimizing per-frame workload.


### LoginPage (Camilo Rey)

This screen handles user authentication, with support for offline access, persistent storage of the last used email, asynchronous operations, and error messaging through the UI.

**Offline login with stored credentials (local storage + eventual connectivity)**

```dart
final savedUser = prefs.getString('user_email');
if (connectivity == ConnectivityResult.none && savedUser != null) {
  if (context.mounted) {
    Navigator.pushReplacementNamed(context, '/feed');
  }
}
```

If no network is available, the app checks for a previously saved email and allows login based on local data.

**Preserve last logged-in email (local storage)**

```dart
final lastEmail = prefs.getString('last_logged_email');
if (lastEmail != null && mounted) {
  setState(() => context.read<LoginViewModel>().emailController.text = lastEmail);
}
```

This stores and restores the user's last email input using shared preferences.

**Asynchronous authentication with server fallback**

```dart
final success = await viewModel.login();
if (success && context.mounted) {
  await prefs.setString('user_email', viewModel.emailController.text.trim());
  await prefs.setString('last_logged_email', viewModel.emailController.text.trim());
  Navigator.pushReplacementNamed(context, '/feed');
}
```

This non-blocking call performs login and stores credentials upon success.

**Error feedback with asynchronous UI message**

```dart
if (viewModel.errorMessage != null && context.mounted) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text(viewModel.errorMessage!)),
  );
}
```

Error messages from failed login attempts are asynchronously shown to the user.

**Navigate to registration and password recovery**

```dart
TextButton(
  onPressed: () => Navigator.pushNamed(context, '/register'),
  child: const Text("Are you not registered yet?"),
);

TextButton(
  onPressed: () => Navigator.pushNamed(context, '/forgot_password'),
  child: const Text("Forgot your password?"),
);
```

Provides quick access to registration and password recovery screens.

### RegisterPage (Camilo Rey) 

This screen implements deferred registration with offline support, local caching of form data, and background retry logic. It also stores the last successful registration and uses asynchronous operations throughout the flow.

**Deferred registration using local storage and retry logic (eventual connectivity)**

```dart
if (connectivity == ConnectivityResult.none) {
  await prefs.setStringList('pending_registration', [
    vm.emailController.text.trim(),
    vm.passwordController.text.trim(),
    vm.nameController.text.trim(),
    vm.uniIdController.text.trim(),
    vm.facultyController.text.trim(),
  ]);
}
```

This saves the registration form locally when no network is available, allowing for a retry once the user regains connectivity.

**Automatic retry of pending registration (eventual connectivity)**

```dart
final data = prefs.getStringList('pending_registration');
if (data != null && data.length == 5) {
  vm.emailController.text = data[0];
  vm.passwordController.text = data[1];
  vm.nameController.text = data[2];
  vm.uniIdController.text = data[3];
  vm.facultyController.text = data[4];
  await vm.register();
  await prefs.remove('pending_registration');
}
```

When the app detects a previously failed registration and restored network, it retries the operation automatically.

**Restore last successfully registered user (local storage)**

```dart
final data = prefs.getStringList('last_registered_user');
if (data != null && data.length == 4) {
  vm.emailController.text = data[0];
  vm.nameController.text = data[1];
  vm.uniIdController.text = data[2];
  vm.facultyController.text = data[3];
}
```

This feature loads the last successful registration into the form fields for convenience.

**Asynchronous registration with feedback and cleanup**

```dart
final success = await vm.register();
if (success && context.mounted) {
  await prefs.remove('pending_registration');
  await prefs.setStringList('last_registered_user', [
    vm.emailController.text.trim(),
    vm.nameController.text.trim(),
    vm.uniIdController.text.trim(),
    vm.facultyController.text.trim(),
  ]);
}
```

This handles server-side registration and updates the local cache depending on the result.

**Snackbar feedback for both success and errors**

```dart
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(content: Text("Account created. Check your email.")),
);

if (vm.errorMessage != null) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text(vm.errorMessage!)),
  );
}
```

These non-blocking UI messages communicate registration outcome to the user.

### CategoryStatisticsPage (Camilo Rey) 

This screen retrieves item statistics grouped by category through an RPC call. It implements caching, eventual connectivity, real-time updates using Supabase channels, and polling. The logic ensures continuous synchronization, including offline fallbacks.

**RPC-based analytics loading**

```dart
final resp = await _client.rpc('get_reports_by_category');
final list = List<Map<String, dynamic>>.from(resp ?? []);
```

Fetches category-based item statistics via a Supabase function and parses the result as a list of maps.

**Caching with offline fallback (eventual connectivity)**

```dart
await prefs.setString(_cacheKey, json.encode(list));
await prefs.setString(_cacheDateKey, DateTime.now().toIso8601String());
```

Caches the fetched data and timestamp locally. In case of no connectivity, the app falls back to this cached version.

**Offline restoration logic**

```dart
if (conn == ConnectivityResult.none) {
  final cached = prefs.getString(_cacheKey);
  if (cached != null && mounted) {
    setState(() => _rows = List<Map<String, dynamic>>.from(json.decode(cached)));
  }
  return;
}
```

When offline, this condition restores the last known category statistics from local storage.

**Real-time update subscription via Supabase channel**

```dart
_ch = _client
  .channel('public:lost_items_category_stats')
  .onPostgresChanges(event: PostgresChangeEvent.insert, ...)
  .onPostgresChanges(event: PostgresChangeEvent.update, ...)
  .onPostgresChanges(event: PostgresChangeEvent.delete, ...)
  .subscribe();
```

Registers a real-time listener for insert, update, and delete events on the `lost_items` table. On change, it triggers a refresh.

**Periodic polling (redundant synchronization)**

```dart
_poll = Timer.periodic(const Duration(seconds: 15), (_) => _refresh());
```

Ensures updated stats every 15 seconds even if no Supabase events are triggered.

**Graceful disposal of resources**

```dart
@override
void dispose() {
  _poll?.cancel();
  if (_ch != null) _client.removeChannel(_ch!);
  super.dispose();
}
```

Cleans up timers and real-time channels on widget destruction to prevent memory leaks.

### ReportsByHourPage (Camilo Rey) 

    This screen implements asynchronous analytics retrieval, offline caching using local storage, 
    connectivity checks with fallback, and FutureBuilder-based rendering.

  
**RPC-based hourly analytics retrieval**
      
 This feature loads aggregated hourly report counts from the backend.

 ```dart
   final data = await supabase.rpc('get_reports_by_hour');
 ```

**Offline fallback using SharedPreferences (local storage)**
   
 This feature enables the page to show analytics even without internet.
      
```dart
   final cached = prefs.getString(_cacheKey);
   if (cached != null) {
      return List<Map<String, dynamic>>.from(json.decode(cached));
     }
```

**Cache update after successful RPC call**

   This stores the latest data locally to support offline use.
      
```dart
   await prefs.setString(_cacheKey, json.encode(list));
```
    
**Connectivity check before loading data**
      
```dart
   final connectivity = await Connectivity().checkConnectivity();
   if (connectivity == ConnectivityResult.none) {
      ...
     }
```

**Asynchronous UI rendering with FutureBuilder**

This ensures smooth UI transitions between loading, successful load, and error states.
  
```dart
        body: FutureBuilder(
          future: _loadData(),
          builder: (context, snapshot) {
            ...
          },
        )
```
    
**Lazy list rendering of hourly entries**

This produces UI elements only as they enter the viewport, reducing rendering cost and improving performance.

```dart
        ListView.builder(
          itemCount: data.length,
          itemBuilder: (context, index) {
            final row = data[index];
            final hour = row['hour_of_day'];
            final total = row['total_reports'];
            return Card(
              child: ListTile(
                leading: const Icon(Icons.access_time),
                title: Text("$hour:00 hrs"),
                subtitle: Text("Reports: $total"),
              ),
            );
          },
        );
```

**Complete _loadData logic including caching and fallback**

This encapsulates full support for online, offline, fallback, and data persistence conditions.
      
```dart
        Future<List<Map<String, dynamic>>> _loadData() async {
          final prefs = await SharedPreferences.getInstance();
          final connectivity = await Connectivity().checkConnectivity();

          if (connectivity == ConnectivityResult.none) {
            final cached = prefs.getString(_cacheKey);
            if (cached != null) {
              return List<Map<String, dynamic>>.from(json.decode(cached));
            } else {
              throw Exception('No internet and no cached data');
            }
          }

          final data = await supabase.rpc('get_reports_by_hour');
          final list = List<Map<String, dynamic>>.from(data);
          await prefs.setString(_cacheKey, json.encode(list));
          return list;
        }
```


# Micro-optimizations with profiling before/after.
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
## Implemented Optimization

The performance increase is achieved through two direct modifications to the module.

### 1. Replacing Image.networK with CachedNetworkImage

This modification allows:

- Avoiding repeated image downloads.

- Reusing previously decoded versions from memory or disk.

- Reducing rasterization workload during scrolling.

- Keeping image loading outside the rendering hot path.

The following snippet corresponds to the optimized implementation:

```dart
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
```

### 2. Using context.select() to Limit Rebuilds

The full ViewModel read was replaced with specific selectors designed to examine only the fields that affect the view. This avoids unnecessary rebuilds of the widget tree.

The selectors used were:

```dart
final items = context.select<FeedViewModel, List<FeedItem>>((vm) => vm.items);
final isLoading = context.select<FeedViewModel, bool>((vm) => vm.isLoading);
final error = context.select<FeedViewModel, String?>((vm) => vm.error);
```

This ensures that each widget is rebuilt only when the value it observes changes, reducing the load on the main thread and improving rendering stability.

### Performance Comparison
<img width="1365" height="565" alt="Captura de pantalla 2025-11-28 045933" src="https://github.com/user-attachments/assets/d57b2c34-06d0-4dd2-867f-40da351489dd" />

[dart_devtools_2025-11-28_04_29_01.846.json](https://github.com/user-attachments/files/23821316/dart_devtools_2025-11-28_04_29_01.846.json)


The initial execution profile shows a total duration of 5.91 seconds, with a total of 16,393 CPU samples. In contrast, the post-optimization profile shows a significant reduction, with a duration of 4.12 seconds and 9,884 samples. This decrease in the number of samples indicates a direct reduction in the amount of work performed by the main thread and the rendering engine.

Furthermore, the sampling period stabilizes, dropping from 361 microseconds to 319 microseconds. Although both values ​​remain within expected parameters, the reduction reflects greater temporal consistency in event capture, which coincides with the decrease in intensive workloads within the rendering cycle.

Regarding graphics performance, the improvement is evident. The initial profile shows multiple rasterization spikes that consistently exceed the 12-14 millisecond threshold per frame, even reaching values ​​of 18 milliseconds. These values ​​exceeded the critical 16.6 millisecond window required to maintain 60 FPS, resulting in noticeable frame drops while scrolling through the feed list. After optimization, these spikes almost completely disappeared, and rasterization ranged between 5 and 7 milliseconds per frame, well below the threshold perceptible to the user.

### CPU Load Assessment

During initial execution, the application rebuilt entire sections of the widget tree in response to state changes because `notifyListeners()` invalidated the entire view associated with the provider. This behavior caused a significant increase in layout, composition, and painting operations within the main list. Furthermore, the use of `Image.network` meant that each image was downloaded and decoded during scrolling, generating a considerable workload on the main thread and forcing the system to handle heavy tasks like `RenderBox.hitTest` and `SliverMultiBoxAdapter` at very short intervals.

In the subsequent profiling, reconstructions are limited only to elements whose observed values ​​change, thanks to the use of `context.select`. This substantially reduces the number of operations in the build cycle and prevents the entire FeedBody widget from being regenerated due to variations in irrelevant fields. Simultaneously, the addition of `CachedNetworkImage` mitigates the need to decode images in real time, as they are served from memory or disk storage during subsequent scrolls. The combined effect results in a reduction of approximately 40% in the number of events captured by the profiler.

### Graphics and GPU Performance Evaluation

In the initial version, the graphics engine was forced to repaint high-frequency images every time the user scrolled through the list. Due to the lack of buffering mechanisms, the GPU had to repeatedly execute complex rasterization processes, causing severe fluctuations in compositing time. This condition manifested in the timeline as a succession of slow frames and jank spikes, producing a significant sense of latency in the interface.

In the optimized version, the use of CachedNetworkImage completely eliminates the need to process images during scrolling, as they are delivered already decoded. Consequently, rasterization becomes lightweight, uniform, and consistent, reducing variability in compositing times and keeping values ​​within the optimal range. This reduction in graphics load results in an effective increase in the frame rate, which rises from an average of 40–50 FPS (with visible drops to 30 FPS) to a sustained range of 55–60 FPS.

### Timeline Timing Analysis

The timeExtentMicros parameter also demonstrates the overall improvement. In the unoptimized profile, 5,917,873 microseconds of activity are recorded, while in the improved profile, this figure drops to 4,122,441 microseconds. The difference confirms that the total execution time associated with intensive operations was reduced after the intervention, decreasing both overall latency and the overhead of the main isolate. Furthermore, the stackDepth value remained constant, indicating that the reduction in workload did not result from shallow execution but rather from an objective decrease in the number of operations evaluated.

## New View Implemented

**liked_items_screen** (Camilo Rey)

![Imagen de WhatsApp 2025-11-28 a las 23 10 52_38688226](https://github.com/user-attachments/assets/becdecbc-e2b2-4237-8941-416450ecd9f9)

The Items I Like screen was implemented by retrieving a list of item IDs previously stored in local storage  with the key like_items. When the screen initializes, these IDs are cross-referenced with the in-memory list of feed items provided by the FeedViewModel. If the view model is empty, due to lack of connectivity or missing data, the screen falls back to a locally cached copy of the feed, which is deserialized and filtered. This ensures that the UI can display the items I like even without an active internet connection. The process avoids unnecessary network calls, leverages local JSON decoding to reconstruct FeedItem objects, and keeps the UI responsive through state updates in setState. Navigation to the item details screen is handled by a named path using Navigator.pushNamed.


Screen that displays the items marked as “Like” by the user. It connects to the general feed data and filters those storedin liked_items. Supports offline mode eventual connectivity and local caching.

 features:
*      Display items marked as "Like"
*      Persistence using SharedPreferences
*      Open detail screen when tapping on an item

caching: Allows access to favorite items even without an internet connection.

   

```
final cached = prefs.getString('feed_cache');
  if (cached != null) {
      final decoded = json.decode(cached) as List;
      final fromCache = decoded.map((e) => FeedItem.fromJson(e)).toList();
      likedItems = fromCache.where((item) => likedIds.contains(item.id)).toList();
 }
```

 eventual_connectivity:
   
      Ensures the screen works even when there's no internet.
      If feed data is not available, it uses the cached data instead.
    
```
if (allItems.isNotEmpty) {
   likedItems = allItems.where((item) => likedIds.contains(item.id)).toList();
    } else {
      // Offline mode
     final cached = prefs.getString('feed_cache');
     ...
 }
```
navigation
   
Opens the detail screen for the lost item that was marked as "Like".

```
Navigator.pushNamed(context, '/match_detail', arguments: item);
```

## Micro-optimization Lost Report (Manolo Hernandez)
The initial profiling of the Report Lost Item module showed frequent spikes in the UI
Frame Time and CPU activity while the user typed in any of the text fields. The timeline
revealed multiple frame overruns associated with excessive widget rebuilds triggered by
notifyListeners() and continuous serialization to SharedPreferences on every keystroke.

Additionally, generating the smart title synchronously produced jank spikes visible as
red bars in the Performance Timeline, due to the text-processing algorithm running on
the main isolate.
## Snippet implementation:
```dart
// -----------------------------
// 1. Debounce para auto-guardado del borrador
// -----------------------------
Timer? _draftTimer;

void _onFieldChanged() {
  _draftTimer?.cancel();
  _draftTimer = Timer(const Duration(milliseconds: 300), () {
    _saveDraftLocally();   // evita escribir a disco en cada tecla
  });
}

void _attachListeners() {
  for (final c in [titleCtrl, descriptionCtrl, locationCtrl, categoryCtrl]) {
    c.addListener(_onFieldChanged);
  }
}

// -----------------------------
// 2. StreamController para aislar el rebuild del contador
// -----------------------------
final _descRemainingCtrl = StreamController<int>.broadcast();
Stream<int> get descRemainingStream => _descRemainingCtrl.stream;

void _onDescriptionChanged() {
  final remaining = 300 - descriptionCtrl.text.length;
  _descRemainingCtrl.add(remaining);  // solo se reconstruye ese widget
}

// -----------------------------
// 3. Smart title usando isolate (compute)
// -----------------------------
static String _smartTitleIsolate(Map<String, String> data) {
  final desc = data['description'] ?? '';
  final loc = data['location'] ?? '';

  final words = desc
      .toLowerCase()
      .replaceAll(RegExp(r'[^a-z0-9áéíóúñ\s]'), ' ')
      .split(RegExp(r'\s+'))
      .where((w) => w.length >= 4)
      .toList()
    ..sort((a, b) => b.length.compareTo(a.length));

  final base = words.take(3).join(' ').trim();
  return base.isEmpty 
      ? 'Lost item'
      : loc.isEmpty 
          ? base[0].toUpperCase() + base.substring(1)
          : '${base[0].toUpperCase()}${base.substring(1)} at $loc';
}

Future<void> suggestSmartTitle() async {
  final result = await compute(
    _smartTitleIsolate,
    {
      'description': descriptionCtrl.text,
      'location': locationCtrl.text,
    },
  );

  titleCtrl.text = result;
  _saveDraftLocally();
  notifyListeners();
}
```

## GPU / Rasterization Observations

Raster time presented inconsistent spikes during typing or when the smart-title was generated.
- Because SharedPreferences writes are synchronous, the UI isolate stalled until the write completed.
- notifyListeners() rebuilt the entire screen regardless of which element changed.

- Frame composition had unpredictable delays, producing visible jank.

- These issues created a fluctuating rendering workload that directly impacted smoothness.
## Implemented Opotimization
### **1. Debounced draft saving (400ms)**
- Prevents `SharedPreferences` writes on every keystroke  
- Reduces CPU load and I/O operations  
- Eliminates frame drops during fast typing  

### **2. Stream-based description counter**
- Only the counter text widget rebuilds  
- Massive reduction in layout and rebuild operations  
- Lower UI frame cost per keystroke  

### **3. Isolate-based smart title generation (`compute()`)**
- Moves string processing off the UI thread  
- Eliminates jank spikes when generating the title  
- Keeps the UI responsive even with long descriptions  


## Stats Before optimization
<img width="2048" height="285" alt="image" src="https://github.com/user-attachments/assets/1ac621a5-a175-4d9e-9f3e-75e7bb3e6f82" />


The initial performance capture of the LostReport module reveals multiple slow frames (red bars), especially during fast text input and when triggering synchronous operations such as draft saving and smart-title generation. The presence of jank indicates that the main thread is being overloaded by frequent widget rebuilds, synchronous disk I/O, and blocking computation executed on the UI isolate. The average frame rate of 48 FPS confirms that interaction within the form is not fully smooth before applying micro-optimizations.

## Stats after micro-optimization
<img width="2047" height="240" alt="image" src="https://github.com/user-attachments/assets/c80c7c53-1ec0-446d-9518-11ae249db80e" />

After the micro-optimizations were applied, the performance timeline of the LostReportScreen shows a clear reduction in jank and frame-time spikes. The slow frames (red bars) that previously appeared during text input and draft saving are now isolated events instead of frequent interruptions, indicating that the main thread is no longer overloaded. The debounce on draft writes, the use of a StreamBuilder for localized rebuilds, and the offloading of smart-title generation to an isolate significantly stabilized both UI and Raster times. Although the average FPS remains similar, the frame distribution is much smoother, confirming a noticeably more consistent and responsive user experience.

These behaviors caused noticeable slow frames and degraded user experience during text
input or when triggering the smart title suggestion.
## comparison between the two runs
The comparison between the pre-optimization and post-optimization profiles shows a clear reduction in slow frames and overall rendering instability. In the initial capture, the LostReportScreen produced frequent jank events during typing and draft saving, with UI and Raster spikes regularly exceeding the 16ms threshold. After applying the micro-optimizations—debounced draft writes, isolate-based smart title generation, and stream-based rebuild isolation—the timeline became significantly smoother, with slow frames appearing only as isolated events instead of continuous clusters. Although the average FPS remains similar, the frame-time variance decreased substantially, confirming that the main thread is now performing less work per frame and that user interactions are noticeably more flui

## Micro-optimization Match Detail (Laura V Cerón)
The Match Detail module is responsible for rendering the full information of a selected FeedItem after the user taps on it in the main feed. Although the screen only displays a single item, the initial implementation performed redundant computations and recreated multiple widget trees during navigation, adding unnecessary work to the main thread.

## Snippet implementation:
```dart
class ItemDescriptionScreen extends StatelessWidget {
  final FeedItem item;

  const ItemDescriptionScreen({
    super.key,
    required this.item,
  });

  @override
  Widget build(BuildContext context) {
    // Precomputed text to avoid running this on every rebuild
    final createdAtText = 'Posted on: ${item.createdAt.toLocal()}';

    return Scaffold(
      appBar: const TopBar(
        title: 'Goatfound',
        actions: [DebugNavButton()],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: ListView(
          children: [
            const SizedBox(height: 8),
            Center(
              child: Text(
                item.title,
                style: const TextStyle(
                  fontSize: 28,
                  fontWeight: FontWeight.w900,
                ),
              ),
            ),
            const SizedBox(height: 4),
            Text(createdAtText),
            const SizedBox(height: 12),

            // Static container with prebuilt structure
            Container(
              height: 220,
              decoration: BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.circular(16),
                border: Border.all(color: Colors.black26, width: 2),
              ),
              child: ClipRRect(
                borderRadius: BorderRadius.circular(16),
                child: item.imageUrl != null && item.imageUrl!.isNotEmpty
                    ? Image.network(
                        item.imageUrl!,
                        fit: BoxFit.cover,
                      )
                    : Image.asset(
                        'assets/images/Rectangle17.png',
                        fit: BoxFit.cover,
                      ),
              ),
            ),

            const SizedBox(height: 16),
            const Text(
              'Description',
              style: TextStyle(fontWeight: FontWeight.w700),
            ),

            const SizedBox(height: 8),
            Container(
              padding: const EdgeInsets.all(12),
              decoration: BoxDecoration(
                color: AppTheme.orange.withOpacity(0.6),
                borderRadius: BorderRadius.circular(16),
              ),
              child: Text(
                item.category ?? 'No description available',
                textAlign: TextAlign.center,
              ),
            ),

            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () {
                Navigator.pushNamed(
                  context,
                  AppRoutes.claim,
                  arguments: item,
                );
              },
              style: ElevatedButton.styleFrom(
                backgroundColor: AppTheme.orange,
                foregroundColor: Colors.black,
              ),
              child: const Text('Contact'),
            ),
          ],
        ),
      ),
    );
  }
}

```

## Performance Comparison (Before vs After)
### Before Optimization — High UI/Raster Time Spikes

The initial DevTools capture for the Match Detail screen shows multiple red jank frames and several UI and Raster frame bars exceeding the recommended thresholds (13–16 ms).
Despite being a relatively simple view, the screen still exhibited computational overhead during navigation, as shown by:

Repeated frame spikes caused by unnecessary widget rebuilds.

Argument parsing (ModalRoute.of(context)) executed inside every rebuild.

Re-processing of the date and other static UI elements.

Rebuilding of the full widget tree on every navigation event.

These issues accumulated and manifested as visible jank when navigating multiple times between items.
<img width="1600" height="197" alt="image" src="https://github.com/user-attachments/assets/a4b9533d-49e5-4588-9dc7-b3e2b684728e" />

Interpretation of the graph:
The tall red bars (slow frames) indicate sections where the main thread was overloaded during layout/paint of the detail view, typically during rapid push/pop navigation.
A performance inspection using Flutter DevTools revealed avoidable rebuilds, inefficient argument handling, and excessive work performed inside the build() method. The micro-optimizations implemented address these bottlenecks and significantly reduce UI load during detail view rendering.

### After Optimization 

The second capture shows a marked improvement in rendering stability.
Frame times remain consistently below the 8–10 ms range, and no critical jank spikes appear.

This improvement results from:

Passing the FeedItem directly through the constructor using onGenerateRoute, eliminating expensive argument lookups.

Marking all static widgets as const, allowing Flutter to cache subtrees.

Pre-computing the createdAtText string once per build.

Reducing the complexity of the widget tree and avoiding unnecessary re-renders.

<img width="1600" height="203" alt="image" src="https://github.com/user-attachments/assets/66bc490c-742a-4737-8942-f0928b661f27" />

Interpretation of the graph:
Blue bars are short and uniform (normal frames), and red bars are nearly absent, indicating a smooth navigation and detail rendering pipeline.

## Conclusion

The micro-optimization applied to the Match Detail page effectively eliminates unnecessary computational overhead that previously occurred during navigation and widget reconstruction. By resolving the FeedItem before building the screen, marking static UI components as const, and precomputing stable values, the detail view becomes dramatically lighter to render.

The performance traces demonstrate a clear reduction in UI and Raster frame times, with jank spikes almost entirely removed. Navigation into the detail screen remains consistently smooth, even under repeated push/pop operations. This confirms that small, targeted optimizations—when applied to frequently accessed views—can yield substantial improvements in both responsiveness and rendering stability.

Overall, the optimization aligns the Match Detail page with Flutter’s best performance practices and contributes to a more fluid user experience across the entire GoatFound application.


# New functionalities (including multithreading, local storage, caching, connectivity).
## New Functionalities: Local Storage and Eventual Connectivity (Manolo Hernandez)

The new “Recently Viewed Items” screen introduces a fully offline-capable feature built around a local-storage–first architecture combined with an eventual-connectivity strategy. Every time a user opens an item, a lightweight record is immediately written to local storage using SharedPreferences, allowing the app to persist a history of recently viewed posts without requiring network access. When the screen is opened, this locally stored list is displayed instantly, guaranteeing fast loading times even in offline scenarios. In parallel, the feature leverages an eventual connectivity mechanism: after showing the cached list, the app asynchronously checks for network availability and, if connected, retrieves the latest versions of those items from Supabase. Once fresh data is fetched, the cache is automatically updated in the background, ensuring the user always receives the most up-to-date information without experiencing delays or interruptions. This approach provides a smooth, resilient user experience that remains functional both online and offline, fully addressing the sprint requirements for local storage and eventual connectivity.
## Snippets
### Local Storage
```dart
// Load cached items stored locally in SharedPreferences
items = await _service.loadCached();
notifyListeners();

// After receiving fresh data from Supabase, update the local cache
await _service.overwriteCache(fresh);
```
### Eventual conectivity
```dart
final online = await _hasInternet();
if (!online) return;

// Only fetch fresh data if the device is online
final ids = items.map((e) => e['id']).toList();
final fresh = await _service.fetchFreshByIds(ids);

// Update UI and cache when connectivity is restored
items = fresh;
await _service.overwriteCache(fresh);
notifyListeners();
```

## New Functionalities: Concurrency and Eventual Connectivity (Laura Valentina Cerón)

The new “My Reports” functionality introduces a concurrency-enhanced and fully resilient data-loading pipeline designed to operate reliably under both online and offline conditions. The feature begins by leveraging asynchronous operations to fetch the user’s list of reported items without blocking the main thread, ensuring smooth UI performance at all times. Additionally, heavy JSON parsing tasks are offloaded to a background isolate using the compute() function. This multithreading approach prevents expensive decoding work from executing on the UI thread, contributing to reduced jank and improved frame stability.

To guarantee robustness in unstable network environments, the functionality incorporates an eventual connectivity strategy. When connectivity is unavailable, the screen remains operational by displaying previously available data and informing the user about offline mode. Once network access becomes available again, the module automatically synchronizes with Supabase, transparently updating the list of reports without interrupting the user’s workflow.

This combination of asynchronous task management, background parallelism, and automatic online recovery satisfies the sprint requirements for multithreading/concurrency and eventual connectivity, delivering a responsive and resilient user experience.

# New views.
## Recently Viewed Items Screen (Manolo Hernandez)

The new Recently Viewed Items screen provides users with a dedicated space to quickly revisit the posts they have interacted with the most. Inspired by the “recent activity” pattern seen in modern apps, this view displays a clean, chronologically ordered list of items the user has opened, even if those items no longer appear in the main feed. The screen reads its data directly from the local cache—ensuring instant loading—and automatically refreshes itself using updated information retrieved from Supabase whenever connectivity becomes available. Each item includes its image, title, category, location, and timestamp, and tapping on an entry navigates the user back to the detailed post. This view enhances usability by allowing users to recover previously accessed information without manually searching again, making it a valuable addition to the navigation flow and overall user experience.
<img width="375" height="445" alt="Captura de pantalla 2025-11-28 a la(s) 10 22 52 p m" src="https://github.com/user-attachments/assets/85f475d1-b116-4d1e-ae58-2ab32b041287" />


## New View: My Reports Screen (Laura Valentina Cerón)

The new My Reports screen provides users with a centralized place to review all the items they have reported in the GoatFound application. The view presents a clean, chronologically ordered list containing each report’s title, timestamp, and image. Users can tap any entry to navigate back to the corresponding Match Detail view.

From a technical perspective, this view is powered by the concurrency and connectivity mechanisms implemented in its ViewModel. Asynchronous operations ensure that loading the user’s content does not freeze the interface, while isolate-based JSON decoding prevents heavy parsing from affecting rendering performance. Meanwhile, the eventual connectivity pipeline allows the screen to operate even when offline and seamlessly refresh itself once the device reconnects.

Shows that the screen loads data using async operations and does not block the UI thread
```dart
create: (_) => MyReportsViewModel(
  client: Supabase.instance.client,
  connectivity: Connectivity(),
)..load(),
```

Demonstrates the app’s ability to continue functioning without network access and inform the user.
```dart
if (isOffline)
  Container(
    width: double.infinity,
    color: Colors.orange.shade200,
    padding: const EdgeInsets.all(8),
    child: const Text(
      'You are offline. Showing cached reports.',
      textAlign: TextAlign.center,
    ),
  ),
```
This shows micro-optimization to avoid unnecessary rebuilds when only part of the ViewModel changes.
```dart
final items =
    context.select<MyReportsViewModel, List<FeedItem>>((vm) => vm.items);
```
This results in a smooth, stable, and user-friendly experience that remains fully functional regardless of network conditions, making the My Reports view a valuable addition to GoatFound’s navigation flow and fulfilling the sprint requirements for concurrency and connectivity.
<img width="300" height="665" alt="image" src="https://github.com/user-attachments/assets/ece847ff-bc46-4894-80ce-2acca90406f0" />



# New Business Questions.

### What are the most reported lost items during what times of day? (Camilo Rey) 

- The purpose of this question is to identify the times of day when users report the most lost items. Analyze the `created_at` column of the `lost_items` table, grouping the reports by time of day.
```create or replace function get_reports_by_hour()
returns table (
  hour_of_day int,
  total_reports bigint
)
language sql
as $$
  select 
    extract(hour from created_at)::int as hour_of_day,
    count(*)::bigint as total_reports
  from public.lost_items
  where created_at is not null
  group by extract(hour from created_at)
  order by hour_of_day;
$$;

grant execute on function get_reports_by_hour() to anon, authenticated;
```

The `get_reports_by_hour()` function analyzes the `created_at` column of the `lost_items` table, which records the exact date and time a user generates a report within the application.

The function uses `extract(hour from created_at)` to obtain the time of day (values ​​between 0 and 23) for each record, groups all reports according to that time frame, and calculates the total number of reports generated in each frame. This way, the system builds a complete distribution of activity by hour, allowing the identification of patterns such as usage peaks, critical times, or times of day when more items tend to be lost.

The result is returned as a table containing two columns:

`hour_of_day`: the time of day (0–23) when items were reported.

`total_reports`: the total number of reports created during that hour.
Finally, execution permissions are granted to the anon and authenticated roles, allowing both authenticated users and client applications to query this information from the mobile interface.

### Longest Unclaimed Items (Manolo Hernandez)

### BQ: Which lost items have remained unclaimed for the longest time?  
This business question aims to identify all items that have been reported but have not been claimed after an extended period. Understanding which objects remain unclaimed for the longest time allows administrators to make informed decisions, such as planning cleaning cycles, notifying users about forgotten belongings, and increasing campus awareness regarding responsible item recovery.

### New View Implemented  
**Long-Unclaimed Items Screen**  
A dedicated screen that displays items sorted by how long they have been unclaimed, using the `created_at` timestamp to determine the age of each record.

### Value and Purpose  
- Operational efficiency: Helps campus staff identify items that may need relocation, archival, or disposal.  
- User awareness: Encourages students to check the lost-and-found inventory before replacing items.  
- Sustainability: Reduces waste by increasing the likelihood that lost belongings are recovered.  
- Data transparency: Provides visibility into system backlog and trends in retrieval times.

### Technical Implementation Summary  
- Query implemented using Supabase, sorting items by `created_at` in ascending order.  
- New UI created under `presentation/statistics/long_unclaimed_items_page.dart`.  
- Navigation option added in the Drawer using the `AppRoutes.longUnclaimedItems` route.  
- View displays each item with its title, location, description, and the number of days it has remained unclaimed.
<img width="720" height="1448" alt="image" src="https://github.com/user-attachments/assets/62312a66-f7d5-4310-ad48-4f23fa9df380" />

## Weekly Loss Pattern per User (Laura Valentina Cerón)

### BQ: On which days of the week does a specific user lose the most items?

This business question focuses on identifying the weekdays in which a particular user is more prone to losing objects. By analyzing the distribution of lost reports across the days of the week (using lost_at, lost_date, and created_at), the system can uncover personal behavioral patterns, such as whether the user tends to lose items more frequently on Mondays, during mid-week, or near the weekend. This information is useful both for user feedback and for understanding temporal trends in usage of the GoatFound platform.



My Weekly Loss Pattern Screen

A dedicated screen that displays, for the currently authenticated user, how many lost-item reports have been created on each weekday. The view presents a list of days from Monday to Sunday, each accompanied by a count of reports and a visual bar indicating its relative frequency. This allows the user to quickly see which days of the week are most “critical” in terms of personal item loss.
<img width="300" height="665" alt="image" src="https://github.com/user-attachments/assets/9ceb8286-12b8-4d42-9c6c-c0ea90c285e4" />

Asynchronous loading and concurrency using compute()
```dart
final response = await client
    .from('lost_items')
    .select('lost_at, lost_date, created_at')
    .eq('user_id', userId);

final rawStats = await compute(
  _computeWeekdayCounts,
  jsonEncode(response),
);
```


### Value and Purpose

* Personal awareness: Helps users understand on which days they are more likely to lose items, encouraging more careful behavior during those periods.

* Behavioral insight: Reveals temporal patterns in individual loss activity (e.g., peaks on exam days or specific weekdays).

* UX and notification strategy: Can be leveraged to design smarter reminders or tips (for example, sending gentle notifications on the user’s historically “riskier” days).

* Data-driven storytelling: Provides a clear, user-centric visualization that makes the app feel smarter and more personalized.

Weekday aggregation logic executed inside the isolate
```dart
final weekday = dateTime.weekday; // 1 = Monday ... 7 = Sunday
counters[weekday] = (counters[weekday] ?? 0) + 1;
```

### Technical Implementation Summary

* Supabase query filters records from the lost_items table by user_id and selects the fields lost_at, lost_date, and created_at to derive the weekday for each report.

* Concurrency: The weekday aggregation logic is executed in a background isolate using compute() in MyLossWeekPatternViewModel, preventing heavy JSON parsing and counting from blocking the UI thread.

* New UI created under presentation/my_loss_week_pattern/my_loss_week_pattern_page.dart.

* Routing: A new route constant AppRoutes.myLossWeekPattern was added to AppRoutes, and the screen is registered in the routes map.

* Navigation: A menu option was added in the Drawer to open the My Weekly Loss Pattern screen via Navigator.pushNamed(context, AppRoutes.myLossWeekPattern).

* Visualization: The view displays each weekday with its corresponding number of reports, along with a LinearProgressIndicator that visually compares the relative frequency of losses across the week.

# Pipeline diagram
<img width="768" height="512" alt="PIPELINE2" src="https://github.com/user-attachments/assets/53405f6d-3d63-4b32-af81-c6ca0746b575" />

# Ethics video
 
[Ethics video Sprint 4](https://youtu.be/QsfCroGDu6g)
