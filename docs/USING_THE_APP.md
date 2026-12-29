# Using the PPP starter application

## Run it

The first MVP is a static, browser-based application. You can open `index.html` directly in a modern browser, or serve the repository folder with any simple static web server. It does not require a package installation, API key or paid service.

## Current functionality

- Add, edit and delete entries across seven life areas.
- Track planned, in-progress and completed status.
- Add optional due dates, notes and numeric amounts.
- Search and filter entries.
- View open, completed, overdue and goal counts on the overview.
- Export a JSON backup and import a previous PPP backup.
- Store entries locally in the current browser profile.

## Current limitations

- No user authentication or cloud database.
- No cross-device synchronisation.
- No automatic notifications or background reminders.
- No calendar, email, social network or banking integrations.
- No encryption layer for stored entries.
- The optional amount field is a simple numeric field, not a complete accounting or currency-conversion system.

## Data and privacy

Entries are saved in browser local storage. They do not automatically upload to GitHub or any server. Anyone who can use the same browser profile may be able to access them. Avoid entering sensitive personal or financial credentials. Export backups carefully and keep them private.

## Next engineering priorities

1. Add automated tests and improve accessibility checks.
2. Decide whether the first hosted version should remain local-first or use an optional authenticated backend.
3. Design secure authentication, encrypted transport and a user-controlled backup process before any cloud sync.
4. Add genuine reminder delivery only after permissions and delivery behaviour are clearly designed.
