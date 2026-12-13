# Contributing & QA — KAAS v2.0 (React Native)

## Quality Verification
- Run `npx tsc --noEmit` (zero TypeScript errors expected).
- Run `npx vitest run` (all financial ledger & passbook unit suites passing).
- Validate offline-only AsyncStorage persistence without introducing cloud telemetry SDKs or internet-permission leaks.
