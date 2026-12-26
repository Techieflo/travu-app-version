# App version file

`version.json` tells the apps when to ask people to update.

- `latest`: installs below this see an update prompt they can dismiss.
- `min`: installs below this must update. Keep `0.0.0` to force nobody.
- `notes`: "what's new" lines, as text or `{ "title": "...", "detail": "..." }`.
- `storeUrl`: the store page. Required for iOS prompts, optional for Android.

Write versions as `name+build`. Change them only after that version is live in the store.
