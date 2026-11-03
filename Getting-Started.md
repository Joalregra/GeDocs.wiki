# Getting Started

This page explains how to install GeDocs on a development machine and how to run it. It was verified against upstream commit `4a17c20` (2026-04-08) and the scripts in `composer.json` and `package.json`.

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| PHP | 8.2 or newer | `composer.json` requires `^8.2`. Typical extensions needed by Laravel, DomPDF and Excel export: mbstring, openssl, pdo_mysql, zip, gd, fileinfo |
| Composer | 2.x | |
| Node.js | 18 or newer | Vite 7 and Vitest 4 work best on a current LTS release |
| npm | 9 or newer | |
| MySQL | 8.x | Required. Some queries use MySQL syntax (`REGEXP`, `CAST ... AS UNSIGNED`) |
| Git | any recent version | |

## 1. Clone the repository

```bash
git clone https://github.com/LydiaSierra/GeDocs.git
cd GeDocs
```

Use the URL of your own fork when you work from a fork.

## 2. Install dependencies

```bash
composer install
npm install
```

The packages Spatie Laravel Permission, Laravel DomPDF, the PDF merger, QR code and Excel export are already declared in `composer.json`. Do not run `composer require` or `vendor:publish` for them.

## 3. Configure the environment

```bash
cp .env.example .env
php artisan key:generate
```

On Windows PowerShell use `Copy-Item .env.example .env`.

Edit `.env`. These values matter for a local installation:

| Variable | Value in `.env.example` | Notes |
|---|---|---|
| `APP_URL` | `http://localhost:8000` | Used when building file and link URLs |
| `DB_CONNECTION` | `mysql` | |
| `DB_HOST`, `DB_PORT` | `127.0.0.1`, `3306` | |
| `DB_DATABASE` | `gedocs` | Create this database before migrating |
| `DB_USERNAME`, `DB_PASSWORD` | `root`, empty | Change for your server |
| `MAIL_MAILER` | `log` | Emails are written to `storage/logs/laravel.log`. Set a real SMTP configuration (`MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS`) to deliver them |
| `SANCTUM_STATEFUL_DOMAINS` | `localhost:8000,localhost,127.0.0.1` | Must include the host the browser uses, otherwise the interface cannot call `/api` routes |
| `SESSION_DRIVER` | `cookie` | |
| `QUEUE_CONNECTION` | `database` | Nothing is queued today |
| `CACHE_STORE` | `database` | |
| `FILESYSTEM_DISK` | `local` | The application stores its files on the `public` disk regardless |

## 4. Create the database structure

```bash
php artisan migrate
php artisan db:seed
php artisan storage:link
```

`db:seed` creates the four roles (`Admin`, `Instructor`, `Aprendiz`, `Dependencia`) and one administrator account with the email `obuitragon@sena.edu.co`. The initial password is defined in `database/seeders/DatabaseSeeder.php`. Change it immediately after the first login, and replace the account for any shared or production installation (see [Known Issues](Known-Issues)).

`storage:link` is required: uploaded files, generated PDFs and profile photos are served from `public/storage`.

## 5. Run the application

```bash
composer run dev
```

This starts, in parallel, `php artisan serve` (backend on `http://localhost:8000`), `php artisan queue:listen --tries=1` and `npm run dev` (Vite).

### Scheduler

`composer run dev` does not start the Laravel scheduler. The task that archives expired PQRS (`pqrs:auto-archive-expired`, every ten minutes) needs one of:

```bash
php artisan schedule:work          # development
* * * * * php /path/to/artisan schedule:run >> /dev/null 2>&1   # production cron entry
```

The same archiving also runs every time the PQR list is requested, so the application keeps working without the scheduler, only slightly less promptly.

### One command setup

`composer setup` runs `composer install`, copies `.env.example` to `.env`, generates the key, runs `migrate --force`, runs `npm install` and builds the assets. It does not seed the database, create the storage link or create the MySQL database.

## Local test data (optional)

For development, the fork includes an additional seeder that fills the database with data to interact with. It is not part of the upstream repository and must never be run in production.

```bash
php artisan db:seed --class=LocalTestDataSeeder
```

Run it after `migrate` and `db:seed`. It only adds rows: it never deletes or truncates anything, keeps the existing users (including the administrator) and can be executed several times without duplicating data.

| Created | Detail |
|---|---|
| Sheets | `3002085`, `3002086` and `3002082`, each with its "Ventanilla Unica" dependency and the folders of the current year (default tree of 63 folders) |
| Dependencies | Recursos Humanos, Sistemas, Académica and Financiera in the sheet `3002085`, each with its folder |
| Users | `instructor@test.com` (Instructor), `dependent@test.com` (Dependencia), `user@test.com` (Aprendiz) and `pending@test.com` (Aprendiz with status `pending` and a registration notification for the instructor). The password of all of them is `password` |
| PQRS | 11 requests in every state: pending within the deadline (green, yellow, red and without deadline), pending and overdue, archived, answered and closed |
| Communications | A message that asks the citizen for a reply, with a public link valid for 7 days. The command prints the link |

Files are not created: upload a PDF from the explorer to have one.

## First steps after installation

1. Open `http://localhost:8000` and log in with the seeded administrator.
2. Create a sheet in "Fichas" (settings menu). This creates the "Ventanilla Unica" dependency and the folder of the current year.
3. Create instructor and apprentice accounts, or let them register and approve the requests from the Notifications page.
4. Open "Explorador" and select the sheet to see the default folder tree.

## Useful commands

| Command | Purpose |
|---|---|
| `php artisan optimize:clear` | Clear configuration, route and view caches |
| `php artisan migrate:fresh --seed` | Rebuild the database (destroys all data) |
| `npm run build` | Build the assets for production |
| `composer test` | Run the backend tests (see [Testing](Testing)) |
| `npm run test:unit` | Run the frontend tests once |
| `php artisan pqrs:auto-archive-expired` | Run the archiving task manually |
| `vendor/bin/pint` | Format PHP code |

## Troubleshooting

| Symptom | What to check |
|---|---|
| Blank page | `npm run dev` must be running, or run `npm run build` |
| The interface loads but data never appears, or API calls answer `401` | `SANCTUM_STATEFUL_DOMAINS` and `APP_URL` must match the host and port in the browser |
| Permission errors when uploading or generating PDFs | Write permission on `storage` and `bootstrap/cache`. Run `php artisan storage:link` |
| Errors in the response letter or Excel export on SQLite | Use MySQL. Those queries are not SQLite compatible |
| Emails never arrive | `MAIL_MAILER=log` writes them to the log. Configure SMTP |
| Vite errors after changing branches | Delete `node_modules` and run `npm install` again |
| Class `Webklex\PDFMerger\Facades\PDFMergerFacade` not found | Run `composer install` and `php artisan optimize:clear`. The package `webklex/laravel-pdfmerger` is declared in `composer.json` |

## Project structure

```
app/
  Exports/                 ExcelExport (Excel report)
  Http/
    Controllers/
      Api/                 PQRController, CommunicationController
      Auth/                Breeze authentication controllers
      DependencyController, ExcelEspreadSheetsReports, ExplorerController,
      FolderController, NotificationController, PdfController,
      ProfileController, SheetController, SheetUserController, UserController
    Middleware/            HandleInertiaRequests, RedirectIfNotPermission (alias roleCheck)
    Requests/              LoginRequest, ProfileUpdateRequest (PQR requests exist but are unused)
  Mail/                    PQRResponseMail
  Models/                  User, Sheet_number, Dependency, Folder, File, PQR,
                           comunication, AttachedSupport
  Notifications/           NewUserRegistered
  Services/                FolderStructureService, PqrAutoArchiveService
config/                    Standard Laravel and package configuration, no custom files
database/                  migrations (27), seeders, factories
lang/, resources/lang/     Laravel language files (English and Spanish). The React interface does not use them
public/                    Logos and images, build output, storage link
resources/
  css/app.css              Tailwind CSS 4 and the daisyUI theme "GeDocs"
  js/
    Pages/                 Inertia pages
    Components/            UI components grouped by feature
    context/               React contexts (mail, users, sheets, dependencies, notifications, electronic index)
    Hooks/useExplorer.jsx  Explorer state store
    Layouts/               Dashboard, Settings, Guest layouts
    lib/axios.js           Axios instance (withCredentials)
    tests/                 Vitest tests
  views/                   app.blade.php (Inertia root), pdf/template.blade.php, emails/pqr-response.blade.php
routes/                    web.php, api.php, auth.php, console.php
tests/                     Pest tests (Feature, Unit)
```

See [Architecture](Architecture) for how these parts fit together.
