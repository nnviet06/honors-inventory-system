# Changelog

Notable changes, newest first. Each entry links to the issue that explains the
problem behind it. Housekeeping commits (docs edits, styling, refactors) are left
out.

## Planned

- Cache repeated reads and measure the app with 2,000 items per user ([#20]).
- Improve the frontend with dark mode, a responsive layout and sortable columns ([#21]).

## 04/2026 — Server-side pagination ([#19])

- Fixed every page load fetching all equipment by moving pagination, search and
  filters from the browser to the database query.
- Added page controls to the items table, with 20 items per page.

## 04/2026 — Guest mode ([#17])

- Added a guest button that lets visitors try the app without signing up by creating
  a temporary account with 20 sample items.

## 03/2026 — Select all and bulk delete ([#13])

- Added row checkboxes, a select-all checkbox and an endpoint that deletes all
  selected items in one request.

## 03/2026 — Per-user equipment IDs ([#10])

- Fixed equipment IDs continuing from other users' items by giving each user their
  own sequence, starting at 1.
- Fixed IDs being reused after a delete by keeping the last number of each user in a
  separate counter table.

## 03/2026 — Per-user equipment data ([#7])

- Fixed all users sharing one equipment list by adding accounts with Supabase Auth
  and filtering every equipment query by user.
- Added 20 sample items to each new account.

## 03/2026 — PostgreSQL migration and deployment

- Replaced SQLite with PostgreSQL on Supabase, and rewrote the backend queries with
  the Supabase client.
- Deployed the frontend on Vercel and the backend on Render.

## 02/2026 — Final SQLite submission

- Added search, filters and a separate view of equipment by location.
- Changed the edit form to cover the model and type of an item, not only its location.

## 12/2025 — First SQLite submission

- Implemented adding, deleting and moving equipment with React, Express and SQLite.

## 11/2025 — Project setup

- Set up the React frontend with Vite and the Express backend, both in TypeScript.

[#7]: https://github.com/nnviet06/honors-inventory-system/issues/7
[#10]: https://github.com/nnviet06/honors-inventory-system/issues/10
[#13]: https://github.com/nnviet06/honors-inventory-system/issues/13
[#17]: https://github.com/nnviet06/honors-inventory-system/issues/17
[#19]: https://github.com/nnviet06/honors-inventory-system/issues/19
[#20]: https://github.com/nnviet06/honors-inventory-system/issues/20
[#21]: https://github.com/nnviet06/honors-inventory-system/issues/21
