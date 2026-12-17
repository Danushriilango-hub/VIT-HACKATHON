# CIVIC AI — Tamil Nadu Petition Dashboard — Complete Project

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
- Dashboard frontend with English/Tamil/Hindi language selector, charts, filters, districts, map controls, and a Copilot-inspired AI Chatbot popup.
- Register petitions and store them in SQLite.
- Manually change each petition to Not Started, In Progress or Successfully Completed.
- Status change history API.
- Shared data for users connected to the same server; the dashboard polls for new or changed petitions every five seconds.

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
The bundled 4,000-record dataset is synthetic demonstration data. District allocations and map locations are illustrative, not verified citizen petition origins or official government records. The map uses approximate district locations. The colourful chatbot popup answers from the dashboard's loaded petition data using local rules; it is not connected to a hosted AI model. Newly Added Petitions reads the same shared database and sorts by the server-side creation timestamp.

## Deployment
Deploy the entire folder to a Node.js host that supports persistent disk storage. Ensure `petitions.db` is on a persistent volume; ephemeral server filesystems can erase records during redeploys. For multiple application instances, replace SQLite with PostgreSQL.


## Chatbot and live petition updates
- Copilot-inspired popup with a colourful gradient header, chat bubbles, suggested questions, typing indicator, and conversation retained while the page remains open.
- The chatbot can summarize counts and statuses, find petition IDs, and answer district/department/recent-submission questions from loaded dashboard data. It is a local rule-based assistant, not a hosted generative AI model.
- Newly Added Petitions shows portal registrations from the shared database, newest first, and refreshes as server records change. The backend stores a creation timestamp separately from the last status-update timestamp.

This remains a demonstration prototype. Do not enter real citizen personal data or expose it publicly until the department approves hosting, authentication, access controls, audit logging, and security review.


## CIVIC AI petition translation
- Website-wide language switching has been removed; dashboard tabs and records remain in their default English interface.
- The separate **Petition Translation** tab lets an officer select one filed Petition ID and translate that petition into English, Hindi, Tamil, Telugu or Kannada.
- Translation is requested only for the selected petition and does not overwrite or modify the original petition record. The translation service requires an internet connection.
- The AI chatbot is available from a floating button at the bottom-right of the dashboard.
