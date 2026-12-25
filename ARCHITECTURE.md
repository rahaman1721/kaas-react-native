# Architecture Overview — kaas-react-native

> **Project:** 💰 KAAS v2.0 — Offline Personal Finance & Receipt OCR (React Native)  
> **Maintainer:** Obaidhur Rahaman A  
> **Classification:** Offline-First Personal Finance & Receipt OCR Showcase & APK Release  
> **Last Verified:** 2026-12-25

## 1. System Structure
- **Repository Footprints:** Organized across top-level directories:
- `.github/` (`workflows/hygiene.yml`)
- `apk/` (`KaasApp-ReactNative.apk` v2.0.0)
- `assets/` & `screenshots/` (`8` Passbook Design System screens)
- **Detected Stack & Libraries:** React Native 0.88 · Expo SDK 58 · TypeScript · Google ML Kit OCR (binary showcase & documentation)
- **Automation & CI:** Active repository hygiene validation workflow (`.github/workflows/hygiene.yml`)

## 2. Logical Data & Control Flow

```mermaid
flowchart LR
    User["User / Reviewer Client"] --> Surface["Presentation / Entry Layer (kaas-react-native)"]
    Surface --> Core["Core Processing / Static Assets / Domain Rules"]
    Core --> Storage["Persistence / Output Layer"]
```

## 3. Architectural Boundaries & Design Principles
- **Separation of Concerns:** UI views, domain logic, configuration templates, and security documentation live in distinct directories with zero mixed secret material.
- **Configuration Hygiene:** Runtime credentials (where applicable) are excluded via `.gitignore` and injected solely through server/build environment variables—never bundled into tracked source files.
- **Verification Discipline:** Repository changes follow branch-based PR review and automated status checks before landing on `main`.
