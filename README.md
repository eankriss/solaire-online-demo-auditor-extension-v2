# Solaire Online Demo Auditor v2

Updated network-backed version.

- Expected published games: **3,391**
- Captures the response bodies of the real Load More XHR/fetch requests using the Chromium debugger API.
- Combines API-response games with rendered-page links.
- Raises Load More retry limits and waits longer for slow responses.
- Deduplicates normalized individual-game URLs.
- Blocks demo testing unless the unique inventory exactly matches the expected published total.
- Exports `solaire_online_inventory.csv` and `solaire_online_inventory_diagnostics.json`.
- Exports confirmed demo errors and the full demo audit as before.

## Install

1. Extract the ZIP.
2. Open the browser extension page and enable Developer mode.
3. Select **Load unpacked** and choose this extracted folder.
4. Give the extension **On all sites** access.
5. Open the auditor and start it.

A browser message saying the extension started debugging the browser is expected during inventory collection. The permission is used to read Load More network response bodies.

Testing 3,391 games can take many hours. Keep the auditor tab open.
