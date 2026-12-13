# Subscription & Storage Manager — Sprint 1
SWE301 | Group E | Saleh Alhajri, Mohammad Aljahli, Mohamed Alaaeldin Daoud

## Run
Extract the ZIP and open `index.html` in a modern browser. If local storage is restricted for local files, run `python -m http.server 8000` in this directory and open http://localhost:8000. No dependencies required. Use simulated data only. Records are stored locally in the current browser, not on a server.

## Implemented increment
- [#1 Data Structure](https://github.com/Mohammad-Aljahli/SWE-301/issues/1): record model with name, price, billing interval, renewal date and ID.
- [#2 Input Validation](https://github.com/Mohammad-Aljahli/SWE-301/issues/2): required fields, nonnegative numeric price, supported interval, valid date.
- [#3 Add Subscription Form](https://github.com/Mohammad-Aljahli/SWE-301/issues/3): valid records saved with confirmation.
- [#4 Display Subscriptions](https://github.com/Mohammad-Aljahli/SWE-301/issues/4): list, empty state and immediate updates.

Run `node test.js` for model checks. Browser demonstration: open fresh browser storage, verify empty state, submit invalid input, save a valid subscription, refresh and confirm persistence, load sample data. Team must perform and review these browser checks before marking issues Done.

## Future work
Issues #5–#8: edit/delete, renewal ordering and monthly cost. Issues #9–#10: storage records, validation and usage percentages. A server database and demonstration account administration remain future architecture work. This increment uses a browser-only repository instead of the planned server database.

## Project documents
- [Assignment 1](PROJECT_PROPOSAL.md)
- [Assignment 2](SPRINT_1_PLAN.md)
- [Assignment 3](SYSTEM_MODELS_AND_ARCHITECTURE.md)
- [Presentation guide](PRESENTATION.md)
- [GitHub issues](https://github.com/Mohammad-Aljahli/SWE-301/issues)
- GitHub Project Board: team must insert actual URL.

AI assisted drafting; team must review, understand and disclose use according to course policy.
