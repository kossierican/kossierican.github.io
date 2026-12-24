# Lunch'd invite links

- `join/` is the page a lunch crew invite opens when the Lunch'd app isn't installed.
- `.well-known/apple-app-site-association` tells iPhones to open `/join` links in the app. Don't move or rename it.
- When the app is live on the App Store, set `STORE_LIVE` to `true` in `join/index.html`.
