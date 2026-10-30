# API Reference

This reference lists every route defined in `routes/api.php`, `routes/web.php` and `routes/auth.php`, verified against the controllers at upstream commit `4a17c20` (2026-04-08).

## Contents

- [Conventions](#conventions)
- [Authentication](#authentication)
- [Users](#users)
- [Sheets](#sheets)
- [Dependencies](#dependencies)
- [Files and folders](#files-and-folders)
- [PQRS](#pqrs)
- [Communications](#communications)
- [PDF generation](#pdf-generation)
- [Excel export](#excel-export)
- [Notifications](#notifications)
- [Profile](#profile)
- [QR generation](#qr-generation)
- [Web pages](#web-pages)
- [Error reference](#error-reference)

## Conventions

### Base URL and prefixes

| Prefix | Defined in | Authentication |
|---|---|---|
| `/api/...` | `routes/api.php` | Mixed. Each route states its own requirement |
| `/...` (no prefix) | `routes/web.php`, `routes/auth.php` | Session cookie |

Routes shown below without `/api` are web routes. The React interface uses both: it calls the web routes for the explorer, PDF builder, profile and authentication, and the `/api` routes for users, sheets, dependencies, PQRS and notifications.

### Authentication modes

1. **Session cookie (used by the web interface).** The `api` middleware group is prefixed with Sanctum's `EnsureFrontendRequestsAreStateful`, so a logged in browser session can call `auth:sanctum` routes. The axios client sends `withCredentials: true` and no bearer token.
2. **Bearer token.** `POST /api/login` returns a Sanctum personal access token. Send it as `Authorization: Bearer <token>`. Tokens do not expire. `POST /api/logout` deletes every token of the user.

### Role requirements

| Label used below | Meaning |
|---|---|
| Public | No authentication |
| Auth | Any authenticated user |
| Admin or Instructor | Spatie middleware `role:Admin\|Instructor` |
| Admin | Spatie middleware `role:Admin` |

Some controllers add their own role checks. These are listed under each endpoint. See [Roles and Permissions](Roles-and-Permissions).

### Response format

There is no single response envelope. The most common shapes are:

```json
{ "success": true, "message": "...", "data": {} }
{ "success": false, "message": "..." }
{ "error": "..." }
{ "data": {}, "message": "..." }
```

Validation failures return the standard Laravel `422` response with an `errors` object. Several controllers (folders, files, users update, user filter) answer with a redirect back (`302`) instead of JSON when something is wrong or when they succeed. Those endpoints are meant for the Inertia web interface. All human readable messages returned by the server are in Spanish.

### Error codes

See [Error reference](#error-reference).

---

## Authentication

### Token login

`POST /api/login` (Public)

| Field | Type | Rules |
|---|---|---|
| email | string | required, email |
| password | string | required |

Success `200`:

```json
{ "success": true, "token": "1|abc...", "user": { "id": 1, "name": "..." } }
```

Failure `401`: `{ "message": "Credenciales inválidas" }`.

This endpoint does not check `users.status`, so a `pending` or `rejected` user still receives a token. See [Known Issues](Known-Issues).

### Current user

`GET /api/me` (Auth). Returns `{ "user": { ..., "roles": [...], "sheet_numbers": [...] } }`. Only active sheets are included.

### Logout (token)

`POST /api/logout` (Auth). Deletes all tokens of the user. Returns `{ "message": "Logout exitoso" }`.

### Web authentication routes

These render Inertia pages or process form posts. They use the session and CSRF protection.

| Method and path | Access | Purpose |
|---|---|---|
| `GET /register`, `POST /register` | Guest | Registration. See below |
| `GET /login`, `POST /login` | Guest | Login |
| `GET /forgot-password`, `POST /forgot-password` | Guest | Send the password reset link by email |
| `GET /reset-password/{token}`, `POST /reset-password` | Guest | Set a new password |
| `GET /verify-email`, `GET /verify-email/{id}/{hash}`, `POST /email/verification-notification` | Auth | Email verification (Breeze) |
| `GET /confirm-password`, `POST /confirm-password` | Auth | Password confirmation |
| `PUT /password` | Auth | Change password |
| `POST /logout` | Auth | End the session |
| `GET /pqr/responder/{id}` | Public | Renders the `Comunication` page (response letter editor) |

`POST /register` fields:

| Field | Rules |
|---|---|
| type_document | required, string, max 50 |
| document_number | required, string, max 50, unique |
| name | required, string, max 255 |
| email | required, email, max 255, unique |
| role | required, `Aprendiz` or `Instructor` |
| technical_sheet_id | nullable, must exist in sheet_numbers |
| password, password_confirmation | required, confirmed, Laravel default password rules |

The new account always starts with status `pending`. A notification is sent to the reviewers (see [Roles and Permissions](Roles-and-Permissions#registration-and-approval)). The user is logged out and redirected to `/login` with an explanatory message.

`POST /login` blocks users whose status is exactly `pending` (Aprendiz and Instructor roles). Any other status, including `rejected`, is allowed to log in.

---

## Users

All routes below require authentication.

### List users

`GET /api/users` (Admin or Instructor)

- Admin: all users.
- Instructor: users that share at least one of the instructor's sheets, excluding users with the `Admin` role.

Response `200`: `{ "success": true, "data": [ { ...user, "roles": [...], "sheet_numbers": [...] } ] }`.

### Get one user

`GET /api/users/{id}` (Admin or Instructor)

Admin can read any user. Instructor can read only users with the `Aprendiz` role. Response `200` `{ "success": true, "data": {...} }`, or `404` `{ "success": false, "message": "Usuario no encontrado" }`.

### Filter users

`GET /api/users/search/filter` (Admin or Instructor)

Allowed query parameters: `name`, `email`, `document_number`. Each is matched with `LIKE %value%`. Parameters can be combined. Any other parameter, or no parameter, produces a redirect back instead of JSON. Non admin callers only see users with the `Aprendiz` role.

```
GET /api/users/search/filter?document_number=102030&name=andres
```

The filter `technical_sheet` that appeared in the original documentation is not accepted.

### Create user

`POST /api/users` (Admin)

| Field | Rules |
|---|---|
| type_document | required, string, max 50 |
| document_number | required, string, max 50, unique |
| name | required, string, max 255 |
| email | required, email, unique |
| password | required, string |
| status | required, `pending` or `active` |
| role | required, string. Any existing role name is accepted, including `Admin` and `Dependencia` |

Response `200`: `{ "success": true, "message": "Usuario creado correctamente", "data": {...} }`.

The original documentation said the role is automatically `Aprendiz`. That is not the case: the role is taken from the request.

### Update user

`PUT /api/users/{id}` (Admin or Instructor)

All fields are optional (`sometimes`):

| Field | Rules |
|---|---|
| type_document, name | string |
| document_number | string, unique ignoring the same user |
| email | email, unique ignoring the same user |
| role | `Aprendiz` or `Instructor`. Replaces all roles of the user |
| status | `pending` or `active` |
| sheet_numbers | array of sheet ids. Synchronizes the pivot table. An Instructor can only use their own sheets |
| dependency_id | nullable, must exist |
| password | string, hashed before saving |

An Instructor can only edit users that have the `Aprendiz` role. Failures in the permission checks answer with a redirect back. Success returns `{ "success": true, "message": "Usuario actualizado correctamente", "data": {...} }`.

### Delete user

`DELETE /api/users/{id}` (Admin or Instructor)

Deletes the user inside a transaction and deletes the caller's notifications that refer to that user. The controller does not check the role of the target user, so an Instructor can delete any user id (see [Known Issues](Known-Issues)). Response: `{ "success": true, "message": "Usuario eliminado correctamente" }` or `404`.

The route `PUT /api/users/status/{id}/{state}` described in the original documentation does not exist. Approval of new accounts is done with the notification endpoint (see [Notifications](#notifications)) or with `PUT /api/users/{id}` and a `status` field.

---

## Sheets

A sheet ("ficha") is a SENA training group. See the [Glossary](Glossary).

### List sheets

`GET /api/sheets` (Admin or Instructor)

Optional query parameter `active_only` (any value) limits the list to usable sheets (state not `Cancelada` or `Finalizada`).

```json
{ "success": true, "sheets": [ { "id": 1, "number": "3002085", "active": 1, "state": "Activa", "ventanilla_unica_id": 2, "apprentices_count": 12 } ] }
```

### Get one sheet

`GET /api/sheets/{id}` (Admin or Instructor)

The parameter is the primary key, not the sheet number. Response: `{ "success": true, "message": "Ficha encontrada exitosamente", "sheet": {...} }`. `404`: `{ "success": false, "message": "Ficha no encontrada" }`.

### Create sheet

`POST /api/sheets` (Admin)

| Field | Rules |
|---|---|
| number | required, numeric, unique |

Response `201`: the new sheet with its `dependencies`. In one transaction the server also:

1. Creates the dependency `Ventanilla Unica` and stores its id in `ventanilla_unica_id`.
2. Creates the folder for the current year (`department` = `Año`).
3. Creates the folder `Ventanilla Única` (code `000`) inside the year folder.

The original documentation showed a response with only `number` and `dependencies`. The real response is the complete sheet record plus its dependencies.

### Update sheet

`PUT /api/sheets/{id}` (Admin)

| Field | Rules |
|---|---|
| number | numeric |
| active | boolean |
| state | string |

Setting `active` to true deactivates every other sheet. Response: `{ "success": true, "message": "Ficha actualizada con éxito" }`. The request field is `number`, not `name` as the original documentation said.

### Delete sheet

`DELETE /api/sheets/{id}` (Admin)

Soft delete. Response: `{ "success": true, "message": "Ficha eliminada con exito" }` or `404`.

### Add a user to a sheet

`POST /api/sheets/add/user/{sheetNumber}/{userId}` (Admin or Instructor)

`{sheetNumber}` is the sheet number (for example `3002085`), `{userId}` is the user id.

| Status | Cause |
|---|---|
| 404 | Sheet or user not found |
| 500 | The target user has the `Admin` role |
| 403 | The caller is an Instructor who is not assigned to the sheet |
| 409 | The user already belongs to the sheet |
| 200 | `{ "success": true, "message": "Usuario agregado correctamente a la ficha" }` |

### Remove a user from a sheet

`DELETE /api/sheets/delete/user/{sheetNumber}/{userId}` (Admin)

Responses: `200` `{ "success": true, "message": "Usuario eliminado de la ficha con exito" }`, `404` if the sheet does not exist or the user does not belong to it.

### Sheets of the current instructor

`GET /api/sheetsNumber` (Admin or Instructor)

Returns the active sheets of the authenticated Instructor under the key `fichas`:

```json
{ "success": true, "message": "Fichas encontradas", "fichas": [ { "id": 1, "number": "3002085" } ] }
```

For any other role it returns `404` with `{ "success": false, "message": "El usuario no tiene fichas asignadas" }`. The original documentation listed this path without the `/api` prefix.

---

## Dependencies

A dependency is an organizational unit inside a sheet. See the [Glossary](Glossary).

| Method and path | Access | Purpose |
|---|---|---|
| `GET /api/dependency` | Admin or Instructor | List. An Instructor only sees dependencies of their sheets |
| `GET /api/dependency/{id}` | Admin or Instructor | One dependency with its sheet |
| `POST /api/dependency` | Admin or Instructor | Create |
| `PUT /api/dependency/{id}` | Admin or Instructor | Rename |
| `DELETE /api/dependency/{id}` | Admin or Instructor | Delete |
| `GET /api/dependencies` | Public route | Same controller as the list. Returns an empty list when the caller has no session |

List response: `{ "message": "Dependencias obtenidas exitosamente", "dependencies": [ { "id": 2, "name": "Ventanilla Unica", "sheet_number_id": 1, "sheet_number": {...} } ] }`.

### Create

| Field | Rules |
|---|---|
| name | required, string, max 255, unique within the same sheet |
| sheet_number_id | nullable, must exist. An Instructor can only use their own sheets |
| folder_code | nullable, string, max 255 |

Besides the dependency, the server creates a folder with the dependency name (department `sección`) inside the current year folder of the sheet. Response `200`: `{ "message": "Dependencia creada con exito", "dependency": {...} }`.

The code computes a fallback sheet id for the folder but stores the dependency with the raw `sheet_number_id` from the request. Send `sheet_number_id` explicitly.

### Rename and delete

- `PUT` requires `name` (same uniqueness rule). The dependency named `Ventanilla Unica` cannot be renamed (`403`).
- `DELETE` is refused for `Ventanilla Unica` (`403`). The folder created for the dependency is not deleted.

---

## Files and folders

The explorer is a web (session) feature. The same controller actions are also exposed under `/api` for a subset of routes. The web routes need only authentication. The `/api` routes need the Admin or Instructor role (except upload and folders-by-sheet, which need only authentication).

Unless stated otherwise, these routes answer with a redirect back (Inertia style) and not with JSON.

### Explorer page

`GET /explorer` (Auth, web)

| Query parameter | Meaning |
|---|---|
| sheet_id | Sheet to browse. Instructors and Aprendices must belong to it |
| folder_id | Current folder (must be active) |
| buscador | Search text, matched against folder and file names |
| dependency_id | Shows the files linked to non archived PQRS of the dependency (matched by `file_code`) |

Renders the `Explorer` page with the props `folders`, `files`, `allFolders`, `currentFolder`, `filters` and `permissionError`. Opening the root of a sheet creates the default folder tree for the current year when it does not exist yet.

### Create folder

`POST /folders` (Auth, web) and `POST /api/folders` (Admin or Instructor)

| Field | Rules |
|---|---|
| name | required, string |
| department | required, string. Level label such as `sección`, `Serie` |
| parent_id | nullable, must exist |
| folder_code | nullable, string |
| sheet_number_id | nullable, must exist. Inherited from the parent when omitted |

A root folder with a sheet is always treated as a year folder: its `department` is forced to `Año`, duplicates for the same sheet and year are rejected, and the default folder tree is created inside it. The original documentation omitted the required `department` field.

### Update folder

`PUT /folders/{folderId}` (Auth, web) and `PUT /api/folders/{folderId}` (Admin or Instructor)

Optional fields: `name`, `parent_id`, `folder_code`, `department`, `year`. When the change alters the hierarchy code, the names and paths of all files below the folder are rewritten.

### Upload files

`POST /folders/{folderId}/upload` (Auth, web) and `POST /api/folders/{id}/upload` (Auth)

Multipart form with `files[]`. Each file: required, any type, maximum 50 MB (`51200` KB). The web interface only offers PDF files.

For every file the server:

1. Computes a sequence: `max(files.file_code) + 1`, padded to three digits.
2. Computes the SHA256 of the file content and stores the full hash.
3. Names the file `{hierarchy code}-ENV-{year}-{sequence}-{hash10}-{original name}`.
4. Stores it in `storage/app/public/folders/{folderId}/` and creates the `files` row.

The response is a redirect back. The server does not detect duplicates by hash and does not check whether the target folder is active.

### Rename file

`PUT /files/{fileId}` (Auth, web). Body: `name` (required). Only files that use the `-ENV-` naming can be renamed. The extension is added when missing. The file on disk is moved to the new name.

### Download one file

`GET /folders/file/download/{id}` (Auth, web) and `GET /api/folders/file/download/{id}` (Admin or Instructor). Streams the file or answers `404`.

### Download as ZIP

`POST /folders/download-mixed-zip` (Auth, web) and `POST /api/folders/download-mixed-zip` (Admin or Instructor). Body: `folders` (array of ids), `files` (array of ids). The ZIP keeps the folder structure. It also includes trashed children because it does not filter by `active`.

### Move

`POST /folders/move-mixed` (Auth, web only). Body: `target_folder_id` (required), `folders`, `files`. Folders are re-parented. Files are renamed with the prefix of the target folder and moved on disk.

### Trash

| Method and path | Access | Purpose |
|---|---|---|
| `POST /folders/delete-mixed` and `POST /api/folders/delete-mixed` | Auth (web), Admin or Instructor (api) | Soft delete. Sets `active = false` recursively. Body: `folders`, `files` |
| `POST /folders/restore-mixed` | Auth, web only | Sets `active = true` recursively. Same body |
| `GET /folders/archived` | Auth, web only | JSON `{ "success": true, "folders": [...], "files": [...] }` of trashed items. Optional `sheet_id` |

### Folders of a sheet

`GET /api/folders-by-sheet?sheet_id=X` (Auth). Returns a JSON array of active folders of the sheet ordered by name, or an empty array when `sheet_id` is missing. Used by the response letter page to choose where to store the PDF.

### File fields

| Field | Description |
|---|---|
| name | Standardized visible name |
| file_code | Three digit sequence, for example `008` |
| hash | SHA256 of the content (64 characters for explorer uploads) |
| path | Path on the `public` disk |
| folder_id | Containing folder |

---

## PQRS

PQRS stands for Petitions, Complaints, Claims and Suggestions (see the [Glossary](Glossary)).

### List PQRS

`GET /api/pqrs` (Auth)

Query parameter `archived` (`true` or `false`, default `false`). Every call first archives all pending PQRS whose deadline has passed (see [Modules](Modules#pqrs)). Visibility depends on the role:

| Role | PQRS returned |
|---|---|
| Admin | All |
| Dependencia | Same dependency as the user, plus PQRS assigned to the user |
| Aprendiz | Same dependency as the user (and, in the inbox only, PQRS assigned to the user). Archived list is limited to the dependency |
| Instructor | PQRS of the instructor's sheets |

Response `200`: `{ "data": [ ... ], "message": "PQRs obtenidas exitosamente" }`. Each item includes `creator`, `responsible`, `dependency`, `attached_supports` and `sheet_number`.

### Create a PQR

`POST /api/pqrs` (Public route)

Multipart form:

| Field | Rules |
|---|---|
| sender_name | required, string, max 255 |
| description | required, string, max 1000 |
| affair | required, string, max 255 |
| request_type | required, `Peticion`, `Queja`, `Reclamo`, `Sugerencia` or `Otro` |
| document_type | required, `CC`, `TI` or `CE` |
| document | nullable, string, max 100 |
| email | nullable, email |
| number | required, string. Number of an active sheet |
| dependency_id | nullable, must exist. Defaults to the single window of the sheet |
| response_days | nullable, `10`, `15` or `30` |
| response_time | nullable, date, today or later. Cannot be sent together with `response_days` |
| attachments[] | nullable, files: pdf, doc, docx, jpg, jpeg, png, maximum 5 MB each |

Errors: `404` when the sheet is not found or not active, `404` when the sheet has no single window dependency, `422` when both `response_days` and `response_time` are sent. Response `201`: `{ "data": { ...pqr }, "message": "PQR creada exitosamente" }`.

Side effects for every attached PDF: a cover page with a QR code is merged into the file and a copy is saved in the explorer. Each attachment is registered in `attached_supports` with origin `REC` and the PQR id as radicado.

The web form that calls this endpoint (`GET /form`) requires login, even though the API route does not.

### Get one PQR with its thread

`GET /api/pqrs/{id}` (Public route). Returns `{ "data": {...}, "message": "..." }` with `comunications` and their attachments ordered by date. `404` when not found.

### List PQRS for an instructor

`GET /api/pqrs/instructor` (Auth). For an Instructor, returns a plain JSON array of non archived PQRS of the instructor's sheets. For other roles returns `{ "message": "PQRs obtenidas exitosamente" }` with no data.

### Update a PQR

`PATCH /api/pqrs/{id}` (Auth) and `PUT /api/pqrs/{id}` (Public route). Both call the same method.

| Field | Rules |
|---|---|
| response_days | `10`, `15` or `30`. Sets `response_time` to today plus that number of days |
| response_time | date after today |
| state | boolean |
| archived | boolean. Used to archive and unarchive |
| dependency_id | must exist. Regenerates the receipt PDF in the folder of the new dependency |
| responsible_id | must exist (user) |

There is no role check. Response `200`: `{ "message": "PQR actualizada exitosamente", "data": {...} }`. `404` when not found.

### Delete a PQR

`DELETE /api/pqrs/{id}` always returns `405` with `{ "message": "No está permitido eliminar PQRs" }`.

### Respond to a PQR

`POST /api/pqrs/{id}/respond` (Auth)

Allowed roles: `Admin`, or `Dependencia` when the PQR is assigned to the caller (`responsible_id`). Otherwise `403`.

| Field | Rules |
|---|---|
| response_message | required, string, min 10, max 2000 |
| response_status | optional, `responded` or `closed`. Default `responded` |

Marks the PQR as answered (`state = true`, `response_date = now`) and sends the response email to the creator or to the PQR email. `422` when the PQR is already `responded` or `closed`.

### Finalize a PQR

`POST /api/pqr/{id}/finalize` (Auth)

Allowed roles: `Admin`, or `Dependencia` of the PQR's dependency. Multipart body: `response_message` (required, min 10, max 2000) and `attachments[]` (pdf, doc, docx, jpg, jpeg, png, maximum 5 MB). Sets `response_status = closed`, creates a final communication with the attachments (origin value not set, default `pqr`) and sends the closing email. `422` when already closed.

### Data for the response letter

`GET /api/pqr/response-details/{id}` (Public route). Returns `{ "data": { "communication": {...}, "pqr": {...}, "dependency": {...} }, "message": "Detalles de respuesta obtenidos" }`. The latest communication is returned, or an empty object.

---

## Communications

A communication is a message in the thread of a PQR. A communication can carry a public reply link.

### Create a communication

`POST /api/pqr/{id}/comunicaciones` (Auth, any role)

| Field | Rules |
|---|---|
| message | required, string, min 10, max 2000 |
| requires_response | boolean. When true a reply link is generated |
| attachments[] | nullable, files: pdf, doc, docx, jpg, jpeg, png, maximum 5 MB. Stored with origin `ENV` |

Response `201`:

```json
{
  "data": { "id": 10, "message": "...", "attached_supports": [] },
  "message": "Comunicación enviada exitosamente",
  "response_url": "http://localhost:8000/api/pqr/responder/<uuid>",
  "pqr_status": "responded",
  "response_date": "2026-04-08T10:00:00.000000Z"
}
```

`response_url` is `null` when `requires_response` is false. The link expires after 7 days. The code that would email the link is commented out, so the URL is only returned in this response. The PQR is marked `responded`. `422` when the PQR is already `responded`.

### Archive or unarchive a communication

`PATCH /api/pqr/comunicaciones/{communicationId}/archive` (Auth). Toggles `archived`. Allowed for `Admin`, or `Dependencia` of the PQR's dependency (`403` otherwise). The unarchive branch has a defect (see [Known Issues](Known-Issues)).

### Get the reply form data

`GET /api/pqr/responder/{uuid}` (Public). Returns `{ "data": { "communication", "pqr", "dependency" }, "message": "..." }`. Errors: `404` link not valid, `410` link expired, `410` link already used.

### Submit a reply

`POST /api/pqr/responder/{uuid}` (Public)

| Field | Rules |
|---|---|
| message | required, string, min 10, max 2000 |
| attachments[] | nullable, files: pdf, doc, docx, jpg, jpeg, png, maximum 5 MB |

Creates a new communication in the thread and marks the link as used. Response `201`: `{ "data": {...}, "message": "Respuesta enviada exitosamente" }`. The same `404` and `410` errors as above apply.

---

## PDF generation

### Response letter with merged attachments

`POST /api/pdf/generate-response` (Auth)

Generates an official letter from the Blade template `pdf.template`, merges it with the supporting PDFs, stores the result and answers the citizen by email.

Libraries: `barryvdh/laravel-dompdf` (render the letter) and `webklex/laravel-pdfmerger` (merge with the support files).

Multipart fields:

| Field | Rules |
|---|---|
| pqr_id | required, must exist |
| folder_id | nullable, must exist. When present the PDF is also registered in the explorer |
| codigo, fecha, lugar | nullable, string. Header |
| tratamiento, nombres, cargo, empresa, direccion, ciudad | nullable, string. Recipient |
| asunto, saludo, texto | nullable, string. Content |
| firma_nombres, firma_cargo | nullable, string. Signature block |
| anexo, copia, redactor, transcriptor | nullable, string |
| footer_text, pie_pagina | nullable, string. Footer |
| logo_file, signature_file | nullable, image, maximum 2 MB |
| support_files[] | nullable, PDF files, maximum 10 MB each |

Process:

1. Rejects the PQR with `422` when its `response_status` is already `responded`.
2. Computes the next sent radicado (`getNextEnvConsecutive`).
3. Renders the letter (letter size, portrait) and merges the support PDFs.
4. Saves the file in `storage/app/public/pdf_responses/{prefix}-ENV-{year}-{radicado}-{hash8}.pdf`.
5. Registers an `attached_supports` row with origin `ENV`.
6. When `folder_id` is present, creates a `files` row in that folder.
7. Sets the PQR to `responded` and sends `PQRResponseMail` with the sent attachments.

Response `200`:

```json
{
  "message": "Respuesta enviada y PDFs fusionados exitosamente.",
  "pdf_url": "/storage/pdf_responses/110-ENV-2026-001-1a2b3c4d.pdf",
  "pqr_status": "responded"
}
```

Errors: `404` PQR not found, `422` already responded, `500` generation failure. The QR code in this letter is currently empty.

### Web PDF builder routes

| Method and path | Access | Purpose |
|---|---|---|
| `GET /create-pdf` | Auth | Page `CreatePDF`. Optional `folder_id` and `sheet_id` |
| `POST /generate-pdf` | Auth | Renders the template and downloads the PDF. Nothing is stored |
| `POST /generate-pdf-to-explorer` | Auth | Renders the template and stores it in the folder given by `folder_id` (required). Optional `sheet_id`, `document_type`, `footer_text`. Returns `{ "message", "folder_id", "sheet_id", "file": { "id", "name", "url" } }` |
| `POST /pdf/footer-preference` | Auth | Saves `footer_text` (maximum 2000) as the user's default footer |
| `POST /pdf/logo-preference` | Auth | Uploads the default logo of the user |
| `DELETE /pdf/logo-preference` | Auth | Resets the logo to the default |

Document types supported by the builder: letter, circular, act, report and certificate.

---

## Excel export

`GET /api/export` (Admin or Instructor). Downloads `pqrs_report_{YYYYMMDD_HHMMSS}.xlsx` with two sheets:

- `Recibidos`: PQRS with a received attachment linked to an explorer file. Columns include radicado, date, time, barcode (hash), dependency code and name, responsible and role, sender, email, type, subject, deadline, sent radicado and response date.
- `Enviados`: PQRS that have a sent attachment and a response date.

Validated query parameters: `trimester`, `year`, `from`, `to`, `archived`, `dependency_id`, `responsible_id`, `response_status` (`pending`, `responded`, `closed`), `direction`, `environment`. Only `from`, `to`, `archived`, `dependency_id`, `responsible_id` and `response_status` are applied, and only to the `Recibidos` sheet. The others are accepted and ignored. The web interface calls the endpoint without parameters ("Generar TRD" action in the explorer).

The report header is fixed text that names a municipal government instead of SENA and is not configurable.

---

## Notifications

All routes need authentication and only act on the notifications of the caller. The full list endpoint returns them newest first.

| Method and path | Response |
|---|---|
| `GET /api/notifications` | `{ "success": true, "notifications": [...] }` |
| `GET /api/notifications/filter/unread` | Same shape, unread only |
| `GET /api/notifications/filter/read` | Same shape, read only |
| `GET /api/notifications/{id}` | `{ "success": true, "notification": {...} }`, or `404` `{ "success": false, "message": "Notification not found" }` |
| `POST /api/notifications/{id}/mark-as-read` | `{ "success": true, "notification": {...} }`, or `404` with the message `Notificación no encontrada` |
| `PUT /api/notifications/update/{id}/{state}` | Changes the status of the user the notification refers to |

`state` must be `active`, `pending` or `rejected`, otherwise `400` with `Estado no permitido`. The response is `{ "success": true, "message": "Estado de usuario actualizado correctamente", "notification": {...} }`. This is how an Instructor or Administrator approves or rejects a registration.

Rules:

- Only the notifications of the authenticated user are accessible.
- No endpoint sets a read notification back to unread.
- The only notification class in use is `NewUserRegistered` (database channel only).

---

## Profile

| Method and path | Access | Purpose |
|---|---|---|
| `GET /profile` | Auth | Profile page |
| `PATCH /profile` | Auth | Update name and email |
| `DELETE /profile` | Auth | Delete the own account. Requires the current password |
| `POST /api/profile/photo` | Auth | Upload `profile_photo` (required, image, maximum 2 MB). Returns the stored URL |

---

## QR generation

`GET /api/qrcode` (Public route). Query parameters `url` and `file_name` (both required). Generates a 56 pixel PNG QR code for the URL and writes it to the storage directory. The original documentation described these values as a JSON body, but a GET request reads them from the query string. See [Known Issues](Known-Issues) for the path defect.

---

## Web pages

Inertia pages rendered by `routes/web.php`. All require login unless stated.

| Path | Page | Notes |
|---|---|---|
| `/` | Inbox | Received PQRS |
| `/outbox` | Outbox | Sent PQRS |
| `/archive` | Archive | Shown as "Vencidos" in the menu (expired PQRS) |
| `/explorer` | Explorer | File explorer and trash |
| `/electronic-index` | ElectronicIndex | Table of files of a sheet, year and dependency |
| `/create-pdf` | CreatePDF | Document builder |
| `/form` | Form | Create a PQR (login required) |
| `/notifications`, `/notifications/aprendiz`, `/notifications/{id}` | Notifications | Notifications and registration requests |
| `/users/aprendiz`, `/users/instructor` | Users | User management |
| `/sheets` | Sheets | Sheet management. The `roleCheck` middleware redirects Aprendices to `/archive` |
| `/dependencies` | Dependencies | Dependency management |
| `/profile` | Profile settings | |
| `/pqr/responder/{id}` | Comunication | Public. Response letter editor |

---

## Error reference

| Code | Typical message (Spanish, as returned) | Cause |
|---|---|---|
| 401 | `Credenciales inválidas` / `No autenticado` | Wrong login or missing authentication |
| 403 | `No autorizado`, `No tienes permisos sobre esta ficha` | The role is not allowed for the action |
| 404 | `PQR no encontrada`, `Ficha no encontrada`, `Usuario no encontrado` | The id does not exist |
| 405 | `No está permitido eliminar PQRs` | PQRS cannot be deleted |
| 409 | `Este usuario ya está asignado a esta ficha` | Duplicate sheet membership |
| 410 | `Este enlace de respuesta ha expirado` / `ya fue utilizado` | The reply link passed its 7 days or was already used |
| 422 | Laravel validation errors, `Esta PQR ya fue respondida` | Invalid input or the PQR is already answered |
| 500 | `Error al generar la respuesta: ...` | Failure in PDF generation, disk permissions or the database |
