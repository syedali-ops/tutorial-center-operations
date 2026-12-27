# Changelog

## 0.1.0 — initial prototype (2026-12-27)

### Added
- Responsive school operations dashboard with fictional records.
- Admissions, student and teacher management; daily attendance with CSV export.
- Monthly fee balances, payment recording with overpayment validation, printable HTML receipts, and printable student reports.
- Offline FAQ assistant and local data export/reset.
- Dependency-free automated smoke tests.
- MIT license and contributor instructions.

### Verified
- All nine views, student search, attendance persistence in simulated tests, fee balance calculations and generated download contents.
- Published private demonstration: navigation, search, payment overage validation, receipt and report download, attendance CSV and offline FAQ.

### Known limitations
- Browser-local data only; no production database, authentication, role-based access, backup service or multi-tenant isolation.
- Receipts and reports are printable HTML rather than direct PDF files.
- FAQ assistant uses predefined rules; no live AI integration.
- This is a demo; use synthetic data only.

This changelog records the initial version; it does not imply a tagged GitHub release.
