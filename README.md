# Subscription Finder Pro

A 100% on-device native Android application built with **Kotlin**, **Jetpack Compose (Material 3)**, **MVVM + Unidirectional Data Flow**, and **Room Database (SQLite)**.

## Privacy & Zero-Cost Architecture

- **Zero Paid APIs or Cloud Backends:** No Gmail OAuth, Microsoft Graph OAuth, Firebase, Plaid, or remote servers. `AndroidManifest.xml` does not request the `INTERNET` permission and disables cloud backups (`android:allowBackup="false"`).
- **Three On-Device Discovery Pipelines:**
  1. **Local Statement & Receipt File Drop (`OpenMultipleDocuments`):** Pick `.csv`, `.pdf`, or `.eml` files via Android Storage Access Framework. Files are parsed strictly in memory (`StatementExtractor` / `PdfTextExtractor`), the `InputStream` is closed immediately, and intermediate buffers are zeroed out.
  2. **On-Device Notification Receipt Watcher (`ReceiptNotificationService`):** Opt-in `NotificationListenerService` that locally inspects email and payment app notifications for receipt keywords (`receipt`, `invoice`, `renewal`, `subscription`, `trial ending`), extracts subscription metadata into Room SQLite, and immediately discards raw notification text.
  3. **Smart Email Forwarding Concierge:** 3-step local setup sheet with a one-click copyable Gmail/Outlook filter string, optional custom forwarding address storage (compatible with free Cloudflare Email Routing), and a quick-paste extractor for Google/Microsoft forwarding verification codes (`ForwardingCodeExtractor`).

## Features

- **Deterministic Parser (`ReceiptParser`):** Normalizes merchant names (e.g. `NETFLIX.COM*8821` → `Netflix`, `APPLE.COM/BILL` → `Apple Services`), extracts amount/currency, infers billing cycle (`MONTHLY`, `ANNUAL`, `QUARTERLY`, `WEEKLY`, `FREE_TRIAL`), billing platform (`DIRECT_WEB`, `GOOGLE_PLAY`, `APPLE_APP_STORE`, `AMAZON`, `STRIPE`), next renewal date, inbox tag (`PERSONAL`, `BUSINESS`, `FAMILY`), and status.
- **Quiet-Luxury Executive Dashboard:** Dark mode obsidian palette (`#0B0D10` background, `#14171D` cards, `#232832` hairline borders, `#D4AF37` champagne gold accents), serif display headers, and `tnum` tabular numerals.
- **Multi-Inbox Filtering & 2×2 KPI Grid:** Filter across `All Inboxes`, `Personal`, `Business / Corporate`, and `Family / Assistant`, with live KPIs for Annualized Spend, Monthly Burn Rate, clickable Renewal & Risk Alerts (`>$200/yr`, trials ending within 7 days, duplicate services), and Total Money Saved.
- **Executive Demo Mode:** Top app bar toggle pre-seeded with realistic demo subscriptions (Equinox+, Bloomberg Digital, Financial Times, Superhuman, MasterClass, iCloud+ 2TB, Adobe Creative Cloud, ChatGPT Pro, Private Lounge Membership, Perplexity Enterprise trial, and WSJ All Access).
- **Platform-Aware Cancellation Concierge (`ModalBottomSheet`):**
  - Dynamic step-by-step playbooks for `GOOGLE_PLAY`, `APPLE_APP_STORE`, and `DIRECT_WEB` (backed by 56 service guides in `app/src/main/assets/cancellation_guides.json` with direct cancellation links and dark-pattern advisories).
  - Pre-filled formal cancellation email drafter with **Copy Email** (`ClipboardManager`) and **Open in Mail App** (`Intent.ACTION_SENDTO` `mailto:`).
  - One-click **Mark Sent** and **Confirm Canceled** actions that recalculate KPIs immediately.

## Project Structure

```text
SubscriptionFinderPro/
├── gradle/libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── assets/cancellation_guides.json
        │   └── java/com/subscriptionfinder/pro/
        │       ├── MainActivity.kt
        │       ├── SubscriptionFinderApplication.kt
        │       ├── data/
        │       │   ├── local/ (AppDatabase, Converters, SubscriptionDao, SubscriptionEntity)
        │       │   ├── preferences/UserPreferencesStore.kt
        │       │   └── repository/ (CancellationGuideRepository, DemoDataSeeder, SubscriptionRepository)
        │       ├── domain/
        │       │   ├── model/SubscriptionModels.kt
        │       │   └── parser/ (ForwardingCodeExtractor, PdfTextExtractor, ReceiptParser, StatementExtractor)
        │       ├── service/ReceiptNotificationService.kt
        │       └── ui/
        │           ├── components/ (CancellationConciergeSheet, DiscoverySheets)
        │           ├── screens/DashboardScreen.kt
        │           ├── theme/Theme.kt
        │           └── viewmodel/SubscriptionViewModel.kt
        └── test/java/com/subscriptionfinder/pro/
            └── ReceiptParserTest.kt
```

## Building & Testing

Requires JDK 17+ and Android SDK Platform 35 (`compileSdk = 35`, `minSdk = 26`, `targetSdk = 35`), with `sdk.dir` configured in `local.properties`.

Run unit tests and assemble both APKs:

```powershell
gradle testDebugUnitTest assembleDebug assembleRelease
```

APK outputs:
- Debug: `app/build/outputs/apk/debug/app-debug.apk`
- Release: `app/build/outputs/apk/release/app-release.apk`
