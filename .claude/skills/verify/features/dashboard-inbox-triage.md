# Dashboard inbox and triage

The single admin (credentials from env, argon2id hash, HMAC session cookie backed by `admin_sessions`) logs in at `/admin/login`. The admin lands on the inbox: ticket counts, the "Last ping from ..." heartbeat, search, a status filter, kind chips (All, Bugs, Ideas) and a ticket list. Opening a ticket shows its Description, Reproduction, Browser context (the raw metadata JSON, which also holds the bug report's `breadcrumbs`, `console` and `network` arrays), Screenshot, Notes, Activity, and side cards for State (Status and Priority selects), Visibility (public roadmap) and Reporter. Status, priority and roadmap changes (single or bulk) write an `admin_ticket_events` row in the same transaction. Saving notes writes none.

## Sub-features

- `admin-login`: the email and password form. 5 attempts/min per IP. A wrong password returns 401 "Invalid email or password".
- `inbox-list`: filters `?status=` (default `open`), `?kind=all|bug|feature`, `?q=` search, and `?sort=recent|votes`. Each row links to `/admin/tickets/<id>`.
- `inbox-bulk`: per-row checkboxes ("Select ticket "<title>"") or "Select all tickets on this page", then the "Mark as…" and "Priority…" selects (POST `/v1/admin/projects/:key/tickets/bulk`). Only "Closed" and "Won't fix" open a confirm dialog: `alertdialog "Close 1 ticket?"` with button "Close tickets", or `alertdialog "Mark 1 ticket as won't fix?"` with button "Mark won't fix". Every other status and every priority applies at once and clears the selection.
- `ticket-detail`: the sections listed above, with metadata rendered as JSON.
- `ticket-status` / `ticket-priority`: the Radix selects in the State card. Each PATCH writes `status_changed` or `priority_changed`.
- `ticket-notes`: the private notes textarea (placeholder "Private scratch space. Never shown to the reporter."), then "Save notes". It fills `tickets.notes` and writes no audit event.
- `ticket-roadmap`: the Visibility toggle. It writes `roadmap_toggled` and publishes the ticket at `/r/<key>`.
- `ticket-activity`: the event timeline with per-event undo.
- `project-switcher`: the "Project <name>" button in the sidebar.

## How to get to it (user POV)

- `http://localhost:38787/admin/` redirects to `/admin/login?redirectTo=...` when logged out.
- After login: the sidebar "Inbox", the "Kōe Admin" logo link, and a row click opens the ticket.
- The URL `/admin/tickets/<id>` goes straight to a ticket.
- "Sign out" in the sidebar footer.

## Driving it with control-koe

Preconditions:

- A fresh `$C launch` and `$C doctor` exits 0.
- At least one widget ticket exists (`$C widget bug ...` prints its `ticketId`).

- **Login.** Run `$C login`. The result has `loginStatus: 200`, a `url` under `/admin/?kind=all&status=open...`, and `adminSessionsRows: 1`. `dashboard-after-login.png` shows the inbox. Run `login` once per launch. The session cookie stays in the shared browser, so to get back to the dashboard later run `$C goto / --app dashboard`. A second `login` while signed in fails with "Login did not leave /admin/login." (product bug, https://github.com/Wifsimster/koe/issues/90).
- **Inbox.** Run `$C inbox --expect <ticketId>`. `api.status` is 200, and `expect.inApi` and `expect.visibleOnPage` are both true. `dashboard-inbox.png` shows the row with the bug glyph and "OPEN".
- **Detail.** Run `$C ticket <ticketId>`. `shows.title` and `shows.browserContext` are true; `shows.reproduction` is true when the report has steps (`widget bug --steps`), `null` otherwise. The full-page screenshot shows the metadata JSON.
- **Status change.** Run `$C ticket <ticketId> --set-status in_progress`. The result has `patchStatus: 200`, `statusAfter: "in_progress"`, and `auditEvents` holding `{kind: "status_changed", payload: {from: "open", to: "in_progress"}}`. Then `$C inbox --expect <ticketId>` fails under the default `--status open`, and passes with `--status all` or `--status in_progress`.
- **Bulk.** Run `$C goto "/?kind=all&status=all" --app dashboard`, then `$C click --role checkbox --name "Select ticket \"<title>\""` (the bar shows "1 selected"). `<title>` is read as a regex: escape its metacharacters, for example `--name "Select ticket \"Export CSV crashes \\(fake\\)\""`, or the click fails with "Locator matched nothing." while the snapshot shows the checkbox. The bulk comboboxes have no accessible name, so open one by its text: `$C click --text "^Mark as…$"`, then `$C click --role option --name "^In progress$"`. That applies at once, with no dialog. For "Closed", select the row again (the selection clears after each change), pick `--name "^Closed$"`, check `$C snapshot --selector '[role=alertdialog]'` for "Close 1 ticket?", then `$C click --role button --name "^Close tickets$"`. Read back with `docker exec koe-verify-pg psql -U koe -d koe -Atc "select kind, payload from admin_ticket_events where ticket_id='<id>'"`: one `status_changed` per step. This recipe is not scripted yet; prove each step with screenshots.
- **Notes.** On a ticket page, run `$C fill --placeholder "^Private scratch space" --value "fake note"`, then `$C click --role button --name "^Save notes$"`. `docker exec koe-verify-pg psql -U koe -d koe -Atc "select notes from tickets where id='<id>'"` returns the text, and the ticket's `admin_ticket_events` count does not change.
- **Logout.** Run `$C goto / --app dashboard`, then `$C click --role button --name "^Sign out$"`. The URL becomes `/admin/login?redirectTo=%2F` (`%2Foverview` once a second project exists, because `/` then redirects to `/overview`), and the `admin_sessions` count drops from 1 to 0: check `docker exec koe-verify-pg psql -U koe -d koe -Atc "select count(*) from admin_sessions"`.

## Gotchas

- The admin API mounts only when `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH` and `ADMIN_SESSION_SECRET` are all set. If `doctor` shows `adminApiMounted: false`, the env is wrong.
- Cookies are `Secure` by default. The harness sets `ADMIN_COOKIES_SECURE=false` because it runs on plain http. A real HTTPS deploy must not.
- Mutating admin routes pass `requireSameOrigin` (`Sec-Fetch-Site`). Drive them from the dashboard page, not from the host page origin.
- The page has two nested `<main>` landmarks (`SidebarInset` and `AppShell`). Use `body` or role queries, not `locator('main')`, or Playwright's strict mode throws.
- The inbox defaults to `status=open`, so a resolved ticket disappears from the default view.
- The "Last ping from" heartbeat shows "unknown origin" under the default same-origin embed: GETs carry no `Origin` header.
