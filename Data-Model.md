# Data Model

This page describes the database as it exists after all migrations in `database/migrations` have run (27 migration files). It was verified against the code at upstream commit `4a17c20` (2026-04-08).

The reference database engine is MySQL 8. Some queries use MySQL-only syntax (`REGEXP`, `CAST(... AS UNSIGNED)`), so SQLite is only suitable for the automated test suite (see [Testing](Testing)).

## Relationship summary

```
roles >--< users (model_has_roles)            roles >--< permissions (role_has_permissions)
users >--< sheet_numbers (sheet_number_user)
sheet_numbers 1--< dependencies               (dependencies.sheet_number_id)
sheet_numbers 1--< folders                    (folders.sheet_number_id)
sheet_numbers 1--< p_q_r_s                    (p_q_r_s.sheet_number_id)
sheet_numbers 1--1 dependencies               (sheet_numbers.ventanilla_unica_id, logical only, no foreign key)
dependencies  1--< users                      (users.dependency_id)
dependencies  1--< p_q_r_s                    (p_q_r_s.dependency_id)
users         1--< p_q_r_s                    (p_q_r_s.user_id = creator, p_q_r_s.responsible_id = assignee)
folders       1--< folders                    (folders.parent_id, logical only, no foreign key)
folders       1--< files                      (files.folder_id)
p_q_r_s       1--< comunications              (comunications.pqr_id)
p_q_r_s       1--< attached_supports          (attached_supports.pqr_id)
comunications 1--< attached_supports          (attached_supports.comunication_id)
users         1--< notifications              (polymorphic, notifiable_type + notifiable_id)
```

Spanish domain terms used in table and column names are explained in the [Glossary](Glossary).

## Application tables

### users

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| type_document | string, nullable | For example CC, TI, CE |
| document_number | integer, unique | Validated as a string by the controllers but stored as an integer |
| status | string, default `pending` | Values used by the code: `pending`, `active`, `rejected` |
| name | string | |
| email | string, unique | |
| email_verified_at | timestamp, nullable | |
| password | string | Hashed |
| profile_photo | string, nullable | URL of the uploaded photo |
| pdf_footer_text | text, nullable | Per-user default footer for generated PDFs |
| pdf_logo_path | string, nullable | Per-user default logo for generated PDFs |
| dependency_id | bigint, nullable, foreign key to dependencies | No ON DELETE rule |
| remember_token, created_at, updated_at | | |

Model traits: `HasFactory`, `Notifiable`, `HasApiTokens`, `HasRoles`.

### sheet_numbers (training groups, "fichas")

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| number | string, unique | Sheet number, for example `3002085` |
| active | boolean, nullable, default false | Set through the update endpoint. Activating one sheet deactivates all others (see [Known Issues](Known-Issues)) |
| state | string, nullable, default `Activa` | The model scope `active()` excludes the states `Cancelada` and `Finalizada`. This scope, not the `active` column, decides which sheets are usable |
| ventanilla_unica_id | bigint, nullable | Points to the "Ventanilla Unica" dependency of the sheet. No foreign key constraint |
| created_at, updated_at, deleted_at | | Soft deletes enabled |

### dependencies

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| name | string | Unique per sheet only through a validation rule, not a database constraint |
| sheet_number_id | bigint, not null, foreign key to sheet_numbers | ON DELETE CASCADE |
| created_at, updated_at | | |

Every sheet gets a dependency named `Ventanilla Unica` (single window) when it is created. That dependency cannot be renamed or deleted.

### sheet_number_user (pivot)

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| user_id | bigint, foreign key to users | ON DELETE CASCADE |
| sheet_number_id | bigint, foreign key to sheet_numbers | ON DELETE CASCADE |
| created_at, updated_at | | There is no unique constraint on the pair |

### folders

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| name | string | |
| parent_id | integer, nullable | Self reference. No foreign key constraint |
| active | boolean, default true | `false` means the folder is in the trash |
| folder_code | string, nullable | Code used to build file names |
| year | integer, nullable | Only set on year folders |
| department | string, not null | Level label, see below |
| sheet_number_id | bigint, nullable, foreign key to sheet_numbers | ON DELETE SET NULL |
| created_at, updated_at | | |

The `department` column is the only thing that distinguishes a series or subseries from an ordinary folder. There are no separate series or subseries tables. Values found in the code: `Año` (year), `sección`, `Subsección`, `Serie`, `Subserie` (also written `SubSerie`).

`Folder::getFullHierarchyCode()` builds the file name prefix from the `folder_code` of every ancestor, skipping year levels. Series and subseries levels are joined with `.`, other levels with `-`.

### files

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| name | string | Standardized name, see [Modules](Modules#file-explorer) |
| path | string | Path on the `public` disk |
| extension, mime_type | string | |
| size | bigint | Bytes |
| active | boolean, default true | `false` means the file is in the trash |
| file_code | string, nullable | Three digit sequence, for example `008` |
| hash | string, nullable | SHA256. Full 64 characters for explorer uploads, 8 to 10 characters for generated PDFs. Not unique |
| folder_id | bigint, nullable, foreign key to folders | ON DELETE CASCADE |
| created_at, updated_at | | |

### p_q_r_s (PQRS requests)

The table name is the result of Laravel pluralizing the model `PQR`.

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | The numeric id, zero padded to three digits, is used as the received "radicado" |
| sender_name | string, nullable | |
| description | text | Maximum 1000 characters through the API |
| affair | string | Subject |
| request_type | string, not null | `Peticion`, `Queja`, `Reclamo`, `Sugerencia`, `Otro` |
| document_type | string, nullable | `CC`, `TI`, `CE` |
| document | string, nullable | Identification number |
| email | string, nullable | Email used for replies |
| user_id | bigint, nullable, foreign key to users | Creator, null for anonymous requests. ON DELETE CASCADE |
| responsible_id | bigint, nullable, foreign key to users | Assignee. ON DELETE CASCADE |
| dependency_id | bigint, nullable, foreign key to dependencies | Destination. ON DELETE CASCADE |
| sheet_number_id | bigint, nullable, foreign key to sheet_numbers | No ON DELETE rule |
| response_days | smallint, nullable | `10`, `15` or `30` |
| response_time | date, nullable | Deadline |
| state | boolean, default false | `true` once answered |
| archived | boolean, default false | Also set automatically when the deadline passes |
| response_status | string, default `pending` | `pending`, `responded`, `closed` |
| response_message | text, nullable | |
| response_date | timestamp, nullable | |
| created_at, updated_at | | |

There is no radicado column. See [Radicado numbers](#radicado-numbers).

### comunications

The spelling `comunications` (one "m") is the real table and model name.

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| pqr_id | bigint, foreign key to p_q_r_s | ON DELETE CASCADE |
| message | longtext | |
| requires_response | boolean, default false | |
| response_uuid | uuid, nullable, unique | Public reply link token |
| response_expires_at | timestamp, nullable | Seven days after creation |
| response_used | boolean, default false | |
| sender_type | string, default `system` | Not fillable, always `system` |
| archived | boolean, default false | |
| created_at, updated_at | | |

Indexes: `(response_uuid, response_used)` and `(response_expires_at)`.

### attached_supports

| Column | Type | Notes |
|---|---|---|
| id | bigint, primary key | |
| name, path, type | string | `type` holds the file extension |
| origin | string, default `pqr` | Values written by the code: `REC` and `RECIBO` (received), `ENV` (sent), `pqr` (default) |
| size | bigint | Bytes |
| pqr_id | bigint, not null, foreign key to p_q_r_s | ON DELETE CASCADE |
| comunication_id | bigint, nullable, foreign key to comunications | ON DELETE CASCADE |
| hash | string, not null | Content hash only for generated response PDFs. Other paths store a random value |
| no_radicado | string, not null | Three digit number |
| created_at, updated_at | | |

## Authorization tables (Spatie Laravel Permission)

`roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions`. Teams are disabled. Only roles are seeded. No permissions are created anywhere in the code, so the `permission` middleware is never used. See [Roles and Permissions](Roles-and-Permissions).

## Framework tables

| Table | Purpose |
|---|---|
| personal_access_tokens | Sanctum API tokens. Tokens never expire (`expiration` is null) |
| notifications | Laravel database notifications (uuid primary key, polymorphic notifiable, JSON `data`, `read_at`) |
| password_reset_tokens | Password reset flow |
| sessions | Session storage. Used only when `SESSION_DRIVER=database`; `.env.example` sets `SESSION_DRIVER=cookie` |
| cache, cache_locks | Cache storage (`CACHE_STORE=database` in `.env.example`) |
| jobs, job_batches, failed_jobs | Queue storage (`QUEUE_CONNECTION=database`). No queued jobs exist in the code today |
| migrations | Migration history |

## Conventions and enumerations

### Radicado numbers

A radicado is the registration number of a document. The code produces three different three digit numbers and none of them is protected by a database lock or a unique constraint:

| Kind | How it is computed | Where |
|---|---|---|
| Received (REC) | The PQR id padded to three digits | `Api/PQRController.php` |
| Sent (ENV) | `max(attached_supports.no_radicado where origin = ENV, files.file_code) + 1` | `PdfController::getNextEnvConsecutive` |
| Explorer file code | `max(files.file_code) + 1` | `FolderController::upload` |

### File name format

```
{hierarchy code}-ENV-{year}-{sequence}-{first 10 hash characters}-{original file name}
```

Example: `110-120.2-ENV-2026-008-a1b2c3d4e5-report.pdf`. The generated response PDFs use the same pattern without the original name.

### Seeded data

`php artisan db:seed` runs `RoleSeeder` only. It creates the roles `Admin`, `Instructor`, `Aprendiz` and `Dependencia`, plus one administrator account (`obuitragon@sena.edu.co`, status `active`). The seeders `SheetSeeder`, `FoldersSeeder` and `PQRSeeder` exist but are not called by `DatabaseSeeder`.

The default folder tree (63 nodes of sections, subsections, series and subseries) is created by `app/Services/FolderStructureService.php`, either when a year folder is created or when the Explorer is opened for a sheet that has no folder for the current year.

## Diagram

![Entity relationship diagram of the application tables](images/data-model-er.png)

Source: [data-model-er.drawio](https://raw.githubusercontent.com/wiki/Joalregra/GeDocs/source/data-model-er.drawio)

The diagram follows the relationship summary at the top of this page. Framework tables (cache, jobs, sessions, tokens) and the Spatie pivot tables are intentionally left out. Dashed lines are links without a foreign key. Crow's foot symbols: a bar means one, a circle means optional, a fork means many.
