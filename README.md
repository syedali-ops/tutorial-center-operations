# NextGen Campus — School Operations

**Version 0.1.0 · MIT License · early browser-based prototype**

An open-source school and tuition-center operations project by Syed Ali. It translates a small institute's day-to-day operational workflows into a functional, dependency-free interface.

> The hosted demo is private; the source is public and can be run locally. All examples are fictional. Do not enter real student records or payment data.

## Quick start

1. Clone this repository or download it as ZIP.
2. Open `app/index.html` in a modern browser. No install or API key is required.
3. Explore the sample records. Settings allows exporting or resetting local demo records.

## What works in the prototype

| Module | Capability |
|---|---|
| Dashboard | Enrollment, teaching team, current fee totals and daily attendance overview |
| Admissions | Application tracking and enrollment workflow |
| Students | Directory, search, class filter and profile editing |
| Attendance | Date-based attendance and CSV export |
| Fees | Monthly balances, payment record validation, history and printable receipts |
| Teachers | Teacher profiles and subject/class assignments |
| Reports | Academic scores, attendance summary and printable reports |
| Help desk | Offline rule-based help; not a live AI model |

## Testing

Run `node tests/smoke.cjs` from the root (Node.js 18+). It checks view rendering, selected data operations, search, attendance persistence and download contents in a simulated browser. Live demo checks also confirmed navigation, search, overpayment validation, downloads and the FAQ response. Full end-to-end and production security testing remain necessary.

## Existing operations playbook

- [Tutor assignment](tutor-assignment.md)
- [Test paper planning](test-paper-planning.md)
- [Notes checking and corrections](notes-and-corrections.md)

## Scope and privacy

Data is saved only in the current browser. The administrative interface is not authentication. There is no real payment processing, shared database, account separation or production-grade access control. Do not use this prototype with actual school or student personal data.

## Roadmap

- Secure authentication, role-based access and institution-level isolation
- Persistent database and backups
- Parent portal with restricted access and privacy protections
- Accessible mobile workflows, detailed testing and security review
- Real user feedback and documented releases

See [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md) and [LICENSE](LICENSE).

**Author:** Syed Ali · Founder, Next Gen Tutorials · [GitHub profile](https://github.com/syedali-ops)
