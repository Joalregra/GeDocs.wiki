# Requirements Traceability

This page replaces the "Architecture Backlog", "Implemented User Stories" and "Impact on Security, Performance and Availability" sections of the original wiki. It records which architecture and requirement items are really delivered and what the code does today for security, performance and availability. It was verified against upstream commit `4a17c20` (2026-04-08).

## Architecture backlog

| Item | Original claim | Verified status | Notes |
|---|---|---|---|
| Entity relationship model | Done | Done | See the [Data Model](Data-Model). There are no tables for series, subseries, acts, audit or deadlines, which the original diagram and stories imply |
| External notification service (email) | Done | Partial | Emails use Laravel Mail with the SMTP settings of `.env`. `MAIL_MAILER=log` by default. Only the PQR response email and the Laravel account emails exist. The email that would deliver reply links is commented out in the code |
| Component diagrams | Done | Needs update | The existing component and implementation diagrams include PDF/A conversion, acts, NAS storage and audit components that do not exist. See [Architecture](Architecture) for the real components |
| Glossary of technical terms | Done | Done | Merged into the [Glossary](Glossary) |

## User story status

The detail per acceptance criterion is on the [User Stories](User-Stories) page.

| Story | Module | Overall status |
|---|---|---|
| HU001 | Registration, authentication and password recovery | Implemented, with one partial criterion (role based redirection) |
| HU002 | User and role management | Partial. No audit history, no permissions, no user export |
| HU003 | Sheets and instructor management | Implemented, except deletion restrictions |
| HU004 | Dependencies (series and subseries) | Partial. Series and subseries are folder labels, not dependencies |
| HU005 | Hierarchical folder structure | Implemented with a fixed default template. Series are labels |
| HU006 | Document upload and classification | Partial. No duplicate detection, no PDF/A, no deadline validation |
| HU007 | Deadlines and acts | Partial. PQRS deadlines and color codes work. Acts and blocking are missing |
| HU008 | PQRS management | Mostly implemented. No return to single window, no read status |
| HU009 | Document search and download | Partial. Simple search, ZIP download. No advanced filters or embedded viewer |
| HU010 | Document deletion and restoration | Partial. Trash and restore work. No deletion act |
| HU011 | Notifications and automation | Mostly not implemented. Only the "new user registered" notification exists |
| HU012 | Automatic acts and radicados | Mostly not implemented. Radicados are computed without locking |
| HU013 | Document download | Implemented, except PDF/A |

## Security, performance and availability observations

The original wiki listed one aspirational line per story (for example "High availability of login and recovery" or "Efficient folder tree"). Those statements were not backed by measurements or code. The table below records what the code does today. Defects and recommendations are in [Known Issues](Known-Issues).

| Area | Security | Performance | Availability |
|---|---|---|---|
| Authentication | Password hashing, session regeneration on login, Breeze login rate limiting, pending accounts refused at the web login. Token login does not check the account status. Tokens never expire | Session based, no extra work per request | Depends on the single application and database instance |
| Users and roles | Role middleware on the API. No audit trail. Instructors can delete any user id | List endpoints return all rows without pagination | Not applicable |
| Sheets and dependencies | Writes restricted to Admin (sheets) and Admin or Instructor (dependencies). Soft delete for sheets | Small tables, no pagination | Not applicable |
| Explorer and files | Web routes need only login. Sheet scoping is applied when browsing, not on write routes. Files are stored on a public disk and are reachable by URL. SHA256 is stored but never verified | The sequence uses `max(file_code)` on each upload. Folder tree and file lists are loaded without pagination. ZIP is built in the request | Local disk storage. No replication or backup in the code |
| PQRS | Validation of input and attachments (type and 5 MB). Several endpoints are public (see [Known Issues](Known-Issues)) | The PQR list endpoint also writes to the database (auto archive) on every call | Public creation endpoint keeps working without login |
| PDF generation | Image uploads limited to 2 MB, support PDFs to 10 MB | Rendering and merging run inside the HTTP request and use a temporary file | A failure returns `500` and no retry exists |
| Excel export | Admin and Instructor only | Exports all matching rows in one synchronous request | Not applicable |
| Notifications and email | Notifications are scoped to the owner. Emails are sent inside the request | Synchronous. A slow SMTP server delays the response | In `respond` a failed email is logged and ignored. In `finalize` and in the response letter generation a mail failure makes the request fail with `500` |
| Scheduler | Not applicable | Runs every ten minutes without overlapping | Requires `schedule:work` or a cron entry. The same archiving also runs on each PQR list call |
