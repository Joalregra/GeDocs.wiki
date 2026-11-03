# Testing

This page has two parts. The first describes the automated test suite that exists in the repository today and how to run it. The second keeps the QA campaign report from the original wiki as a historical record, with corrections where it no longer matches the code. It was verified against upstream commit `4a17c20` (2026-04-08). The tests were not executed while preparing this page, so no pass or fail claim is made for the current suite.

## Current automated test suite

### Backend: Pest 3

Configuration: `phpunit.xml` runs the `Unit` and `Feature` suites against SQLite in memory with `MAIL_MAILER=array`, `QUEUE_CONNECTION=sync`, array cache and session drivers and `BCRYPT_ROUNDS=4`. `tests/Pest.php` applies `RefreshDatabase` to the `Feature` folder.

Run:

```bash
composer test            # clears the config cache, then php artisan test
php artisan test --filter=LoginTest
```

Inventory (30 files containing 101 test cases by static count):

| Folder | Files |
|---|---|
| `tests/Feature/Admin` | ArchiveAutoExpire, Archive, Dashboard, Dependence, InstructorList, Login, Notifications, Sent, SheetModule, UserProfile |
| `tests/Feature/Apprentices` | Archive, Dashboard, Login, Registration, Sent, UserProfile |
| `tests/Feature/Instructor` | Archive, Dashboard, Login, Notifications, Registration, Sent, UserProfile |
| `tests/Feature/shared` | CreatePqrsd, ElectronicIndex, ExcelGenerate, ExplorerPdf, UserManagement |
| `tests/Feature` | ExplorerModule |
| `tests/Unit` | Example |

Because the suite runs on SQLite, code that relies on MySQL syntax (the sent radicado query in `PdfController::getNextEnvConsecutive`, parts of the Excel export) is not reliably covered by it.

### Frontend: Vitest 4

Configuration: the `test` block in `vite.config.js` (jsdom environment, global test functions, `resources/js/tests/setup.js` loads `@testing-library/jest-dom` and stubs `DOMMatrix`). Libraries: `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`.

Run:

```bash
npm run test:unit        # one run (vitest run)
npm test                 # watch mode (vitest)
```

Inventory (29 test files containing 112 test cases by static count): `Admin`, `Apprentices` and `Instructor` folders (Archive, Dashboard, Login, Profile, Registration, Sent, and for Admin also CreatePDF, Dependence and Explorer), `Sheets/SheetsModule`, `Users/InstructorDetailsPanel`, `Users/InstructorList`, `shared/ApprenticeDetailsPanel`, `shared/ApprenticeList`, `shared/CreatePqrsd`, `shared/ElectronicIndex`, `shared/NotificationsSettings` and `Example`.

### History of the suite

- The commit `ff15eeb` ("Removal of tests due to changes in the project structure", 2026-04-07) only trimmed two backend files (`Admin/DashboardTest` and `Instructor/UserProfileTest`). No file was deleted by that commit.
- Earlier commits removed the Breeze authentication tests (`AuthenticationTest`, `EmailVerificationTest`, `PasswordConfirmationTest`, `PasswordResetTest`, `PasswordUpdateTest`, `RegistrationTest` under `tests/Feature/Auth`), `ExampleTest` and `ProfileTest`.
- Local run logs from the development machine (`tests_exploration.log`, `tests_exploration2.log`, `test_error.log`, ignored by git) recorded failures that were not fixed at the time of the logs: the `ExplorerPdfTest` security test expected `403` and received `200` and later `500` (the test comment describes it as an insecure direct object reference), `ExplorerModuleTest` once failed on a missing `hash` field, and `Admin/DashboardTest` "respond to PQR generating a PDF" returned `500` instead of `200`. Re-run the suite to see the current state.

## Manual functional checklist (black box)

Carried over from the original plan (P-01 to P-12) and corrected where the code differs.

| ID | Area | Steps | Expected result |
|---|---|---|---|
| P-01 | File upload | Open the Explorer, select a folder, upload a PDF | The file appears in the folder. The upload button is enabled again after the process ends |
| P-02 | Sequence | Upload a file and read its `file_code` | The code is the global maximum plus one, padded to three digits (for example `001`, then `002`). The counter is global across all sheets, not per training group |
| P-03 | Hash | Upload a file and check the hash shown in the details | The SHA256 of the content is stored (64 characters). The interface shows it shortened |
| P-04 | Name format | Upload `document.pdf` | The stored name follows `{hierarchy code}-ENV-{year}-{sequence}-{hash10}-document.pdf`, for example `110-120.2-ENV-2026-008-a1b2c3d4e5-document.pdf` |
| P-05 | PQR response with saving | Answer a PQR, choose a destination folder, finish | A file record is created in that folder. Its `file_code` is the sent radicado computed by the server |
| P-06 | Sequence continuity | Answer a PQR, then upload a file manually | The sent radicado and the explorer sequence are computed from the same maximum, so the next number is one higher than the highest existing code |
| P-07 | List view | Switch the explorer to list view | File codes and short hashes are visible next to the names |
| P-08 | Electronic index | Open "Indice" inside a dependency folder, choose sheet and year | The table shows the hash of each file and not its physical path |
| P-09 | Search | Use the explorer search bar | Files and folders are filtered by name |
| P-10 | Empty state | Open an empty folder | The empty state image and message are centered |
| P-11 | Upload state | Upload, close the modal, upload again | The upload button is not stuck on "Uploading" |
| P-12 | Table scroll | Open a sheet with more than 20 files in the electronic index | The table header stays fixed while scrolling |

Items P-02, P-04 and P-06 were rewritten because the original plan described a counter per group and a name format (`2026-Ex-001-008-...`) that the current code does not produce.

### Manual run of 2 November 2026

The checklist was partly executed by hand on a local instance (Chromium, local test data, user Admin). Only what was actually observed is marked as verified.

| ID | Result | Evidence |
|---|---|---|
| P-01 | Verified for the upload itself: the PDF appears in the folder after the upload. The "button enabled again" part was not exercised | ![File uploaded](images/hu006-file-uploaded.png) |
| P-02 | Verified for the first file: code `001`. Continuity of the sequence was not exercised | Same screenshot |
| P-03 | Verified: the list shows the short hash `[c2c61966]` and the full 64 character SHA256 is in the tooltip of that label | Same screenshot |
| P-04 | Verified: `201-ENV-2026-001-c2c6196690-sample-report.pdf` | Same screenshot |
| P-05, P-06 | Not run | |
| P-07 | Verified: list view shows code, name and short hash | ![Item menu](images/hu009-file-menu.png) |
| P-08 | Verified: the index shows a truncated hash and not the physical path. The page needed close to a minute to load with the default folder tree | ![Electronic index](images/hu009-electronic-index.png) |
| P-09 to P-12 | Not run (search, empty folder state, upload button state, sticky header) | |

The test file was moved to the trash and restored during the run, which also exercised that flow:

![Trash](images/hu010-trash.png)

## Historical QA campaign

The original wiki reported 12 black box tests, 48 backend unit tests (PU-01 to PU-48) and 14 frontend unit tests (PF-01 to PF-14), all marked as passed, plus performance and accessibility findings. The table maps the campaign identifiers to the test files that exist today. The campaign pass results are historical and are not a statement about the current code.

### Backend (Pest)

| Campaign IDs | Test file | Area |
|---|---|---|
| PU-01, PU-02 | `Admin/ArchiveTest` | List archived PQRS, unarchive a PQR |
| PU-03 to PU-05 | `Admin/DashboardTest` | List PQRS, view thread, respond and generate PDF |
| PU-06 to PU-09 | `Admin/DependenceTest` | Create, duplicate name, update, protect "Ventanilla Unica" |
| PU-10 to PU-13 | `Admin/LoginTest` | Login success and failures, required fields |
| PU-14 to PU-16 | `Admin/NotificationsTest` | Notification filters, update user status |
| PU-17 to PU-20 | `Admin/SheetModuleTest` | Sheet access control, create, duplicate, edit |
| PU-21, PU-22 | `Admin/UserProfileTest` | Update profile, delete account |
| PU-23 to PU-26 | `Apprentices/LoginTest` | Approved and pending login, invalid credentials |
| PU-27, PU-28 | `Apprentices/RegistrationTest` | Registration stays pending, instructor notified |
| PU-29, PU-30 | `Apprentices/SentTest` | Own dependency only |
| PU-31, PU-32 | `Instructor/LoginTest` | Approved and pending login |
| PU-33 to PU-35 | `Instructor/NotificationsTest` | Filters, update apprentice status |
| PU-36 to PU-39 | `shared/CreatePqrsdTest` | Required fields, inactive sheet, attachments, valid PQR |
| PU-40, PU-41 | `shared/ElectronicIndexTest` | Yearly folder creation, list by year |
| PU-42 to PU-44 | `shared/ExplorerPdfTest` | Generate PDF, document type, apprentice restriction |
| PU-45 to PU-47 | `shared/ExcelGenerateTest` | Received and sent mapping, failure handling |
| PU-48 | `shared/UserManagementTest` | List users by role |

Test files added after the campaign (not in the PU list): `Admin/ArchiveAutoExpireTest`, `Admin/InstructorListTest`, `Admin/SentTest`, `Apprentices/ArchiveTest`, `Apprentices/DashboardTest`, `Apprentices/UserProfileTest`, `Instructor/ArchiveTest`, `Instructor/DashboardTest`, `Instructor/RegistrationTest`, `Instructor/SentTest`, `Instructor/UserProfileTest`, `ExplorerModuleTest`.

### Frontend (Vitest)

| Campaign IDs | Area | Current files |
|---|---|---|
| PF-01 to PF-04 | Authentication: render form, empty field validation, successful and failed login | `Admin/Login`, `Apprentices/Login`, `Instructor/Login` |
| PF-05 to PF-07 | Dashboard: render, data loading, role restriction | `Admin/Dashboard`, `Apprentices/Dashboard`, `Instructor/Dashboard` |
| PF-08 to PF-11 | Explorer: navigation, upload state, hash display, empty state | `Admin/Explorer` |
| PF-12 to PF-14 | Shared components: notifications, electronic index, forms | `shared/NotificationsSettings`, `shared/ElectronicIndex`, `shared/CreatePqrsd` |

### Execution context

The campaign combined functional, unit and manual testing in a development environment with Git version control. Manual reviews covered visual adjustments, form validation, responsive behavior and role based access. The original report concluded that overall functionality, validations, role security, module integration and user experience were approved. The complete evidence was kept in PDF annexes that are not part of the repository.

### Performance and accessibility findings

These non functional findings were recorded for Login, Registration, Dashboard, File Explorer, PQR, User Profile, Electronic Index, Departments and Requests. They are retained as open improvement items because no change in the code addresses them.

Performance:

- High initial load times (Largest Contentful Paint).
- Main thread blocking caused by long JavaScript execution.
- Non optimized images.
- Unnecessary resources loaded.
- Latency in server response.

Accessibility:

- Images without alternative text.
- Form elements without associated labels.
- Low contrast in some texts and buttons.
- Interactive components without accessible names.
