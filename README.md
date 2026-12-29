<div align="center">

# honors-inventory-system

### Equipment tracking for the Honors IT team.

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[**Live demo**](https://honors-inventory-system.vercel.app/)

[Overview](#overview) · [Screenshots](#screenshots) · [Quick start](#quick-start) · [Features](#features) · [How it works](#how-it-works) · [Limits](#limits) · [Roadmap](#roadmap) · [Docs](#docs)

</div>

## Overview

A web app for the Honors IT team to track equipment and the room each item is in. Staff can add, edit,
move, search and delete items, and each user has their own list.

> **Note:** For the original submission, see the [`sqlite-original`](https://github.com/nnviet06/Honors-Inventory-System/tree/sqlite-original) branch.

> This `main` branch rebuilds the backend using PostgreSQL for scalability.

## Screenshots

![Items view](projectdemo/byitemsview.jpg)

<details>
<summary><b>More screenshots</b></summary>

**Sign in**

![Sign in](projectdemo/auth.jpg)

**By Location view**

![By Location view](projectdemo/bylocationview.jpg)

**Search**

![Search](projectdemo/searchfunction.jpg)

**Filter**

![Filter](projectdemo/filterfunction.jpg)

**Add equipment**

![Add equipment](projectdemo/addnewfunction.jpg)

**Edit equipment**

![Edit equipment](projectdemo/editfunction.jpg)

**Select all and bulk delete**

![Select all and bulk delete](projectdemo/selectall&bulkdeletefunction.jpg)

</details>

## Quick start

To look around, open the [live demo](https://honors-inventory-system.vercel.app/) and click
**Try Guest Mode**.

To run it yourself you need Node.js 20.19+ or 22.12+ and a free [Supabase](https://supabase.com) project.

**1. Set up the database.** In the Supabase SQL Editor, run in this order:

1. `database/schema.sql`
2. `database/seed.sql`, only the locations: stop at the line `-- EQUIPMENT (20 items)`
3. `database/migrations/001_user_ownership.sql`, only from the line `-- 3. Enable RLS` to the end
4. `database/migrations/003_user_seq_counter.sql`

The skipped parts are for databases older than the current `schema.sql`, and fail on a new one. Then turn
off **Confirm email** in the Supabase Authentication settings, because the app signs users in right
after sign-up.

**2. Add the environment files.** The URL and key are in the Supabase project settings.

`backend/.env`:

```
SUPABASE_URL=your_project_url
SUPABASE_ANON_KEY=your_anon_key
PORT=5000
```

`frontend/.env`:

```
VITE_API_URL=http://localhost:5000
```

**3. Start both servers,** each in its own terminal. The commands are the same on Linux, macOS and Windows:

```bash
cd backend
npm install
npm run dev      # http://localhost:5000
```

```bash
cd frontend
npm install
npm run dev      # http://localhost:5173
```

Open http://localhost:5173 and sign up. The table shows **20 sample items, numbered 1 to 20**.

<details>
<summary><b>API endpoints</b></summary>

All paths start with `/api`. Everything except `/auth` needs an `Authorization: Bearer <token>` header.

| Endpoint | Input |
|---|---|
| `POST /auth/signup`, `/auth/signin` | `email`, `password` |
| `POST /auth/guest` | |
| `GET /equipment` | query: `page`, `limit`, `search`, `type`, `location` |
| `GET /equipment/:id` | |
| `POST /equipment` | `model`, `equipment_type`, `location_id` |
| `PUT /equipment/:id` | `model`, `equipment_type`, `location_id` |
| `DELETE /equipment/:id` | |
| `DELETE /equipment/bulk` | `ids` |
| `GET /types`, `/locations` | |

`location` filters by room type: `Warehouse`, `Classroom` or `Office`. Errors are `{"error": "message"}`.

</details>

## Features

- **Authentication.** Email and password accounts. Each user sees and changes only their own equipment.
- **Guest mode.** One click creates a temporary account with 20 sample items, no sign-up needed.
- **By Items view.** All equipment in one table, with an ID, model, type and room for each item.
- **By Location view.** Rooms by floor in collapsible sections, grouped into warehouses, classrooms and offices.
- **Add equipment.** A form with the model, type and room of the new item. In the By Location view it lists only the rooms on the current floor.
- **Edit equipment.** Change the model or type of an item, or move it to another room.
- **Delete equipment.** Remove one item, or select several rows or the whole page and delete them at once.
- **Search and filter.** Search by model name, and filter by equipment type and room type. They can be combined.
- **Server-side pagination.** Search, filters and paging run in the database, so the browser loads only 20 items at a time.
- **Per-user IDs.** Item IDs start at 1 for every user and are not reused after a delete.

## How it works

```mermaid
flowchart LR
    B(["Browser<br/>React, on Vercel"]) -- "HTTP + token" --> M
    subgraph API["Express API, on Render"]
        M["Auth middleware<br/>token → user id"] --> C["Controllers<br/>filter by user id"]
    end
    M -- "check token" --> A["Supabase Auth"]
    C -- "query" --> D[("PostgreSQL<br/>on Supabase")]
```

The browser never talks to Supabase directly. It sends its token to the API, which asks Supabase who the
user is and adds that user id to every equipment query. Row-level security policies on the `equipment`
table check the owner a second time.

<details>
<summary><b>Repository map</b></summary>

```
backend/src
  routes.ts           all endpoints
  middleware/         token check
  controllers/        auth, equipment
  database.ts         Supabase client
frontend/src
  pages/              landing, items, locations
  components/         tables, navbar, search bar, modals
  hooks/              table state, edit and delete actions
  services/           all calls to the API
database
  schema.sql          tables and indexes
  migrations/         changes since the first PostgreSQL version
  seed.sql            rooms and sample equipment
  seed_2000.sql       function that gives a user 2,000 items
  reset.sql           deletes all equipment, for development only
```

</details>

## Limits

- **The By Location view crashes.** It still expects the response format from before pagination ([#19](https://github.com/nnviet06/honors-inventory-system/issues/19)).
- **The backend shares one Supabase session.** Database queries run as whoever signed in last, so row-level security can hide a user's own items while someone else is active, or after a restart.
- **Adding items is not safe under concurrency.** Two adds at the same moment can pick the same item number, and the second one fails.
- **Performance is not measured.** There is a script for 2,000 items per user, but no published numbers.
- **No automated tests or CI.**

## Roadmap

| Goal | Status |
|---|---|
| Accounts and per-user data ([#7](https://github.com/nnviet06/honors-inventory-system/issues/7), [#10](https://github.com/nnviet06/honors-inventory-system/issues/10)) | done |
| Bulk delete ([#13](https://github.com/nnviet06/honors-inventory-system/issues/13)) and guest mode ([#17](https://github.com/nnviet06/honors-inventory-system/issues/17)) | done |
| Pagination, search and filters in the database ([#19](https://github.com/nnviet06/honors-inventory-system/issues/19)) | done |
| Redis cache for repeated reads, tested with 2,000 items ([#20](https://github.com/nnviet06/honors-inventory-system/issues/20)) | planned |
| Dark mode, responsive layout, sortable columns, loading states, notifications, dashboard ([#21](https://github.com/nnviet06/honors-inventory-system/issues/21)) | planned |

## Docs

- [CHANGELOG.md](CHANGELOG.md): what changed, when and why

## License

[MIT](LICENSE)
