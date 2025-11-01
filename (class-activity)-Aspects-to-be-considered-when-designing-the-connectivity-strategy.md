## 1. Identify single points of failure (SPoF) in your app
Currently, the main single point of failure is the Supabase backend. If Supabase becomes unavailable or the network connection fails, users won’t be able to log in, load lost items, fetch user profiles nor retrieve images.
A secondary SPoF is internet connectivity, because the app doesn’t cache data locally at the moment.
## 2. What features will require an offline experience?
The features that make most sense to have an offline availability are preparing an upload of a lost item (without the AI recognition feature) and writing a claim message, both of this would be uploaded once the device regain internet connection. Lastly, recent loaded items could be stored locally just so the user can browse some amount of time even while offline.


## Design Solutions with Eventual Connectivity Strategies

Architecture Choice: Offline-First with Eventual Sync

Rationale: We chose an offline-first architecture where all lost item reports are immediately saved to local Room database, regardless of connectivity. This ensures:
- Data durability: User input is never lost, even if the app crashes or network fails
- Immediate feedback: Users can continue reporting items without waiting for network
- Transparent syncing: Background workers handle sync automatically when connection is restored
- Consistency: Follows the same pattern as BQ1 statistics (Room + WorkManager + ConnectivityMonitor)

Components

1. Local Storage (Room): LostItemEntity + LostItemDao in AppDatabase
   - Stores all lost items locally with sync metadata (syncedAt field)
   - TTL: 5 minutes for cache freshness checks
   - Supports reactive UI via Flow<List<LostItemEntity>>

2. Connectivity Detection: ConnectivityMonitor.observe(context)
   - Emits ConnectionState.Available / Unavailable as Flow
   - Integrated in ReportLostItemViewModel for real-time status

3. Deferred Execution: LostItemSyncWorker + WorkManager
   - Uses Constraints(NetworkType.CONNECTED) - only runs when online
   - Queued automatically when offline submission fails
   - Exponential backoff for retries

4. Repository Pattern: LostItemsRepositoryImpl
   - Always saves locally first (offline-first)
   - Attempts immediate sync if online
   - Queues worker if offline

Eventual Connectivity Scenarios

### Scenario 1: User Submits Report While Online

State: Device has active internet connection

Behavior:
1. User fills form and taps "Save"
2. ReportLostItemViewModel.submitLostItem() called
3. LostItemsRepositoryImpl.createLostItem() executes:
   - Image uploaded to Supabase Storage (if provided)
   - Item saved to Room database (syncedAt = null initially)
   - Immediate attempt to sync to Supabase PostgREST
   - On success: syncedAt = timestamp (marked as synced)
4. UI shows: "Lost item reported successfully!"
5. User returns to home screen

Result: Item is in both local Room DB and Supabase immediately. No pending sync.

### Scenario 2: User Submits Report While Offline

State: Device has no internet connection

Behavior:
1. User fills form and taps "Save"
2. ConnectivityMonitor emits ConnectionState.Unavailable
3. UI shows Toast: "Working offline. Changes will sync when connection is restored."
4. LostItemsRepositoryImpl.createLostItem() executes:
   - Image upload skipped (will sync later if needed)
   - Item saved to Room database with syncedAt = null (pending sync)
   - Remote sync attempt fails immediately (network unavailable)
   - Worker queued: enqueueLostItemSync(context, itemId) called
5. UI shows: "Item saved locally. Will sync when connection is restored."
6. User can continue reporting more items or close app

Result: Item exists only in local Room DB, marked as pending (syncedAt = null). Worker queued in WorkManager.

### Scenario 3: Connection Restored After Offline Submission

State: Device regains internet connection after Scenario 2

Behavior:
1. ConnectivityMonitor detects connection restored → emits ConnectionState.Available
2. ReportLostItemViewModel receives connection event (if user is on screen)
3. LostItemSyncWorker is triggered by WorkManager (due to NetworkType.CONNECTED constraint)
4. Worker executes syncPendingItems():
   - Queries Room: SELECT * FROM lost_items_cache WHERE syncedAt IS NULL
   - For each pending item:
     - Attempts Supabase PostgREST insert
     - On success: Updates syncedAt = currentTimestamp
     - On failure: Worker returns Result.retry() (exponential backoff)
5. Sync happens transparently in background
6. User may see no UI feedback (intentional - best-effort sync)

Result: All pending items are synced to Supabase. Local DB updated with syncedAt timestamps.

### Scenario 4: User Submits Multiple Items Offline, Then Reconnects

State: Multiple offline submissions followed by reconnection

Behavior:
1. User submits Item A (offline) → saved locally, syncedAt = null
2. User submits Item B (offline) → saved locally, syncedAt = null
3. User submits Item C (offline) → saved locally, syncedAt = null
4. Connection restored
5. LostItemSyncWorker triggers:
   - Fetches all 3 pending items from Room
   - Syncs Item A → success, syncedAt = timestamp
   - Syncs Item B → success, syncedAt = timestamp
   - Syncs Item C → success, syncedAt = timestamp
6. All items now in Supabase

Result: Multiple pending items are batch-synced in order (FIFO: oldest first via ORDER BY updatedAt ASC).

### Scenario 5: Intermittent Connection During Submission

State: Unstable network (connection drops mid-request)

Behavior:
1. User submits report
2. Item saved to Room DB (syncedAt = null)
3. Image upload starts → network drops mid-upload
4. Upload fails → caught in try/catch
5. Remote sync attempt also fails
6. Worker queued with enqueueLostItemSync(context, itemId)
7. UI shows: "Item saved locally. Will sync when connection is restored."
8. When connection stabilizes:
   - Worker retries with exponential backoff
   - Sync succeeds on retry

Result: Item persists locally. Sync retries automatically with backoff until success.

### Scenario 6: User Views Feed While Offline

State: Device offline, user navigates to HomeActivity (feed)

Behavior:
1. HomeActivity.loadLostItems() called
2. LostItemsRepositoryImpl.getLostItems() executes:
   - Checks TTL: updatedAt < (now - 5 minutes)?
   - If stale: Attempts refreshFromRemote() → fails (offline)
   - Falls back to: dao.getAll() from Room cache
3. Feed displays cached items from local Room DB
4. UI shows last known state (may be outdated)

Result: User sees cached feed. Items reported while offline are NOT visible until sync completes (expected behavior - they're pending in local DB only).

### Scenario 7: TTL-Based Refresh When Online

State: Device online, feed data is >5 minutes old

Behavior:
1. User opens HomeActivity
2. LostItemsRepositoryImpl.getLostItems() checks TTL:
   - ttlThreshold = System.currentTimeMillis() - 5 * 60 * 1000 (5 min)
   - Queries: getStaleItems(ttlThreshold) → finds stale items
3. Calls refreshFromRemote():
   - Fetches latest items from Supabase
   - Updates Room cache with fresh data
   - All items marked syncedAt = timestamp, updatedAt = now
4. Feed displays refreshed data

Result: Feed stays fresh when online, but respects cache when offline (5-minute TTL).

Technical Implementation Details

Files Modified/Created

1. Room Entity: data/local/LostItemEntity.kt
   - Fields: id, userId, title, description, location, category, imageUrl, lostAt, createdAt
   - Sync metadata: syncedAt (null = pending, timestamp = synced), updatedAt (TTL tracking)

2. Room DAO: data/local/LostItemDao.kt
   - observeAll(): Flow for reactive UI
   - getPendingSync(): Items with syncedAt IS NULL
   - getStaleItems(ttlThreshold): TTL-based refresh
   - markAsSynced(itemId, timestamp): Update sync status

3. Worker: workers/LostItemSyncWorker.kt
   - Extends CoroutineWorker
   - Constraints: NetworkType.CONNECTED
   - Backoff: Exponential (30s initial)
   - Syncs all pending items or single item by ID

4. Job Queue: workers/BqJobs.kt
   - enqueueLostItemSync(context, itemId): Queue single item
   - enqueueLostItemSyncAll(context): Queue all pending

5. Repository: data/repository/LostItemsRepositoryImpl.kt
   - Always saves locally first (offline-first)
   - Attempts immediate sync if online
   - Queues worker if offline
   - TTL check: 5 minutes
   - syncPendingItems(): Worker method for batch sync

6. ViewModel: ui/report/ReportLostItemViewModel.kt
   - Monitors ConnectivityMonitor.observe(context) as Flow
   - Updates UI state with isOffline flag
   - Shows user-friendly messages

7. Activity: ui/report/ReportLostItemActivity.kt
   - Observes connection state
   - Shows Toast when going offline
   - Displays sync status messages

Database Schema

Room table: lost_items_cache
- id (String, PrimaryKey)
- userId, title, description, location, category, imageUrl, lostAt, createdAt
- isClaimed, claimedById, claimedAt
- syncedAt (Long?, null = pending sync)
- updatedAt (Long, for TTL)

Advantages of This Approach

- Offline-First: Users never lose data, even if network fails mid-submission
- Transparent Sync: Background workers handle sync automatically
- Consistent UX: Same pattern as BQ1 (statistics) - familiar architecture
- TTL-Based Caching: Feed stays fresh but works offline
- Exponential Backoff: Prevents network spam on retries
- Reactive UI: Flow-based connectivity monitoring updates UI in real-time
- Room Benefits: Type-safe, Flow support, SQL queries, offline-first

Comparison with Flutter Implementation

| Feature | Flutter (LostReport) | Kotlin (Report Lost Item) |
|---------|---------------------|---------------------------|
| Storage | SharedPreferences (JSON) | Room Database (SQLite) |
| Sync Strategy | Manual retry on reconnect | WorkManager (automatic) |
| Connectivity | connectivity_plus | ConnectivityMonitor (custom) |
| Offline Behavior | Prevents submission | Allows submission, queues sync |
| UI Feedback | Shows error when offline | Shows success + "will sync" message |

Rationale for Kotlin Differences:
- Room vs SharedPreferences: Room provides better querying, TTL, and type safety for complex data
- WorkManager vs Manual: Automatic, reliable background sync with retry logic
- Allow offline submission: Better UX - users don't need to wait for connection

How to Reproduce (Testing Checklist)

1. Scenario 1 (Online Submission):
   - Connect device to Wi-Fi
   - Open ReportLostItemActivity
   - Fill form, submit
   - Check logs: Item should appear in Supabase immediately
   - Check Room DB: syncedAt should have timestamp

2. Scenario 2 (Offline Submission):
   - Enable airplane mode
   - Open ReportLostItemActivity
   - Fill form, submit
   - Check logs: Item saved to Room, syncedAt = null
   - Check WorkManager: Worker queued (check logs)

3. Scenario 3 (Connection Restored):
   - After Scenario 2, disable airplane mode
   - Wait 30 seconds
   - Check logs: LostItemSyncWorker should execute
   - Check Supabase: Item should appear
   - Check Room DB: syncedAt should be updated

4. Scenario 4 (Multiple Offline Items):
   - Airplane mode ON
   - Submit 3 items
   - Airplane mode OFF
   - Wait for sync
   - Check Supabase: All 3 items should appear

5. Scenario 6 (Offline Feed):
   - Airplane mode ON
   - Open HomeActivity
   - Feed should show cached items (may be empty if never synced)