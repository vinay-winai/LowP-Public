# BestBag

Hunt the lowest price with privacy. Price comparison across popular stores, running directly on your device.

[Visit the BestBag website](https://wisesloth.pages.dev/LowP-Public/) · [Privacy Policy](https://vinay-winai.github.io/LowP-Public/privacy.html) · [Latest release](https://github.com/vinay-winai/LowP-Public/releases/latest)

## Watch BestBag

The 1 minute 9 second demo includes everyday search plus optional Beta features: basket totals, choosing another product, and saved discounts and cashback milestones.

[![Watch BestBag demo](docs/assets/promo-poster.jpg)](https://wisesloth.pages.dev/LowP-Public/assets/BestBag-Promo-With-Beta-landscape.mp4)

[Download portrait video](https://wisesloth.pages.dev/LowP-Public/assets/BestBag-Promo-With-Beta-portrait.mp4) · [Watch landscape version](https://wisesloth.pages.dev/LowP-Public/assets/BestBag-Promo-With-Beta-landscape.mp4)

## Downloads

- [Download BestBag Chrome extension v0.4.0](https://wisesloth.pages.dev/LowP-Public/downloads/BestBag-Chrome-Extension-v0.4.0.zip)
- [Download standalone Android APK (v2026.10.24)](https://github.com/vinay-winai/LowP-Public/releases/download/v2026.10.24/LowP_oct_24_26.apk)
- [Release notes and all downloads](https://github.com/vinay-winai/LowP-Public/releases/tag/v2026.10.24)
- [SHA-256 checksums](https://github.com/vinay-winai/LowP-Public/releases/download/v2026.10.24/SHA256SUMS.txt)

## Android

Download the APK from the release and install it on your Android device (v2026.10.24 was packaged before the rename to BestBag).

### Google Play Protect scan

The screenshot below shows Google Play Protect reporting “This app looks safe” during an earlier Android installation (when BestBag was named LowP) on October 24, 2026. It records that scan result, rather than a Google endorsement or a guarantee for every build.

<p align="center">
  <a href="docs/assets/play-protect-lowp.jpg"><img src="docs/assets/play-protect-lowp.jpg" alt="Google Play Protect scan showing This app looks safe during the October 24 installation." width="360"></a>
</p>

## Chrome

1. Download and extract the BestBag Chrome extension ZIP (`docs/downloads/BestBag-Chrome-Extension-v0.4.0.zip`).
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode**.
4. Choose **Load unpacked** and select the extracted folder.
5. Open BestBag from the toolbar or side panel.

Sign in and choose your delivery location directly on your store websites before searching. BestBag uses those existing browser sessions.

Chrome v0.4.0 matches the latest mobile UI: simple search, best match per store, product thumbnails, a store-pack picker, load more, and optional Beta comparisons and store offers. Preferences stay in local storage, close store windows 7 seconds after the last side panel closes, use a 30-second inactivity timeout, add a warning for searches taking more than 6 seconds in fullscreen or maximized windows, and strip nutrition protein claims when detecting pack sizes.

This repository hosts download assets, installation instructions, the static landing page, and the privacy policy in `docs/`. Development source for the app is maintained privately.
