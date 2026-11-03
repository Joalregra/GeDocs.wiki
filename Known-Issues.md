# Known Issues

This page lists defects, risks and gaps found while comparing the documentation with the code at upstream commit `4a17c20` (2026-04-08). Every item was found by reading the code. None of them was reproduced in a running instance unless stated, so confirm an item before relying on it. The recommendation column is a suggestion for the project team.

Severity scale: High (data exposure, unauthorized change or data loss), Medium (incorrect behavior or integrity risk), Low (maintenance, cosmetic or documentation).

## Security and access control

| ID | Severity | Issue | Evidence | Recommendation |
|---|---|---|---|---|
| KI-01 | High | `PUT /api/pqrs/{id}` is public. Anyone who knows a PQR id can archive it, change its deadline, dependency or responsible user | `routes/api.php` (`Route::put('pqrs/{id}', ...)` outside the `auth:sanctum` group) | Remove the public `PUT` route and keep only the authenticated `PATCH`. Add a role check in `PQRController::update` |
| KI-02 | High | `GET /api/pqrs/{id}` and `GET /api/pqr/response-details/{id}` are public and return the whole PQR with its thread, sender data, email, document number and attachments. Ids are sequential | `routes/api.php` | Require authentication, or require the reply UUID for citizen access |
| KI-03 | High | Folder and file routes in `routes/web.php` (create, rename, move, trash, restore, update file, download, ZIP) need only `auth`. The Admin or Instructor restriction exists only in the interface and in the duplicated `/api` routes. Browsing is limited by sheet only in `ExplorerController::index` | `routes/web.php`, `FolderController` | Apply `role` middleware or a policy to the web routes and check that the folder belongs to a sheet of the user |
| KI-04 | High | An Instructor can delete any user, including an Admin. The controller does not check the role or the sheets of the target | `UserController::destroy`, route in `routes/api.php` under `role:Admin\|Instructor` | Restrict deletion to Admin, or limit Instructors to Aprendices of their own sheets |
| KI-05 | High | The seeder creates an administrator with a password written in the source code | `database/seeders/DatabaseSeeder.php` | Read the initial password from the environment or generate it, and force a change on first login |
| KI-06 | High | `POST /api/login` issues a token without checking `status`, so `pending` and `rejected` users obtain a working token. Tokens never expire | `routes/api.php`, `config/sanctum.php` | Reuse the checks of the web login and set a token expiration |
| KI-07 | Medium | The web login blocks only the exact status `pending`. A `rejected` user can log in | `Auth/AuthenticatedSessionController::store` | Allow login only when the status is `active` |
| KI-08 | Medium | `GET /api/qrcode` is public and writes a PNG using a file name taken from the request without sanitization. The path expression also contains a leading backslash and a space | `routes/api.php` | Remove the route or require authentication, sanitize the name and build the path with `storage_path('qrcodes/' . basename($name))` |
| KI-09 | Medium | The PDF generation endpoint for the explorer has a failing security test that expects `403` and received `200` (later `500`). The test comment describes an insecure direct object reference | Local logs `tests_exploration.log`, `tests_exploration2.log`, test `shared/ExplorerPdfTest` | Verify that the user may write to the target folder and sheet before generating the PDF |
| KI-10 | Medium | `POST /api/users` (Admin only) accepts any string as role and fails with a server error when the role does not exist. `PUT /api/users/{id}` lets an Instructor change an Aprendiz into an Instructor, because the validation allows both values for every caller | `UserController::store`, `UserController::update` | Validate the role against the existing role names and allow Instructors to assign only `Aprendiz` |
| KI-11 | Medium | Uploaded files are stored on the public disk and served directly from `public/storage`. Anyone who knows the path can download them without logging in | `FolderController::upload`, `storage:link` | Use a private disk and a download route that checks permissions |
| KI-12 | Low | CORS is configured with all origins allowed and credentials supported | `config/cors.php` | Restrict `allowed_origins` to the application URL |
| KI-13 | Low | The `QrCode` facade is registered as a middleware alias, which is not a middleware | `bootstrap/app.php` | Remove the alias |

## Data integrity

| ID | Severity | Issue | Evidence | Recommendation |
|---|---|---|---|---|
| KI-14 | Medium | Consecutive numbers are computed as maximum plus one with no transaction, lock or unique constraint, so concurrent requests can produce duplicate radicados or file codes | `FolderController::upload`, `PdfController::getNextEnvConsecutive` | Use a dedicated counter table with `lockForUpdate` and a unique index |
| KI-15 | Medium | The explorer sequence uses `File::max('file_code')` on a text column. Text comparison treats `999` as larger than `1000`, so after the 999th file the sequence repeats. Found by inspection, not reproduced | `FolderController::upload` | Cast the column to an integer in the query, or store the sequence as an integer |
| KI-16 | Medium | Duplicate detection by hash is not implemented. The hash is stored but never compared, and some paths store a random value in `hash` (adler32 of the time, MD5 of a unique id, SHA256 of a unique id) instead of the content hash | `Api/PQRController::store`, `PdfController::generateToExplorer`, `CommunicationController` | Always store the SHA256 of the content and add an index. Decide the policy for duplicates |
| KI-17 | Medium | `users.document_number` is an integer column. It drops leading zeros and can overflow for numbers with 10 or more digits above 2,147,483,647. The controllers validate it as a string | Users migration, `UserController` | Change the column to a string |
| KI-18 | Medium | The ZIP download includes trashed folders and files because it does not filter by `active` | `FolderController::downloadMixedZip` | Filter inactive records |
| KI-19 | Medium | The upload action does not check that the target folder exists or is active. A missing folder raises an unhandled error | `FolderController::upload` | Use `findOrFail` and require `active = true` |
| KI-20 | Medium | Setting `active = true` on a sheet sets `active = false` on every other sheet | `SheetController::update` | Confirm the intended rule. If only one sheet may be current, document it in the interface |
| KI-21 | Low | No foreign key on `folders.parent_id` and `sheet_numbers.ventanilla_unica_id`. No unique constraint on the `sheet_number_user` pair or on `dependencies(name, sheet_number_id)` | Migrations | Add the constraints |
| KI-22 | Low | The name of the single window is written four ways ("Ventanilla Unica", "Ventanilla Única", "ventanilla unica" and a `LIKE %ventanilla%` lookup), and protection rules compare against one exact string | `SheetController`, `FolderController`, `DependencyController`, `PQRController` | Use a constant or a flag column instead of string comparison |
| KI-23 | Low | The folder of a dependency is not deleted when the dependency is deleted | `DependencyController::destroy` | Decide whether the folder should be archived or blocked |

## Functional defects

| ID | Severity | Issue | Evidence | Recommendation |
|---|---|---|---|---|
| KI-24 | Medium | Citizens cannot complete the reply flow in the interface. The page `/pqr/responder/{id}` is public, but its submit action calls `POST /api/pdf/generate-response`, which needs login. The public `POST /api/pqr/responder/{uuid}` endpoint is never called by the interface | `resources/js/Pages/Comunication.jsx`, `routes/api.php` | Decide which page serves staff and which serves citizens and wire each to the correct endpoint |
| KI-25 | Medium | The email that would deliver the reply link is commented out, so a communication that requires a response only returns the link in the API response | `CommunicationController::createCommunication` | Send the mail or remove the `requires_response` option |
| KI-26 | Medium | `comunication::unarchive()` assigns `$this->archive` instead of `archived`, so unarchiving a communication has no effect | `app/Models/comunication.php` | Fix the property name |
| KI-27 | Medium | `DependencyController::store` saves `sheet_number_id` from the validated input and fails with an undefined key when the field is omitted, even though a fallback sheet id is computed for the folder | `DependencyController::store` | Use the computed sheet id |
| KI-28 | Medium | The PQR list endpoints change data on every read (auto archive) and every authenticated user triggers it | `PQRController::index`, `sheetShow` | Run it only from the scheduler |
| KI-29 | Medium | The Excel report header is fixed text that names a municipal government instead of SENA. Filters `trimester`, `year`, `direction` and `environment` are validated but ignored, and the `Enviados` sheet ignores all filters | `app/Exports/ExcelExport.php` | Make the header configurable and apply or remove the filters |
| KI-30 | Medium | Several queries use MySQL specific syntax (`REGEXP`, `CAST(... AS UNSIGNED)`), so the code does not work on the default SQLite connection of the Laravel skeleton and the test suite does not cover it | `PdfController::getNextEnvConsecutive`, `ExcelExport` | Document MySQL as required, or rewrite the queries |
| KI-31 | Low | `PQRSeeder` writes the request type `Petición` with an accent, while the API accepts only `Peticion` | `database/seeders/PQRSeeder.php` | Align the values |
| KI-32 | Low | `UserController::activate` has no route. Interface actions that send a different status use the notification endpoint | `UserController` | Remove it or add the route |

## Maintenance

| ID | Severity | Issue | Evidence | Recommendation |
|---|---|---|---|---|
| KI-33 | Low | Unused PHP classes: `File_PQR` model (no table), `StorePQRRequest`, `UpdatePQRRequest` (they import the missing class `App\DocumentType`), `PQRResource`, the view `pdf/comunicacion.blade.php` | `app/` | Delete or use them |
| KI-34 | Low | Unused or unreachable frontend code: `Pages/Dashboard.jsx`, `Layouts/AuthenticatedLayout.jsx`, `Components/PdfCommunicationModal`, `Components/Users/userModal/UserEdit.jsx`, `Pages/Profile/Partials/DeleteUserForm.jsx`, the `DependencyScheme` form whose dialog is never opened, and the function `handleRespond` in `MailReader.jsx` | `resources/js` | Remove dead code |
| KI-35 | Low | Unused packages and assets: `@inertiajs/inertia` (legacy client), `@tailwindcss/vite` and `@tailwindcss/forms` (installed, not registered), unreferenced images in `public/` (`gato-pic.png`, `girl-pic.jpg`, `attached-pdf.png`, `next.svg`, `vercel.svg`, `window.svg`, `globe.svg`, `file.svg`) | `package.json`, `public/` | Remove them |
| KI-36 | Low | The queue listener runs in `composer run dev` but nothing is queued. Emails and PDF generation run inside the HTTP request | `composer.json`, `app/` | Queue mail and PDF work, or drop the listener |
| KI-37 | Low | The Composer audit ignores the advisory `PKSA-365x-2zjk-pt47` and `laravel/sanctum` is required with the constraint `*` | `composer.json` | Review the advisory and pin the version |
| KI-38 | Low | The repository has no `LICENSE` file although `composer.json` declares MIT. There is no Docker setup (Sail is installed but not published) and no CI workflow | Repository root | Add the files the project intends to provide |
| KI-39 | Low | The interface is Spanish only: all strings in the React code are hard coded, and the Laravel language files are not used by the interface | `resources/js`, `lang/` | Introduce an i18n layer if multiple languages are required |

## Performance

| ID | Severity | Issue | Evidence | Recommendation |
|---|---|---|---|---|
| KI-40 | Medium | The electronic index walks the whole folder tree of the year and requests the explorer data once per folder, one after the other. With the default tree of 63 folders per sheet (plus one folder per dependency) the page stayed on "Cargando archivos..." for close to a minute in a local test. Observed on 2 November 2026, not measured with a profiler | `resources/js/context/ElectronicIndexContext/ElectronicIndexContext.jsx` (`loadExplorerFiles`, breadth first loop with `await fetchExplorerNode`) | Add one backend endpoint that returns the files of a sheet and year with their folder path, filtered by dependency, and call it once |
