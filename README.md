# Gate-1 link — deploy guide

`https://<site>/gate-1/` opens the **Gate-1 app directly** (login page, then the gate). The launcher / Apps page is never shown.
Only users who have the **Gate-1 app right** can log in on this link; every guard uses his **own Emp Code + PIN**, so entries, PIN checks and approvals carry his name.

## Files in this folder (upload the whole folder)

| File | What it is |
|---|---|
| `index.html` | Login page of this link (goes straight into the gate when a guard is already logged in here) |
| `gate_1.html` | The Gate-1 app (a copy of the normal page; shared files are read from `../`) |
| `gate-entry-core.js` | Link layer: login helpers, offline guard login, "this session belongs to this gate's link" |
| `sso-gate-link.js` | `sso-gate.js` whose "go to login" goes to `index.html` |
| `sql/GATE_LINK_MIGRATION.sql` | Server part (one file for both gates, same as `../sql/GATE_LINK_MIGRATION.sql`) |

The folder must sit **next to `launcher.html`** on the site (it reads `../offline-sync.js`, `../tw/…` and the other shared files from there).

## Deploy

1. **SQL (Supabase SQL Editor):** run `sql/GATE_LINK_MIGRATION.sql` once (idempotent; it serves both links).
2. **Upload** this folder next to `launcher.html`. The link is `https://<site>/gate-1/`.
3. **Rights:** Admin Panel › Users › Apps: switch **Gate-1** ON for each guard of this gate. Without it the login says "You do not have access to Gate-1". The Admin has every right.
4. Give the guards the link (bookmark it, or Chrome ⋮ › Add to Home screen while on the page).

## How it works

- Login (`gate_link_login`) checks the Emp Code + PIN and the gate's app right **on the server**, then creates the guard's own ERP session limited to this gate's app (nothing else opens with it). 5 wrong PINs for one Emp Code = locked for 10 minutes.
- The session is kept in the browser (30 days, like every ERP session). The gate's **Log out** = the next guard logs in on the same link (his gate entries stay on the phone).
- A session made on the other gate's link is refused here: the login page shows again.
- **Offline:** a guard who logged in on this phone before can log in again without internet for 7 days (his PIN is kept as a salted SHA-256, `OFFLINE_LOGIN` in `gate-entry-core.js`).

## Notes

- Opening this link on a browser where someone is logged in through the launcher replaces that browser's login (use gate phones for the gate links).
- Clearing Chrome's site data removes the login and any gate entries not yet sent to the server.
- Regenerate after changing the gate pages: `node make-tw.js` (if needed) → `node make-gate1.js` → `node make-gate-links.js`.
