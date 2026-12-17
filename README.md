Includes the dashboard frontend and a Node.js/Express + SQLite backend. Petition status changes and new submissions are stored centrally on the server.

## Requirements
- Node.js 20+ and npm

## Run locally
```bash
npm install
npm start
```
Open http://localhost:3000. On first launch, the dashboard imports its embedded demonstration records into `petitions.db`. Keep that database file backed up.

## Features
- Dashboard frontend with English/Tamil/Hindi language selector, charts, filters, districts, map and Ask AI tab.
- Register petitions and store them in SQLite.
- Manually change each petition to Not Started, In Progress or Successfully Completed.
- Status change history API.
- Shared data for users connected to the same server.

## API
- `GET /api/health`
- `GET /api/petitions` (optional `status`, `district`, `department`, `q`)
- `POST /api/petitions`
- `POST /api/petitions/bulk` (initial import/admin)
- `PATCH /api/petitions/:id/status` with `{ "status":"In Progress", "changedBy":"officer-01" }`
- `GET /api/petitions/:id/history`

## Configure write protection
For local testing, write endpoints are open. Before sharing beyond a trusted local network, set an API key and add an authenticated officer sign-in flow. Example (PowerShell):
```powershell
$env:ADMIN_API_KEY="replace-with-a-long-random-secret"
npm start
```
The frontend must then send this key in the `x-admin-key` header; configure it only in a secure server-side officer login flow, not as a public constant in the HTML. For production, implement individual officer accounts, role-based access, HTTPS, rate limiting, backups, audit retention and security review. Do not expose the bulk import route publicly.

## Important data note
The bundled 4,000-record dataset is synthetic demonstration data. District allocations and map locations are illustrative, not verified citizen petition origins or official government records. The map uses approximate district locations. Ask AI currently answers from the dashboard's loaded data using local rules; it is not a hosted AI service.

## Deployment
Deploy the entire folder to a Node.js host that supports persistent disk storage. Ensure `petitions.db` is on a persistent volume; ephemeral server filesystems can erase records during redeploys. For multiple application instances, replace SQLite with PostgreSQL.


## Additional Clerk Desk workflows
The enhanced dashboard adds Live Triage (transparent keyword rules), Officer Queue, Escalation Monitoring, Citizen Petition Tracking, District Issues Explorer, and Operational Analytics. Existing Tamil Nadu tabs, district explorer, multilingual base interface, map, SQLite API, and manual petition status controls are retained. Triage suggestions are not a hosted AI service and must be verified by an officer. Escalation flags are advisory only.

This remains a demonstration prototype. Do not enter real citizen personal data or expose it publicly until the department approves hosting, authentication, access controls, audit logging, and security review.
