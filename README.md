# App version file

`version.json` tells the apps when to ask people to update.

- `latest`: installs below this see an update prompt they can dismiss.
- `min`: installs below this must update. Keep `0.0.0` to force nobody.
- `notes`: "what's new" lines, as text or `{ "title": "...", "detail": "..." }`.
- `label`: the version text shown to users. Update it with `latest`, or delete it to show the number from `latest`.
- `storeUrl`: the store page. Overrides the link built into the app.

Write versions as `name+build`. Change them only after that version is live in the store.

`preview-optional.json` and `preview-required.json` are for testing only. The released apps never read them.
