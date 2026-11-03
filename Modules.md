# Modules

This page describes what each functional module of GeDocs actually does today. It was verified against upstream commit `4a17c20` (2026-04-08). Endpoint details are in the [API Reference](API-Reference), roles in [Roles and Permissions](Roles-and-Permissions) and the tables in the [Data Model](Data-Model).

The user interface is in Spanish only. Menu labels are quoted as they appear, with the English meaning in parentheses. Screenshots were taken from a running instance with local test data on 2 November 2026. All of them, plus the original [Figma mockups](https://www.figma.com/design/CivbQzrHOjt1lqVruvMF9x/Gesti%C3%B3n-Documental?node-id=390-519&t=BLVE68lb8aMjBG7q-0), are collected on the [Screenshots](Screenshots) page.

## Contents

- [Authentication and registration](#authentication-and-registration)
- [User management](#user-management)
- [Sheets](#sheets)
- [Dependencies](#dependencies)
- [File explorer](#file-explorer)
- [Electronic index](#electronic-index)
- [PQRS](#pqrs)
- [PDF builder and response letters](#pdf-builder-and-response-letters)
- [Excel export](#excel-export)
- [Notifications](#notifications)
- [User profile](#user-profile)
- [Scheduled task](#scheduled-task)
- [Not implemented](#not-implemented)

## Authentication and registration

- Login and registration are Breeze based Inertia pages (`resources/js/Pages/Auth`). Password reset and email verification use the standard Breeze flow.
- Registration is open to the roles Aprendiz and Instructor. New accounts are `pending` until approved (see [Roles and Permissions](Roles-and-Permissions#registration-and-approval)).
- The interface authenticates with the session cookie. A separate token login (`POST /api/login`) exists for API clients.
- Password reset emails use Laravel's default notification. With `MAIL_MAILER=log` (the value in `.env.example`) emails are written to the log and not delivered.

![Login](images/hu001-login.png)

*Login ("Iniciar sesion").*

<details>
<summary>Registration and password recovery</summary>

![Registration](images/hu001-register.png)

*Registration. The role selector offers Aprendiz and Instructor; an Aprendiz also chooses a sheet.*

![Forgot password](images/hu001-forgot-password.png)

*Password recovery.*

</details>

## User management

Pages: "Aprendices" (apprentices) and "Instructores" (instructors), under the profile settings menu (`/users/aprendiz`, `/users/instructor`).

- Search by name, email or document number, list, detail panel, edit and delete.
- An Instructor can edit only apprentices of their own sheets. An Admin manages both groups.
- Approving a registration is done from the Notifications page, not from the user list.

![Apprentices list](images/hu002-users-list.png)

*"Lista de Aprendices" with the status of each user.*

## Sheets

Page: "Fichas" (`/sheets`), visible to Admin. A sheet is identified by its number.

- Creating a sheet also creates its single window dependency ("Ventanilla Unica"), the folder of the current year and the folder "Ventanilla Única" inside it.
- Sheets are soft deleted. The `state` field (`Activa`, `Cancelada`, `Finalizada`) decides whether a sheet is usable.
- Users (instructors and apprentices) are linked to sheets through the pivot table.
- Setting a sheet's `active` flag to true clears the flag on every other sheet.

![Sheets list](images/hu003-sheets.png)

*"Lista de Fichas" (Admin).*

## Dependencies

Page: "Dependencias" (`/dependencies`), visible to all roles.

- A dependency belongs to one sheet. Creating a dependency also creates a folder with its name inside the current year folder.
- "Ventanilla Unica" is protected against renaming and deletion.
- A dependency is the destination of PQRS and the owner scope for `Dependencia` and `Aprendiz` users.

![Dependencies](images/hu004-dependencies.png)

*"Dependencias": every sheet has its own "Ventanilla Unica".*

## File explorer

Page: "Explorador" (`/explorer`).

### Navigation

1. Select a sheet from "Mis Fichas" (my sheets).
2. Select a year ("Periodos Anuales"). Creating a year ("Crear Nuevo Año") generates the default folder tree.
3. Browse folders. A folder tree drawer and breadcrumb are available. Search, a dependency filter and a list or grid toggle are in the toolbar. The "Carpetas" tree panel starts collapsed and opens with the circular arrow button.

![Yearly periods of a sheet](images/hu005-yearly-periods.png)

*"Periodos Anuales" of a sheet.*

![Explorer toolbar](images/hu009-explorer-toolbar.png)

*Year folder in list view with the toolbar and the "Acciones" button.*

### Default folder tree

`FolderStructureService` creates 63 folders per year: 3 sections, 2 subsections, series and subseries (acts, circulars, reports, petitions, contracts, and so on). They are ordinary rows of the `folders` table with a `department` label. There are no separate series or subseries tables and no editable catalog.

![Folder tree with series and subseries](images/hu005-folder-tree.png)

*The "Carpetas" panel with sections, series and subseries expanded.*

### Upload and naming

- Drag and drop or button upload. The upload dialog accepts PDF files. The server accepts any type up to 50 MB per file.
- The stored name is `{hierarchy code}-ENV-{year}-{sequence}-{hash10}-{original name}`. The sequence is a global counter and the hash is the SHA256 of the content.
- Duplicate detection by hash is not implemented. Conversion to PDF/A is not implemented.

![Upload dialog](images/hu006-upload-modal.png)

*"Subir archivos".*

![Uploaded file](images/hu006-file-uploaded.png)

*Result: `201-ENV-2026-001-c2c6196690-sample-report.pdf`, code `001` and the short hash `[c2c61966]`.*

### Selection and actions

- Multiple selection: Shift plus click, or the "Selección múltiple" checkbox. Ctrl plus click is not supported.
- The three dots menu of an item has "Descargar" (download), "Detalles" (details), "Editar" (rename), "Mover" (move) and "Mover a la papelera" (move to trash).
- The "Acciones" menu has "Nueva Carpeta", "Subir Archivo", "Crear PDF" and "Generar TRD" (Excel export).
- Files open in a new browser tab. There is no embedded PDF viewer. PDF thumbnails are used only inside PQR attachments.
- There is no right click context menu.
- Create, rename, move and trash actions are shown to Admin and Instructor only.

![Item menu and selection bar](images/hu009-file-menu.png)

*Item menu of a selected file.*

<details>
<summary>More screenshots</summary>

![Acciones menu](images/hu003-explorer-actions.png)

*"Acciones": Nueva Carpeta, Subir Archivo, Crear PDF and Generar TRD.*

![File details](images/hu009-file-details.png)

*"Detalles" of a file.*

</details>

### Trash

"Papelera" lists inactive folders and files. Deleting is logical (`active = false`) and recursive. Restoring reverses it. A trashed file produces no deletion record or act. Moving an item to the trash asks for confirmation ("Confirmar Eliminación").

![Trash](images/hu010-trash.png)

*"Archivo / Papelera" with a trashed file and the restore button.*

### Download

Single files and ZIP archives of mixed selections. The ZIP keeps the folder structure.

![Selection bar](images/hu013-selection-bar.png)

*Selection bar with the trash, download and more options buttons.*

## Electronic index

Page: `/electronic-index`, reached from the "Indice" link inside a dependency folder.

It is a frontend only table: it reads the same data as the explorer for a sheet, year and dependency folder and shows file code, hash and metadata with download and trash actions. There is no dedicated controller, table or export.

To build the table the interface walks the whole folder tree of the year and requests the explorer data once per folder. With the default tree of 63 folders per sheet the page showed "Cargando archivos..." for close to a minute in the test environment (see [Known Issues](Known-Issues)).

![Electronic index](images/hu009-electronic-index.png)

*"Indice Electrónico" of the dependency Recursos Humanos.*

## PQRS

PQRS are petitions, complaints, claims and suggestions submitted by citizens or users. Pages: "Bandeja de Entrada" (inbox, `/`), "Enviados" (sent, `/outbox`), "Vencidos" (expired, `/archive`) and the creation form (`/form`).

The inbox lists the PQRS that are not archived and have not been answered. "Enviados" lists the PQRS whose `response_status` is `responded` or `closed`. "Vencidos" lists the archived ones. All three use the same list endpoint (`GET /api/pqrs`) and filter in the browser.

![Inbox](images/hu008-inbox-filters.png)

*"Bandeja de Entrada" with search, request type chips, month and sheet or dependency filter.*

![PQR reader panel](images/hu008-pqr-reader.png)

*Reader panel of a PQR.*

![Outbox](images/hu008-outbox.png)

*"Bandeja de Salida" ("Enviados"): answered and closed requests.*

### Lifecycle

1. **Creation.** `POST /api/pqrs` or the form at `/form`. The PQR is linked to an active sheet and by default to the single window dependency of that sheet. The citizen may choose a dependency. The form includes consent text for personal data (Law 1581 of 2012).
2. **Receipt.** Every attached PDF gets a cover page with a QR code and is copied into the explorer. A "Constancia de Recibido" (receipt) PDF is generated when a dependency is assigned.
3. **Assignment.** Admin or Instructor selects a dependency and a deadline of 10, 15 or 30 days from the reader panel ("Asignar fecha límite" button). The deadline is shown with colors: more than 80 percent of the time left is green, 40 to 80 percent is yellow, below 40 percent is red, and past due shows "Vencida". The percentage is the remaining time divided by the number of days chosen (`response_days`); the creation date is used only when that number is missing. The "Asignar fecha límite" button is shown only while the PQR has no deadline.
4. **Response.** The reader panel opens the response letter editor (`/pqr/responder/{id}`). `POST /api/pdf/generate-response` builds the letter, merges the supporting PDFs, stores it, assigns a sent radicado and emails the citizen.
5. **Alternative responses.** `POST /api/pqrs/{id}/respond` and `POST /api/pqr/{id}/finalize` exist in the API (text response and closing) but are not called by the current interface.
6. **Archive.** A PQR is archived manually (`archived = true`) or automatically (see [Scheduled task](#scheduled-task)).

![Deadline colors](images/hu007-deadline-colors.png)

*Deadline colors in the inbox (green, yellow, red) and a request without deadline ("Sin asignar").*

<details>
<summary>More screenshots</summary>

![Deadline menu](images/hu007-deadline-menu.png)

*Deadline menu: 10, 15 or 30 days.*

![Dependency selector](images/hu004-dependency-selector.png)

*Dependency selector of the reader panel.*

![Expired section](images/hu007-expired-section.png)

*"Vencidos": archived requests.*

![PQR form](images/hu008-pqr-form.png)

*"Diligenciar PQRS" form (login required).*

</details>

### Communications

A communication is a message in the PQR thread. `POST /api/pqr/{id}/comunicaciones` can generate a public reply link valid for 7 days. The email that would send the link is disabled in the code, so the link is only returned in the API response. The page that opens the link (`/pqr/responder/{id}`) is public, but the final submit of the letter requires login.

### Visibility

See the role table in [Roles and Permissions](Roles-and-Permissions#capability-matrix).

### Statuses

`response_status` is `pending`, `responded` or `closed`. `state` is true once answered. `archived` hides the PQR from the inbox.

## PDF builder and response letters

Page: "Crear PDF" (`/create-pdf`), reached from the explorer "Acciones" menu.

- Document types: letter, circular, act, report and certificate ("carta", "circular", "acta", "informe", "constancia").
- The user can store a default logo and default footer text, saved on the user record.
- The result is saved in the chosen explorer folder with the standard name format.
- A response letter for a PQR uses the same template, always as a letter, and is merged with supporting PDFs.

![PDF builder](images/hu012-create-pdf.png)

*"Crear PDF" with the document type selector, "Editar pie de pagina" and "Generar PDF".*

![Response letter editor](images/hu012-response-letter.png)

*Response letter editor of a PQR (full page screenshot).*

## Excel export

"Generar TRD" in the explorer downloads an Excel file with the sheets "Recibidos" (received) and "Enviados" (sent). The name suggests a retention schedule (TRD), but the content is a PQRS register. See the [API Reference](API-Reference#excel-export) for columns and filters.

![Generar TRD in the Acciones menu](images/hu003-explorer-actions.png)

*The "Generar TRD" button is the last entry of the "Acciones" menu.*

## Notifications

- Bell dropdown in the header and the page `/notifications`. Visible to Admin and Instructor.
- The only notification generated by the system is "new user registered" (database channel).
- There are no notifications for approaching deadlines, successful uploads, generated documents or role changes, and users cannot configure notification frequency.
- Emails: `PQRResponseMail` is sent when a PQR is answered. Password reset and verification emails come from Laravel.

![Notifications](images/hu011-notifications.png)

*Notifications of an Instructor with a pending "Nuevo Aprendiz" request.*

<details>
<summary>More screenshots</summary>

![Access request](images/hu011-notification-detail.png)

*"Solicitud de Acceso" with "Aceptar" and "Rechazar".*

![Response email](images/notification-email.png)

*Response email received by the citizen. The sender name comes from `APP_NAME` (it shows "Laravel" until it is changed).*

</details>

## User profile

Page: `/profile`. Update name and email, change password, upload a profile photo and delete the account.

## Scheduled task

The command `pqrs:auto-archive-expired` archives every PQR that is not archived, still `pending` and past its deadline. It is scheduled every ten minutes in `routes/console.php` and is also executed every time the PQR list endpoints are called. For the schedule to run on a server, the Laravel scheduler must be started (see [Getting Started](Getting-Started#scheduler)).

## Not implemented

The original documentation and user stories describe the following features. They do not exist in the code. The status per acceptance criterion is in [User Stories](User-Stories).

- Conversion of uploaded files to PDF/A.
- Duplicate detection by hash on upload.
- Automatic generation of acts on deadline expiration or on document deletion.
- Deadlines on folders or sheets and automatic blocking of uploads after expiration.
- Change history or audit log of users.
- Series and subseries as separate configurable entities.
- A database locked, unique consecutive radicado.
- "Return to single window" action for PQRS.
- Notifications for deadlines and uploads, and user configurable notifications.
- Internationalization, language switch and dark mode.
