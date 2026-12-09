# Privacy Policy

**Last updated: December 2026**

## Data Collection

Gig Songbook does not collect, store, transmit, or share any personal data.

All data you enter — songs, setlists, and settings — is stored on your device and, if you are signed into iCloud, in your **private iCloud container**. Your data is never accessible to the app developer or any third party.

## iCloud Sync

If iCloud is enabled on your device, your songs, setlists, and settings are synced across your devices via Apple's iCloud service using CloudKit document storage. This data is stored in your personal, private iCloud container and is governed by Apple's iCloud Terms of Service and Privacy Policy: [https://www.apple.com/legal/privacy](https://www.apple.com/legal/privacy)

You can disable iCloud sync at any time in your device's Settings → Apple Account → iCloud → Gig Songbook.

## Third-Party Services

The app does not use analytics, advertising SDKs, crash reporting services, or any third-party tracking.

Chord diagrams are drawn on your device; no network request is made for them.

The app makes the following outbound network requests, all of which are user-initiated:

| Request | When | Data sent | Service |
|---|---|---|---|
| Online Song Catalog | Searching in Songs → + → Find Lyrics Online | Your search text | `lrclib.net` |
| Song identification and timed lyrics | "Auto Sync via Shazam", attaching an audio file without title/artist, "Resolve via Shazam" when importing audio | A short audio fingerprint, then song title and artist | Apple ShazamKit, `lrclib.net` |
| Find Chords Online | Searching in Songs → + → Find Chords Online | Your search text; the pages you open are loaded from the chord site you chose, as in a web browser | The chord site chosen in Settings → Chord Sites |
| Stem separation model | First use of stem separation (one-time download) | None | Public GitHub repository |
| Demo setlist | Loading the demo setlist | None | Public GitHub repository |
| Send Feedback | Tapping Submit in Settings → Send Feedback | What you write, plus app version, device model and iOS version | GitHub (posted as an issue in the app's **public** repository, visible to anyone) |

Find Chords Online shows chord sites in an in-app browser. While you browse there, the site you visit receives what any website receives from a browser (such as your IP address and its own cookies) and its own privacy policy applies. Requests to ad networks and trackers are blocked in this browser. The app reads a page's text only when you tap Import.

No personal information (name, email, location, device ID, etc.) is ever included in any of these requests. Feedback is public: don't put personal details into it.

## In-App Purchases

Gig Songbook offers an optional one-time in-app purchase ("Gig Songbook Pro") processed entirely by Apple via StoreKit. The app does not handle or store any payment information. Apple's privacy policy applies to all transactions: [https://www.apple.com/legal/privacy](https://www.apple.com/legal/privacy)

## Children

The app is rated 4+ and does not knowingly collect data from anyone.

## Changes

If this policy changes, the updated version will be published at this URL with a revised date.

## Contact

If you have any questions: gigsongbook@gerov.com
