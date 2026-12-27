# Tutorial Center Operations

How I run day-to-day operations at a small tutorial center: assigning tutors,
planning tests, checking student notes and giving corrections.

> All examples are fictional. No real student, parent or tutor data is included.

## Contents
- [Tutor Assignment](tutor-assignment.md)
- [Test Paper Planning](test-paper-planning.md)
- [Notes Checking & Corrections](notes-and-corrections.md)

## What this shows
- Planning and scheduling across classes and subjects
- Matching the right person to the right task
- Quality review with clear, documented feedback
- Tracking results to improve outcomes

## Author
Syed Ali · Founder, Next Gen Tutorials · [GitHub profile](https://github.com/syedali-ops)

## NextGen Campus — open-source school operations demo (v0.1)

A dependency-free, browser-based prototype for small schools and tuition centers. It turns the sample operations playbook into a usable management interface.

### Run locally

1. Clone this repository or download it as ZIP.
2. Open `app/index.html` in a modern browser. No install or API key is needed.
3. Explore the preloaded fictional data. Settings allows exporting or resetting local demo records.

### Features

- Admissions pipeline and student profiles
- Daily attendance and CSV export
- Monthly fees, payment history and downloadable printable HTML receipts
- Teacher and class assignments
- Academic scores, attendance summaries and printable HTML student reports
- Offline, rule-based help desk (not a live AI chatbot)

### Tests

Run `node tests/smoke.cjs` from the repository root (Node.js 18+). The test verifies rendering and selected data operations with a simulated browser environment. Full browser and security testing are still required.

### Scope and privacy

This is an **early demo**, not a production student information system. All sample records are fictional. Data stays in local browser storage. No real student records, school payment data, credentials, or personally identifying information should be entered. Admin view is a demo, not authentication.

### Roadmap

- Production database, secure authentication and institution-level data isolation
- Parent portal with restricted access
- Backups, audit trail, accessible mobile workflows and security testing
- Contributor documentation and release process

Contributions and bug reports are welcome. Please use synthetic examples only. Licensed under the existing MIT license.
