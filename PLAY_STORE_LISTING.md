# CobaltVane — Google Play Release Kit (GitHub Actions + AdMob)

## Store Listing Copy
- **App Name:** `CobaltVane`
- **Package ID:** `io.github.aaroncav2.cobaltvane`
- **Short Description (<=80 chars):** `Offline Blue Team toolkit for Home IoT, PCAP, secrets, metadata & code audits.`
- **Category:** `Tools`
- **Ads:** **Yes, my app contains ads** (Google AdMob banner + non-intrusive interstitials).
- **Data Safety (for Google AdMob SDK):**
  - Collects data via third-party SDK (Google AdMob): **Device or other IDs**, **App interactions**, **Diagnostics**
  - Purposes: **Advertising or marketing**, **Analytics**, **Fraud prevention, security, and compliance**
  - Note: User security files, scans, PCAPs, and findings remain 100% on-device and are NOT collected.

## Non-Intrusive AdMob Setup Included
- **Banner Ad:** Adaptive banner anchored at `BOTTOM_CENTER` with a `74px` bottom margin so it sits cleanly above the bottom navigation dock (zero accidental clicks).
- **Interstitial Ad:** Preloaded silently and frequency-capped — **never** shown on launch or during scans; only triggers after at least **3 completed actions** (e.g., Send to CaseBook / JSON/CSV export) AND a minimum **3-minute cooldown**.

## GitHub Secrets to Add (Settings -> Secrets and variables -> Actions)
**Signing Secrets (for Release AAB):**
- `KEYSTORE_BASE64` — Base64 string of your `.jks` upload keystore
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

**AdMob Secrets (create CobaltVane in AdMob first; defaults to Google Test IDs until set):**
- `ADMOB_APP_ID` (e.g., `ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY`)
- `ADMOB_BANNER_ID` (e.g., `ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ`)
- `ADMOB_INTERSTITIAL_ID` (e.g., `ca-app-pub-XXXXXXXXXXXXXXXX/WWWWWWWWWW`)

## Steps to Build & Publish (Zero Android Studio)
1. Push the contents of this ZIP to a new GitHub repo (e.g., `cobaltvane`).
2. Add the GitHub Secrets above (you can run Actions right away even without AdMob secrets to test with Google's official test ads).
3. Run **Build CobaltVane Android AAB & Debug APK** in the **Actions** tab and download `CobaltVane-Debug-APK` (for phone testing & screenshots) and `CobaltVane-AAB` (for Google Play Console).
4. Enable **GitHub Pages** so `privacy-policy.html` is live over HTTPS (and add your `app-ads.txt` to your GitHub Pages root for AdMob verification).
