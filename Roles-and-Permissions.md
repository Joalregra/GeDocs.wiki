# Roles and Permissions

Access control is implemented with Spatie Laravel Permission (roles only) combined with checks written directly in controllers and in the React interface. This page was verified against upstream commit `4a17c20` (2026-04-08).

## Roles

The `RoleSeeder` creates exactly four roles. The names are case sensitive.

| Role | Who it is | How the account is created |
|---|---|---|
| `Admin` | System administrator | Seeded (`obuitragon@sena.edu.co`) or created by another Admin |
| `Instructor` | SENA instructor in charge of one or more sheets | Self registration (needs Admin approval) or created by an Admin |
| `Aprendiz` | SENA learner ("apprentice") linked to a sheet | Self registration (needs approval from an instructor of the sheet) or created by an Admin |
| `Dependencia` | Staff of a dependency that answers PQRS | Created by an Admin only (`POST /api/users` with `role` set to `Dependencia`). Self registration accepts only Aprendiz and Instructor |

No permissions are defined. The Spatie `permission` middleware alias is registered but never used, and no seeder creates permissions. Examples in the original README that mention `administrador`, `crear usuarios` or `Admin|Instructor` role creation do not reflect the project.

## Middleware in use

| Alias | Class | Use |
|---|---|---|
| `role` | Spatie `RoleMiddleware` | `role:Admin\|Instructor` and `role:Admin` groups in `routes/api.php` |
| `roleCheck` | `App\Http\Middleware\RedirectIfNotPermission` | Applied only to `GET /sheets`. Redirects Aprendices to `/archive` |
| `auth`, `auth:sanctum`, `guest` | Laravel and Sanctum | Session or token authentication |

All other web routes require only `auth`. Authorization for the explorer is enforced partly in `ExplorerController` and mainly in the interface.

## Capability matrix

`Yes` means the action is allowed by the server. `UI only` means the interface hides it for some roles but the server route would accept the request (see [Known Issues](Known-Issues)).

| Capability | Admin | Instructor | Aprendiz | Dependencia |
|---|---|---|---|---|
| Log in (account status must not be `pending`) | Yes | Yes | Yes | Yes |
| Register by himself | No (seeded) | Yes | Yes | No |
| List and view users | All users | Users of own sheets, never Admins | UI hides the page | UI hides the page |
| Create users | Yes | No | No | No |
| Edit users | Yes | Only users with role Aprendiz, only own sheets | No | No |
| Delete users | Yes | Yes (no target check) | No | No |
| Approve or reject registrations | Instructor accounts | Aprendiz accounts of own sheets | No | No |
| Create, edit, delete sheets | Yes | No | No | No |
| List and view sheets | Yes | Yes | No | No |
| Add a user to a sheet | Yes | Only own sheets | No | No |
| Remove a user from a sheet | Yes | No | No | No |
| Manage dependencies | Yes | Own sheets | UI hides the page | UI hides the page |
| Browse the explorer | All sheets | Own sheets | Own sheets | All sheets (no restriction in code) |
| Create, rename, move, delete, restore folders and files | Yes | Yes | UI only | UI only |
| Upload files | Yes | Yes | Yes (API upload needs only login) | Yes |
| Download files and ZIP | Yes | Yes | Yes (web route) | Yes (web route) |
| Create a PQR | Yes | Yes | Yes | Yes (also anonymous through the API) |
| List PQRS | All | PQRS of own sheets | PQRS of own dependency | PQRS of own dependency and assigned to the user |
| Assign a dependency or a deadline to a PQR | Yes | Yes | UI only | UI only |
| Respond to a PQR (`/respond`, `/finalize`) | Yes | No | No | Yes, only if assigned or in the same dependency |
| Create a communication | Yes | Yes | Yes | Yes (no role check) |
| Archive a communication | Yes | No | No | Only for the own dependency |
| Export Excel report | Yes | Yes | No | No |
| Generate PDFs (builder) | Yes | Yes | Yes (web route) | Yes |

## Registration and approval

1. A visitor opens `/register` and chooses the role `Aprendiz` or `Instructor`. An Aprendiz also selects a sheet. Only active sheets that already have at least one instructor are offered.
2. The account is created with `status = pending`.
3. A `NewUserRegistered` database notification is created:
   - For an Instructor: sent to every Admin.
   - For an Aprendiz with a sheet: sent to the instructors of that sheet, or to all instructors when the sheet has none.
   - For an Aprendiz without a sheet: sent to the first Instructor found.
4. The new user is logged out and sent to `/login` with a message. Logging in with a pending account is refused.
5. The reviewer opens the notification in the interface (bell icon or the Notifications page) and approves or rejects the request. This calls `PUT /api/notifications/update/{id}/{state}` with `active`, `pending` or `rejected`.

A `rejected` account is not blocked at login, because the login check only tests for the exact value `pending`. See [Known Issues](Known-Issues).

## Role dependent behavior in the interface

| Area | Behavior |
|---|---|
| Main sidebar (Inbox, Sent, Expired, Explorer) | Every role sees the same four items |
| Settings menu | Profile and Dependencies: all roles. Aprendices page: Admin and Instructor. Instructors page and Sheets page: Admin only. Notifications: Admin and Instructor |
| Header notification bell | Admin and Instructor only |
| Explorer actions (new folder, edit, move, trash, "Generar TRD") | Admin and Instructor only |
| Notifications page | An Instructor sees requests from Aprendices, an Admin sees requests from Instructors |
| Archive (expired PQRS) table | An Aprendiz sees only the PQRS of the own dependency |

The interface reads the role from `auth.user.roles[0].name`, so a user with several roles is treated as having the first one.

### Settings menu of an Admin and of an Instructor

The same menu changes with the role. The Admin sees "Aprendices", "Instructores" and "Fichas":

![Settings menu of an Admin](images/hu002-users-list.png)

The Instructor sees, besides the profile entry, only "Aprendices", "Notificaciones" and "Dependencias", and receives the registration requests of the apprentices of their sheets:

![Settings menu of an Instructor](images/hu011-notifications.png)
