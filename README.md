# Homebase

One page of links to my apps, at https://leohk23.github.io/. No build step, no scripts.

- To add an app, copy one `<li>` in `index.html`. Logos load from each app's own files, such as `/stocktaker/icon-192.png`, so they update with the app. If an app moves its icon file, update the path here.
- This page is public. Never add an invite link, passcode or personal data.
- All apps under `leohk23.github.io` share one browser storage, where some keep a passcode. Keep scripts out of this page; its Content-Security-Policy blocks them.
- Master Cashflow is not hosted. Its link only works on the laptop, while `npm start` is running there.
