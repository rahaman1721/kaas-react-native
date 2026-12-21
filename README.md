<div align="center">
  <img src="assets/animated-banner.svg" width="100%" alt="KAAS v2.0 — React Native Finance" />
</div>

<div align="center">

<img src="assets/kaas_splash.jpg" width="160" style="border-radius: 24px;" alt="KAAS React Native Logo" />

# 💰 KAAS v2.0 — Offline Personal Finance & Receipt OCR (React Native)

> **100% On-Device, Zero-Cloud Personal Finance & Expense Tracker built natively with React Native `0.88`, Expo SDK `58`, TypeScript, Hermes & Google ML Kit OCR.**

[![React Native](https://img.shields.io/badge/React_Native-0.88.1-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Expo SDK](https://img.shields.io/badge/Expo_SDK-58-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Google ML Kit](https://img.shields.io/badge/On--Device_OCR-Google_ML_Kit-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/ml-kit)
[![Android Release](https://img.shields.io/badge/Android_APK-v2.0.0_(63.6_MB)-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://github.com/rahaman1721/kaas-react-native/releases/tag/v2.0.0)

<br/>

📦 **[Direct 1-Click Download — `KaasApp-ReactNative.apk` (63.58 MB, v2.0.0)](https://github.com/rahaman1721/kaas-react-native/releases/download/v2.0.0/KaasApp-ReactNative.apk)** · 📂 **[Browse `apk/` Folder](apk/KaasApp-ReactNative.apk)** · 🏷️ **[Release Notes](https://github.com/rahaman1721/kaas-react-native/releases/tag/v2.0.0)**

</div>

> [!NOTE]
> **Showcase & Binary Release Repository:** This repository presents the visual product showcase, Passbook Design System screens, system architecture diagrams, and compiled Android Release APK (`KaasApp-ReactNative.apk`). Application source code is intentionally omitted to protect proprietary product assets.

---

## 📱 Mobile Interface Walkthrough (8 Screens)

| 1. Onboarding & First Expense | 2. Passbook Home Dashboard | 3. Easy Mode (Simplified View) | 4. Quick Add Expense |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/01_onboarding_first_expense.png" width="210" alt="Onboarding Screen"/> | <img src="screenshots/02_home_passbook.png" width="210" alt="Passbook Home"/> | <img src="screenshots/03_easy_mode_home.png" width="210" alt="Easy Mode Home"/> | <img src="screenshots/04_add_expense.png" width="210" alt="Add Expense"/> |
| *Currency selection & 3-second first log* | *Monthly allowance, due bills & recent flow* | *Senior-friendly large tap targets* | *Auto-categorized keypad & voice/receipt trigger* |

| 5. Add Income Studio | 6. Activity Ledger & Search | 7. Receipt Detail & Smart OCR | 8. Financial Pulse Insights |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/05_add_income.png" width="210" alt="Add Income"/> | <img src="screenshots/06_transactions_ledger.png" width="210" alt="Transactions Ledger"/> | <img src="screenshots/07_transaction_detail_ocr.png" width="210" alt="Transaction Detail OCR"/> | <img src="screenshots/08_insights_analytics.png" width="210" alt="Insights Analytics"/> |
| *Live budget cushion projection* | *Filterable UPI/Cash daily timeline* | *On-device ML Kit bill extraction* | *Category donut, daily allowance & savings goals* |

---

## 🏛️ Native React Native Architecture

```mermaid
flowchart TD
    subgraph UI["Passbook Design System (React Native 0.88 + Hermes)"]
        Home["Home Screen (Allowance + Quick Add + Due Bills)"]
        Activity["Activity Ledger (Search + Category Filters)"]
        Insights["Insights (Category Breakdown + Emergency Fund)"]
        Sheets["Bottom Sheets (Add Expense / Income / OCR Scan)"]
    end

    subgraph Native["Expo SDK 58 Native Modules"]
        MLKit["Google ML Kit Text Recognition (On-Device OCR)"]
        Camera["Expo Image Picker & Image Manipulator"]
        Notify["Expo Notifications (Scheduled Bill Reminders)"]
        Haptics["Expo Haptics & Hardware BackHandler"]
    end

    subgraph Storage["100% Offline Local Storage (Zero Cloud)"]
        MemCache["Synchronous In-Memory Cache (hydrateDB)"]
        AsyncStore["React Native AsyncStorage"]
        Backup["Debounced JSON / CSV Local Snapshot Backup"]
    end

    Home --> MemCache
    Activity --> MemCache
    Insights --> MemCache
    Sheets --> Camera
    Camera --> MLKit
    MLKit --> Sheets
    MemCache --> AsyncStore
    AsyncStore --> Backup
    Home --> Notify
    UI --> Haptics
```

---

## 🔍 On-Device Receipt OCR Pipeline (Zero Internet Required)

```mermaid
flowchart LR
    Capture["1. Camera / Gallery Photo"] --> Compress["2. Expo Image Manipulator (JPEG Optimize)"]
    Compress --> MLKit["3. Google ML Kit On-Device Text Recognition"]
    MLKit --> Inference["4. Sum-of-Others Total & Merchant Inference"]
    Inference --> Sheet["5. Auto-Populated Expense Confirmation Sheet"]
```

---

## 🎨 Passbook Design System Highlights

- **Warm Tactile Palette**: Paper cream (`#f5f1e6`), deep ink (`#17201b`), passbook emerald (`#0b5d45`), marigold gold (`#e3a21a`), terracotta red (`#a63d28`), plus matching charcoal dark mode (`#11140f`).
- **Tabular Financial Typography**: Bundled `IBM Plex Sans` for UI labels paired with `IBM Plex Mono` (`tabular-nums`) so monetary columns align strictly vertically.
- **Native Tactile Motion**: Animated launch splash screen (`assets/kaas_splash.jpg`), spring-physics pressables, bottom-sheet slide transitions, and haptic feedback.
- **Easy Mode**: One-tap simplified high-contrast mode tailored for fast everyday cash/UPI logging.

---

## 🛠️ Native Technology Stack & Build Verification

| Layer | Technology & Version |
|:--|:--|
| **Core Runtime** | React Native `0.88.1` · React `19.3.0` · Hermes JS Engine |
| **Framework & Native APIs** | Expo SDK `58` (`expo-image-picker`, `expo-image-manipulator`, `expo-notifications`, `expo-haptics`, `expo-sharing`, `expo-document-picker`) |
| **Language & Type Safety** | TypeScript `6.0.3` (`tsc --noEmit`: 0 errors) |
| **On-Device AI / OCR** | `@react-native-ml-kit/text-recognition` (100% offline Google ML Kit) |
| **Local Persistence** | `@react-native-async-storage/async-storage` + JSON/CSV device snapshot backup |
| **Testing** | Vitest (`2` test files, `10/10` unit tests verified passing on persistence & OCR/bill logic) |
| **Android Build** | Universal standalone Release APK (`63.6 MB`, `com.kaas.moneytracker`) built cleanly via Gradle |

---

## 🔒 Privacy & Security Architecture

- **Zero Backend / Zero Cloud Sync**: Financial ledgers, recurring bills, and receipt photos never leave the user's Android device.
- **Zero Analytics or Ads**: No third-party tracking SDKs, telemetry beacons, or ad networks.
- **Hardened Android Manifest**: Enforces `android:allowBackup="false"` and `android:usesCleartextTraffic="false"` to protect offline `AsyncStorage` ledgers from ADB backup extraction and unencrypted cleartext traffic.
- **Minimal Permissions**: Only requests `CAMERA` (for receipt scanning), `POST_NOTIFICATIONS`, and `SCHEDULE_EXACT_ALARM` (for offline bill due reminders).

---

---

## 👨‍💻 Author, Engineering Scope & Hiring Availability

**Obaidhur Rahaman** — **React Native Mobile Engineer (React Native 0.88 · Expo SDK 58 · Hermes · Google ML Kit OCR)**  
**Education:** B.E. ECE (Anna University Regional Campus Madurai) · Diploma CSE · Webflow & UI/UX Certified  
**Languages:** Tamil · English · Hindi  

- **Project Verified Impact (`kaas-react-native`):** Zero-cloud native finance Passbook app with Google ML Kit offline receipt OCR, sum-of-others total inference, bilingual Easy Mode, scheduled bill alarms, hardened AndroidManifest (allowBackup=false, usesCleartextTraffic=false), and 10/10 Vitest + strict TypeScript.
- **Career Transition — Immediate Joining (Currently Working):** Seeking a stronger **career growth opportunity** and ready for an **immediate / fast-track transition** across full-time, hybrid, on-site, or remote roles:
  - **Priority 1 (India):** **Chennai · Madurai · Coimbatore · Tamil Nadu · Bengaluru**
  - **Priority 2 (APAC):** **Singapore** *(Open to relocation / remote)*
  - **Priority 3 (GCC):** **Dubai (UAE) · Abu Dhabi · Saudi Arabia (Riyadh / Jeddah / KSA)**

<div align="center">

[![Career Switch](https://img.shields.io/badge/Career_Switch-Immediate_Transition-10B981?style=for-the-badge&logo=checkmarx&logoColor=white)](mailto:rahaman171920@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-rahaman1721.framer.website-6366F1?style=for-the-badge&logo=framer&logoColor=white)](https://rahaman1721.framer.website)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-obaidhur--rahaman--1721z-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/obaidhur-rahaman-1721z)
[![Email](https://img.shields.io/badge/Email-rahaman171920@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rahaman171920@gmail.com)

<br/>

[![GitHub Profile](https://img.shields.io/badge/Explore_All_Repositories-github.com%2Frahaman1721-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahaman1721)

</div>

<!-- Technical & Role Keywords: ReactNativeDeveloper, Expo, TypeScript, GoogleMLKit, OCR, MobileAppDeveloper, Hermes, OfflineFirst, AndroidDeveloper, ChennaiJobs, MaduraiJobs, SingaporeTech, DubaiJobs, SaudiArabiaJobs, ImmediateJoiner -->

<div align="center">
  <sub>Designed, Engineered & Security-Verified by Obaidhur Rahaman © 2026</sub>
</div>
