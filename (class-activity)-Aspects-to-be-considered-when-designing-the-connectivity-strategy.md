## 1. Identify single points of failure (SPoF) in your app
Currently, the main single point of failure is the Supabase backend. If Supabase becomes unavailable or the network connection fails, users won’t be able to log in, load lost items, fetch user profiles nor retrieve images.
A secondary SPoF is internet connectivity, because the app doesn’t cache data locally at the moment.
## 2. What features will require an offline experience?
The features that make most sense to have an offline availability are preparing an upload of a lost item (without the AI recognition feature) and writing a claim message, both of this would be uploaded once the device regain internet connection. Lastly, recent loaded items could be stored locally just so the user can browse some amount of time even while offline.
## 3. Storage limitations in the device

## 4. The offline/fallback resources to be used (e.g., images)

## 5. What is going the happen the first time the user opens the app?

## 6. Data expiration policy

## 7. How are you going to detect eventual connectivity events? On demand? With a background service?