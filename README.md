# Quran — builds

Android APK and iOS IPA for the **Quran** app (v0.19.0, December 2026).

## Download

| Platform | File |
| --- | --- |
| Android, 64-bit (recommended) | [quran-0.19.0-android-arm64-v8a.apk](../../releases/download/v0.19.0/quran-0.19.0-android-arm64-v8a.apk) (22 MB) |
| Android, 32-bit | [quran-0.19.0-android-armeabi-v7a.apk](../../releases/download/v0.19.0/quran-0.19.0-android-armeabi-v7a.apk) (20 MB) |
| Android, universal | [quran-0.19.0-android.apk](../../releases/download/v0.19.0/quran-0.19.0-android.apk) (57 MB) |
| iOS | [quran-0.19.0-ios.ipa](../../releases/download/v0.19.0/quran-0.19.0-ios.ipa) (9 MB) |

All releases: [Releases](../../releases) · Checksums: `SHA256SUMS.txt` on each release.

## Install

**Android** — open the APK on the phone, allow "Install unknown apps" for the browser or file manager when asked, then install. Requires Android 7.0 or newer. The APK is signed with the developer's own key, so Android may show an "unknown developer" notice — that is expected for a sideload build. Prefer the 64-bit APK: it is less than half the size of the universal one and fits every phone from the last several years.

If Android says **"App not installed"**: check the downloaded file is the full size shown above (a cut-off download is the usual cause — use Chrome), allow "Install unknown apps" for the app you open the APK from, turn off Auto Blocker (Samsung) or the Play Protect app scan while installing, and uninstall any older copy of the app first.

**iOS** — this is a development-signed IPA for a registered iPhone, not an App Store or TestFlight build. Install it with Xcode (Devices and Simulators → drag the IPA onto the device) or Apple Configurator, on a device registered to the same development team. The profile expires on 2027-01-01; after that rebuild from Xcode.

## What is in v0.19.0

- **Mushaf** — authentic QCF v2 Madani Mushaf, one 604-page glyph font per page, downloaded in the first-run setup (Wi-Fi recommended).
- **Recitation** — continuous ayah highlight, page-curl page turns, ornate surah banner.
- **God-reference colouring** — words referring to God (Allah, divine names, reverential pronouns) are shown in red, as in printed mushafs.
- **Translations** — several translations with recorded voices, plus per-ayah translation display.
- **Background playback** — recitation continues when the app is left, with lock-screen and notification controls.
- **First-run setup** — chooses translations, reciter and voices, then downloads the pages before opening the mushaf.
