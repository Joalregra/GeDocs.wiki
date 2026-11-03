# Architecture

GeDocs is a monolithic web application. One Laravel 12 project serves the HTML shell, the JSON API and the file storage, and renders a React single page interface through Inertia.js. This page was verified against upstream commit `4a17c20` (2026-04-08).

## Architectural style

Monolith with a server driven SPA:

- **Backend:** Laravel 12 on PHP 8.2 or newer, Eloquent ORM, MySQL.
- **Frontend:** React 18 rendered through Inertia.js 2 (`@inertiajs/react`). Pages are returned by Laravel routes and controllers. Data operations use axios calls against the same application.
- **Build:** Vite 7 with the Laravel Vite plugin. Tailwind CSS 4 is processed through PostCSS and daisyUI provides the components (custom theme "GeDocs").
- **Authentication and authorization:** Laravel session guard for the interface, Sanctum for `/api` routes (stateful session or personal access token), Spatie Laravel Permission for roles.
- **Documents:** DomPDF renders PDFs, `webklex/laravel-pdfmerger` and FPDI merge and stamp PDFs, `simplesoftwareio/simple-qrcode` creates QR codes, `maatwebsite/excel` creates the Excel report.

## Main components

```
Browser (React + Inertia, Spanish UI)
   |  HTTPS, session cookie, axios withCredentials
   v
Laravel application
   |-- web routes      routes/web.php, routes/auth.php   -> Inertia pages, form posts, file downloads
   |-- api routes      routes/api.php                    -> JSON (auth:sanctum, role middleware)
   |-- controllers     app/Http/Controllers/**
   |-- services        FolderStructureService, PqrAutoArchiveService
   |-- models          Eloquent (users, sheets, dependencies, folders, files, PQRS, ...)
   |-- mail / notif.   PQRResponseMail, NewUserRegistered
   |-- scheduler       pqrs:auto-archive-expired (every 10 minutes)
   v
MySQL 8                      Storage: storage/app/public (public disk, linked to public/storage)
```

There are no microservices, no message broker and no external API calls in the code. The only external dependency at runtime is an SMTP server for email.

## Request flow

### Web interface

1. The browser requests a page route such as `/explorer`. The Laravel route calls a controller or closure that returns `Inertia::render('Explorer', props)`.
2. `HandleInertiaRequests` shares global props with every page: authenticated user with roles and active sheets, notifications, flash messages, sheets and dependencies (filtered by role).
3. React renders the page. Later navigation and form posts use Inertia visits (XHR) and receive either a new page or a redirect back.
4. Feature code that needs JSON (PQRS, users, sheets, dependencies, notifications) calls `/api/...` with axios. Because `EnsureFrontendRequestsAreStateful` is prepended to the `api` group, the session cookie authenticates those calls and no token is used.

### API clients

An external client calls `POST /api/login`, stores the returned token and sends `Authorization: Bearer <token>`. Tokens do not expire.

### Public entry points

These work without logging in: the PQR creation endpoint, PQR thread and detail reads, the reply link endpoints, the QR endpoint and the response letter page. See [Known Issues](Known-Issues) for the implications.

## Frontend structure

| Folder | Content |
|---|---|
| `resources/js/app.jsx` | Inertia bootstrap. Provider order: Notifications, User, Sheets, Dependencies, ElectronicIndex. Mounts the toast container |
| `resources/js/Pages` | One file per Inertia page |
| `resources/js/Components` | Components grouped by feature (ArchiveExplorer, MailReader, Users, Sheets, Dependencies, Notifications, ...) |
| `resources/js/context` | Contexts for mail, users, sheets, dependencies, notifications and the electronic index |
| `resources/js/Hooks/useExplorer.jsx` | Module level store with all explorer state and actions (not a React context) |
| `resources/js/Layouts` | `DashboardLayout`, `SettingsLayout`, `GuestLayout` (plus an unused Breeze layout) |
| `resources/js/lib/axios.js` | Axios instance with base URL `/` and `withCredentials` |

The page map is in the [API Reference](API-Reference#web-pages).

## Backend structure

| Area | Classes |
|---|---|
| PQRS | `Api/PQRController`, `Api/CommunicationController`, `PdfController` (response letters) |
| Documents | `ExplorerController`, `FolderController`, `PdfController` |
| Organization | `SheetController`, `SheetUserController`, `DependencyController`, `UserController` |
| Authentication | `Auth/*` (Breeze), login and logout closures in `routes/api.php` |
| Reports | `ExcelEspreadSheetsReports`, `Exports/ExcelExport` |
| Notifications | `NotificationController`, `Notifications/NewUserRegistered`, `Mail/PQRResponseMail` |
| Services | `FolderStructureService` (default 63 folder tree), `PqrAutoArchiveService` |

Business rules live inside controllers. There are no policies, observers, events, listeners, jobs or form request classes in use.

## Storage

All application files are stored on the `public` disk (`storage/app/public`, exposed through the `public/storage` link):

| Directory | Content |
|---|---|
| `folders/{folderId}/` | Explorer files |
| `pqr_attachments/` | Files attached when a PQR is created |
| `communication_attachments/`, `final_responses/` | Files attached to communications and final responses |
| `pdf_responses/` | Response letters generated for PQRS |
| `pdf_logos/` | Per-user default logos |
| `profile/picture/user-{id}/` | Profile photos |

Files in `public/storage` are directly reachable by URL when the path is known.

## Background work

- **Scheduler:** `routes/console.php` schedules `pqrs:auto-archive-expired` every ten minutes without overlapping. The same service also runs on each PQR list request.
- **Queue:** `QUEUE_CONNECTION=database` and `composer run dev` starts a queue listener, but no job or queued notification exists. Emails and notifications are sent synchronously.

## Configuration

There are no custom configuration files. The package configuration files that matter:

| File | Setting |
|---|---|
| `config/sanctum.php` | Guard `web`, token expiration null |
| `config/cors.php` | Paths `api/*` and `sanctum/csrf-cookie`, all origins allowed, credentials supported |
| `config/permission.php` | Spatie defaults, teams disabled |
| `config/dompdf.php` | Default CPDF backend (no PDF/A support) |

`bootstrap/app.php` registers the middleware aliases `role`, `permission`, `role_or_permission` and `roleCheck`, trusts all proxies and forces HTTPS URLs in production through `AppServiceProvider`.

## Diagrams

The original wiki contained a functional diagram, a component diagram, an implementation diagram, a class diagram and a navigation diagram. Several of them described features that do not exist (PDF/A conversion, audit log, folder deadlines, JWT, NAS storage, acts). The diagrams below were redrawn from the code. The editable draw.io files are stored in the `source` folder of the wiki repository and linked below (open them with diagrams.net).

### Functional diagram

Actors, access, core modules, support services and storage.

![Functional diagram](images/architecture-functional.png)

Source: [architecture-functional.drawio](https://raw.githubusercontent.com/wiki/Joalregra/GeDocs/source/architecture-functional.drawio)

### Component diagram

Frontend modules, controllers, services, database tables, roles and external services.

![Component diagram](images/architecture-component.png)

Source: [architecture-component.drawio](https://raw.githubusercontent.com/wiki/Joalregra/GeDocs/source/architecture-component.drawio)

### Deployment diagram

Browser, application server, database, file storage and the mail server.

![Deployment diagram](images/architecture-deployment.png)

Source: [architecture-deployment.drawio](https://raw.githubusercontent.com/wiki/Joalregra/GeDocs/source/architecture-deployment.drawio)

### Domain model (class diagram)

The eight Eloquent models and the two package classes they relate to. The database view is in the [Data Model](Data-Model).

![Class diagram](images/architecture-classes.png)

Source: [architecture-classes.drawio](https://raw.githubusercontent.com/wiki/Joalregra/GeDocs/source/architecture-classes.drawio)

### Navigation diagram

Pages of the interface by role. The page map with routes is in the [API Reference](API-Reference#web-pages).

![Navigation diagram](images/architecture-navigation.png)

Source: [architecture-navigation.drawio](https://raw.githubusercontent.com/wiki/Joalregra/GeDocs/source/architecture-navigation.drawio)

Do not add elements listed under "Not implemented" in [Modules](Modules#not-implemented) when these diagrams are updated.

## Design mockups

The interface was designed in Figma before it was built: [Gestión Documental mockups](https://www.figma.com/design/CivbQzrHOjt1lqVruvMF9x/Gesti%C3%B3n-Documental?node-id=390-519&t=BLVE68lb8aMjBG7q-0). The running interface differs from the mockups in some places. Screenshots of the real system are on the [Screenshots](Screenshots) page.
