# User Stories

This page keeps the thirteen original user stories (HU001 to HU013) as the requirements of the project and adds the verified implementation status of every acceptance criterion. It was verified against upstream commit `4a17c20` (2026-04-08). The original wiki marked every story as "Implemented"; this page replaces that claim with a status per criterion.

## How to read this page

| Status | Meaning |
|---|---|
| Implemented | The behavior exists in the code and matches the criterion |
| Partial | Part of the criterion exists, or it exists with a different behavior. The note explains the difference |
| Not implemented | Nothing in the code provides it |

"Learner" in the original stories is called `Aprendiz` in the code and in the interface. The original per-story checklist (Independent, Negotiable, Valuable, Estimable, Small, Verifiable) was identical in every story and is not repeated here.

## Summary

| Story | Title | Criteria implemented | Partial | Not implemented |
|---|---|---|---|---|
| HU001 | Registration, authentication and password recovery | 3 | 1 | 0 |
| HU002 | User and role management | 2 | 3 | 2 |
| HU003 | Sheets and instructor management | 3 | 1 | 1 |
| HU004 | Dependencies (series and subseries) | 3 | 2 | 2 |
| HU005 | Hierarchical folder structure | 2 | 2 | 0 |
| HU006 | Document upload and classification | 1 | 3 | 3 |
| HU007 | Deadlines and acts | 3 | 2 | 2 |
| HU008 | PQRS management | 5 | 4 | 1 |
| HU009 | Document search and download | 2 | 4 | 0 |
| HU010 | Document deletion and restoration | 0 | 4 | 0 |
| HU011 | Notifications and automation | 1 | 1 | 5 |
| HU012 | Automatic acts and radicados | 0 | 4 | 3 |
| HU013 | Document download | 2 | 2 | 0 |

The platform in practice delivers the document explorer, the PQRS workflow (create, assign, respond, archive), sheet and user administration, and PDF generation. The regulatory automation described in the stories (PDF/A, acts, deadline blocking, audit history) is not implemented. See [Known Issues](Known-Issues) and [Modules](Modules#not-implemented).

---

## HU001 Registration, authentication and password recovery

Responsible: Lydia Sierra.

As a user, I want to register, log in and recover my password to securely access the system.

<!-- Screenshot placeholder: images/hu001-login.png (login screen: "Iniciar sesion" form with email, password, "Registrarse" button and password recovery link) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Registration with data and role validation | Implemented | `Auth/RegisteredUserController`. Roles `Aprendiz` and `Instructor` only. Fields: document type and number, name, email, role, sheet, password. Duplicate email and document number are rejected |
| Login with role based redirection | Partial | Every role is redirected to `/`. Pending accounts are refused. Only `GET /sheets` redirects Aprendices to `/archive` |
| Password recovery by email | Implemented | Breeze flow (`forgot-password`, `reset-password/{token}`). Delivery needs SMTP, since `MAIL_MAILER=log` by default |
| Clear error messages and persistent session | Implemented | Spanish messages, session based authentication |

Corrections to the original notes: the registration form asks for a sheet, not a dependency. "Single Window" is not a role. Authentication is built on Laravel Breeze.

---

## HU002 User and role management

Responsible: Julio Alexis Hoyos.

As an administrator, I want to create, edit, delete and assign roles to users to control access and responsibilities within the system.

<!-- Screenshot placeholder: images/hu002-inbox.png (inbox screen: request list on the left, reader panel on the right, with the "Asignar fecha limite" button) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| User CRUD with the roles User, Instructor, Learner, special roles (Single Window, Treasury), Administrator | Partial | The roles are `Admin`, `Instructor`, `Aprendiz`, `Dependencia`. Single Window and Treasury roles do not exist. The interface lists, edits and deletes users. Creation by an administrator exists only in the API (`POST /api/users`) |
| Permission assignment and access validation | Partial | Roles only. No permissions are defined (see [Roles and Permissions](Roles-and-Permissions)) |
| Change history tracking | Not implemented | No audit or history table |
| Search filters and universal search bar | Implemented | Search by name, email and document number (`GET /api/users/search/filter`) |
| Activation and deactivation of users | Partial | Status `pending` and `active` through approval or user update. A `rejected` value exists but is not enforced at login |
| Export user list to Excel | Not implemented | The only Excel export is the PQRS register |
| Deletion of users or sheets | Implemented | `DELETE /api/users/{id}`, `DELETE /api/sheets/{id}` (soft delete) |

Corrections to the original notes: the story text mentions a prototype of the inbox, which belongs to HU008. Users are managed from the settings menu, not from the dashboard.

---

## HU003 Sheets and instructor management

Responsible: Sebastian Castellanos and Juan Manuel Velez.

As an administrator, I want to create, edit and delete sheets and assign instructors to organize the training system by groups.

<!-- Screenshot placeholder: images/hu003-explorer.png (explorer with "Mis Fichas" panel, year folder, "Acciones" menu showing Nueva Carpeta, Subir Archivo, Crear PDF, Generar TRD) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Complete CRUD of sheets with validation | Implemented | `SheetController`, Admin only. Number must be numeric and unique |
| Assignment of one or more instructors per sheet | Implemented | `POST /api/sheets/add/user/{number}/{userId}` and `sheet_numbers` in the user update |
| View apprentices by sheet | Partial | Each sheet returns `apprentices_count`. Apprentices of a sheet are visible through the user list filtered by the instructor's sheets |
| Deletion only if no associated data | Not implemented | Soft delete without any check |
| Filters and universal search | Implemented | Search box in the sheets page |

Corrections to the original notes: sheets have a number and a state, not a name, code or dependency field. Creating a sheet also creates the single window dependency and the current year folders. Instructors can add users to their sheets but cannot create sheets.

---

## HU004 Dependencies (series and subseries)

Responsible: Julio Alexis Hoyos and Juan Manuel Velez.

As an administrator or instructor, I want to create, edit and delete dependencies (series and subseries) to classify documents according to archival standards.

<!-- Screenshot placeholder: images/hu004-dependency-selector.png (reader panel with the dependency dropdown "Seleccionar Dependencia") -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| CRUD of dependencies and subseries with multiple hierarchy | Partial | Dependencies are a flat list per sheet. Series and subseries are folder rows with a `department` label, not dependencies |
| Unique code validation per series | Not implemented | The name is unique per sheet. `folder_code` is not validated as unique |
| Tree like hierarchical view | Partial | The explorer folder tree. There is no tree view of dependencies |
| Assign an apprentice per dependency | Implemented | `users.dependency_id`, editable in the user edit panel |
| Rename dependencies | Implemented | `PUT /api/dependency/{id}`. "Ventanilla Unica" cannot be renamed |
| Deletion only if the dependency is empty | Not implemented | Deletion is allowed except for "Ventanilla Unica". The related folder remains |
| Role based permission validation | Implemented | Admin and Instructor. Instructors are limited to their sheets |

---

## HU005 Hierarchical folder structure

Responsible: Julio Alexis Hoyos.

As an instructor or administrator, I want to create folders, sections, series and subseries to organize documents hierarchically according to the applicable regulations.

<!-- Screenshot placeholder: images/hu005-create-year.png (dialog "Crear Nuevo Año" over the yearly periods screen) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| CRUD of folders, series and subseries | Partial | Folders can be created, renamed, moved and trashed. Series and subseries exist only as a `department` label chosen when the folder is created |
| Hierarchy validation and deletion restrictions | Partial | A year cannot be duplicated per sheet. Deleting a folder is a recursive soft delete with no restriction |
| Initial structure editable per sheet | Implemented | `FolderStructureService` creates 63 default folders per year. They can be edited afterwards. The template is fixed in code |
| Clear hierarchical view | Implemented | Folder tree drawer, breadcrumb and grid or list view |

Corrections to the original notes: series have a name and a code only (no description or regulation fields). Uploaded documents carry the hierarchy code of the folder in their file name. They do not inherit access permissions from the folder.

---

## HU006 Document upload and classification

Responsible: Julio Alexis Hoyos and Luisa Coy.

As an apprentice, instructor or dependency, I want to upload PDFs with automatic validation to ensure traceability and digital preservation.

<!-- Screenshot placeholder: images/hu006-attachments.png (PQR form attachment control and the data protection consent line) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Upload PDF files | Implemented | Drag and drop or button. The upload dialog accepts PDF only. The server accepts any file up to 50 MB |
| Duplicate validation by hash | Not implemented | The hash is calculated and stored but never compared |
| Automatic conversion to PDF/A | Not implemented | No conversion code. DomPDF runs with its default backend |
| Complete metadata registration (user, date, dependency, series and subseries) | Partial | Stored: name, path, extension, MIME type, size, folder, sequence and hash, plus creation date. The uploading user is not stored. Series and dependency come from the folder |
| Organization in the TRD (retention table) | Partial | The default folder tree follows a series and subseries layout. There is no TRD entity |
| TRD exportable to Excel | Partial | "Generar TRD" exports the PQRS register, not a retention table |
| Delivery deadline validation | Not implemented | No deadline exists on folders or sheets |

---

## HU007 Deadlines and acts

Responsible: Juan Manuel Rios and Lydia Sierra.

As an administrator, instructor or dependency, I want to set response deadlines and generate official acts to ensure compliance and traceability of PQRS.

<!-- Screenshot placeholder: images/hu007-deadline-menu.png (reader panel with the deadline menu offering 10, 15 and 30 days) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Set response deadlines | Implemented | PQRS deadlines of 10, 15 or 30 days, on creation or from the reader panel |
| Modify deadlines | Implemented | `PATCH /api/pqrs/{id}` |
| View deadlines with color codes | Implemented | Green above 80 percent of the time left, yellow between 40 and 80 percent, red below 40 percent, "Vencida" when past due |
| Generate acts in PDF | Partial | Manual: "acta" is one document type of the PDF builder. Nothing is generated automatically |
| Export TRD to Excel | Partial | PQRS register only |
| Validate deadlines before archiving PQRS | Not implemented | Archiving does not check deadlines. Expired pending PQRS are archived automatically |
| Automatic block upon expired deadlines | Not implemented | Expired PQRS are archived. Uploads are never blocked |

---

## HU008 PQRS management

Responsible: Luisa Coy.

As a dependency or single window service, I want to accept, reject, classify and filter PQRS to manage requests according to regulations.

<!-- Screenshot placeholder: images/hu008-pqr-form.png (form "Diligenciar PQRS" with name, sheet, document, email, request type, subject, description, attachments and consent) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Inbox reception of PQRS | Implemented | `/` inbox with the reader panel |
| PQRS statuses Unread, Read, Archived | Partial | Statuses are `pending`, `responded`, `closed` plus an archived flag. There is no read or unread state |
| Create, update status and archive | Implemented | Create, update (deadline, dependency, archive). Deletion is blocked with `405` |
| Respond by email with attachments | Implemented | Response letter merged with supporting PDFs and emailed. Needs SMTP |
| Assign PQRS to dependencies from the single window | Implemented | Dependency selector in the reader panel (Admin and Instructor) |
| Return a PQR assigned incorrectly | Not implemented | No endpoint or button |
| Filters by status, dependency and date | Partial | Request type chips, month, sheet and dependency scope and text search. No status filter |
| Guests can create PQRS and check status | Partial | `POST /api/pqrs` is public, but the form page requires login and there is no status lookup page |
| Apprentices can view PQRS of their dependency and request review | Partial | Viewing exists. There is no review request |
| Instructors can modify PQRS status and set deadlines | Implemented | `PATCH /api/pqrs/{id}` has no role check |

Corrections to the original notes: the role that sees all PQRS is `Admin`. `Dependencia` users see only their dependency. There is no "wrong assignment" label.

---

## HU009 Document search and download

Responsible: Julio Alexis Hoyos.

As a user or dependency, I want to search documents with multiple filters and download them for quick access.

<!-- Screenshot placeholder: images/hu009-file-menu.png (explorer toolbar with search, dependency filter, list and grid toggle, and the item menu: Descargar, Detalles, Editar, Mover, Mover a la papelera) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Simple and advanced search | Partial | Name search and a dependency filter. No advanced multi field search |
| Custom filters for folders, acts and documents | Partial | Name search and dependency filter only |
| Individual file download | Implemented | Item menu "Descargar" |
| Multiple file download | Partial | Selection with Shift plus click or the "Selección múltiple" checkbox. Ctrl plus click is not supported |
| Bulk folder download as ZIP | Implemented | `POST /folders/download-mixed-zip` |
| PDF viewer with metadata | Partial | Files open in a new browser tab. A details panel shows metadata. There is no embedded viewer |

Corrections to the original notes: there is no right click context menu. The item menu is a three dots dropdown.

---

## HU010 Document deletion and restoration

Responsible: Julio Alexis Hoyos.

As an administrator or instructor, I want to delete and restore documents to maintain order without losing traceability.

<!-- Screenshot placeholder: images/hu010-trash.png (trash screen "Archivo / Papelera" listing a trashed file with a restore icon) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Move documents to the trash with a deletion act | Partial | Documents are moved to the trash (`active = false`). No act is generated |
| Restore with original metadata and act | Partial | Restoring keeps all metadata. No act exists |
| Trash view with filters | Partial | "Papelera" view, optionally limited to a sheet. No other filters |
| Unarchive communications and return to the inbox | Partial | A PQR can be unarchived through `PATCH /api/pqrs/{id}` with `archived = false`. The interface has no "Desarchivar" button and the communication unarchive endpoint has a defect |

Corrections to the original notes: there is no "Return to single window" button.

---

## HU011 Notifications and automation

Responsible: Julio Alexis Hoyos, Juan Manuel Rios and Johan Alexis Rendon.

As an administrator, I want to manage notifications to stay informed about deadlines and actions.

The acceptance criteria of this story in the original wiki repeat the sheet management criteria of HU003 (CRUD of sheets, instructor assignment, apprentices per sheet, filters). Those are covered under [HU003](#hu003-sheets-and-instructor-management). The criteria specific to notifications are:

<!-- Screenshot placeholder: images/hu011-notifications.png (notifications page with the settings menu and the bell dropdown "No hay notificaciones pendientes sin leer") -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Notifications for upcoming deadlines | Not implemented | No deadline notification or reminder |
| Notifications for successful uploads | Not implemented | |
| Notifications for act generation | Not implemented | Acts are not generated automatically |
| Notifications for role or permission assignment | Not implemented | The only notification is "new user registered" |
| Notification center with full history | Partial | The bell dropdown and the notifications page list all notifications, with read and unread filters and mark as read. The only notification type is "new user registered" |
| User configurable notifications (email, frequency) | Not implemented | |
| CRUD with soft delete (sheets) | Implemented | Sheets use soft deletes |

---

## HU012 Automatic generation of acts and radicados

Responsible: Luisa Coy, Juan Manuel Rios and Lydia Sierra.

As a system, I want to automatically generate acts with unique radicados to maintain legal evidence of important events.

<!-- Screenshot placeholder: images/hu012-notification-email.png (mobile email "Respuesta a tu Peticion" sent by the system with the title "Sistema Gestión Documental") -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Generate an act on deadline expiration with a consolidated document list | Not implemented | Expired PQRS are only archived |
| Generate an act when deleting a document | Not implemented | |
| Unique consecutive radicado | Partial | A three digit number computed as maximum plus one. No database lock and no unique constraint, so concurrent requests can produce duplicates |
| Metadata: date and time, document id, name, number of pages, law code | Partial | The response letter prints radicado, date and time. Pages and law code are not recorded |
| Automatic PDF conversion | Partial | Response letters are rendered to PDF on demand. There is no act template |
| Permanent act storage | Not implemented | Response letters are stored. Acts do not exist |
| Automatic email to responsible parties | Partial | `PQRResponseMail` goes to the citizen when a PQR is answered. No act email |

Corrections to the original notes: the prototype image used for this story is a screenshot of the response email, not of an act. Acts are not immutable and there are no editable HTML act templates.

---

## HU013 Document download

Responsible: Julio Alexis Hoyos.

As a user with permissions, I want to download documents individually or in bulk to access files offline.

<!-- Screenshot placeholder: images/hu013-download.png (explorer with one selected file, selection bar and the browser download of a file named with the 000-ENV-2026-001 pattern) -->

| Acceptance criterion | Status | Notes and evidence |
|---|---|---|
| Individual download in PDF/A | Partial | Download works. Files are not converted to PDF/A |
| Multiple selection through checkboxes or Ctrl plus click | Partial | Checkbox mode and Shift plus click |
| Download entire folders as ZIP | Implemented | `FolderController::downloadMixedZip` |
| Keep the folder structure in the ZIP | Implemented | Recursive ZIP builder. It also includes trashed items |

Corrections to the original notes: there is no completion notification beyond the browser download.
