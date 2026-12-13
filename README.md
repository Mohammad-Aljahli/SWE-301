# Subscription & Storage Manager — Sprint 1

SWE301 | Group E | Saleh Alhajri, Mohammad Aljahli, Mohamed Alaaeldin Daoud

## Live demonstration

[Open the live website](https://mohammad-aljahli.github.io/SWE-301/)

## Run

Extract the ZIP and open `index.html` in a modern browser. If local storage is restricted for local files, run `python -m http.server 8000` in this directory and open http://localhost:8000.

No dependencies required. Use simulated data only. Records are stored locally in the current browser, not on a server.

## Implemented increment

- [#1 Data Structure](https://github.com/Mohammad-Aljahli/SWE-301/issues/1): record model with name, price, billing interval, renewal date and ID.
- [#2 Input Validation](https://github.com/Mohammad-Aljahli/SWE-301/issues/2): required fields, nonnegative numeric price, supported interval, valid date.
- [#3 Add Subscription Form](https://github.com/Mohammad-Aljahli/SWE-301/issues/3): valid records saved with confirmation.
- [#4 Display Subscriptions](https://github.com/Mohammad-Aljahli/SWE-301/issues/4): list, empty state and immediate updates.

## Sprint 1 status

- Planned sprint dates: November 15–28, 2026.
- Issues #1–#4: Done.
- Issues #5–#10: Product Backlog.

## Testing

Run `node test.js` for model checks.

Manual browser testing includes checking the empty state, input validation, saving subscriptions, refreshing to confirm persistence, and loading sample data.

The live website has been deployed using GitHub Pages.

## Team responsibilities

- Mohammad Aljahli: Issues #1 and #2.
- Mohamed Alaaeldin Daoud: Issue #3.
- Saleh Alhajri: Issue #4.

## Future work

Issues #5–#8: edit/delete, renewal ordering and monthly cost. Issues #9–#10: storage records, validation and usage percentages.

A server database and demonstration account administration remain future architecture work. This increment uses a browser-only repository instead of the planned server database.

## Project documents

- [Assignment 1 — Project Proposal](PROJECT_PROPOSAL.md)
- [Assignment 2 — Sprint 1 Plan](SPRINT_1_PLAN.md)
- [Assignment 3 — System Models and Architecture](SYSTEM_MODELS_AND_ARCHITECTURE.md)
- [Presentation Guide](PRESENTATION.md)
- [GitHub Issues](https://github.com/Mohammad-Aljahli/SWE-301/issues)
- [GitHub Project Board](https://github.com/users/Mohammad-Aljahli/projects/2/views/1)
- [Live Website](https://mohammad-aljahli.github.io/SWE-301/)

AI assisted drafting; team must review, understand and disclose use according to course policy.
