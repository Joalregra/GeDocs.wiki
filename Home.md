# GeDocs

GeDocs is a document management system developed for SENA (Servicio Nacional de Aprendizaje, Colombia). It centralizes the administration of files organized by training group ("ficha") and the handling of PQRS (petitions, complaints, claims and suggestions), keeping a record of who received, assigned and answered each request.

This wiki documents the system as it exists in the code. It replaces the earlier documentation, which described features that were planned but not built. The upstream source repository is <https://github.com/LydiaSierra/GeDocs>. Content was verified against upstream commit `4a17c20` (2026-04-08).

![GeDocs inbox](images/hu008-inbox-filters.png)

*The inbox ("Bandeja de Entrada") of GeDocs. More screens are on the [Screenshots](Screenshots) page, and the original design is in the [Figma mockups](https://www.figma.com/design/CivbQzrHOjt1lqVruvMF9x/Gesti%C3%B3n-Documental?node-id=390-519&t=BLVE68lb8aMjBG7q-0).*

## What the system does today

- Registration with approval, login and password recovery for four roles: Admin, Instructor, Aprendiz and Dependencia.
- Administration of training groups (sheets), the users linked to them and their dependencies.
- A file explorer with a default archival folder tree per year, upload with a standardized file name and SHA256 hash, trash and restore, move, and download as single files or ZIP.
- PQRS handling: creation with attachments, assignment to a dependency, deadlines of 10, 15 or 30 days with color codes, response letters in PDF merged with supporting documents and sent by email, and automatic archiving of expired requests.
- A PDF builder for letters, circulars, acts, reports and certificates.
- An Excel register of received and sent PQRS.
- Notifications for new user registrations.

## What is not built yet

The original objectives included conversion to PDF/A, duplicate detection by hash, automatic acts, deadline blocking, audit history and notifications for deadlines. These are not implemented. The full list is in [Modules](Modules#not-implemented) and the status per requirement is in [User Stories](User-Stories).

## Where to start

| If you want to | Read |
|---|---|
| Install and run the project | [Getting Started](Getting-Started) |
| See the interface | [Screenshots](Screenshots) and the [Figma mockups](https://www.figma.com/design/CivbQzrHOjt1lqVruvMF9x/Gesti%C3%B3n-Documental?node-id=390-519&t=BLVE68lb8aMjBG7q-0) |
| Understand how it is built | [Architecture](Architecture) and [Data Model](Data-Model) |
| Know who can do what | [Roles and Permissions](Roles-and-Permissions) |
| See what each module does | [Modules](Modules) |
| Call the API | [API Reference](API-Reference) |
| Run or write tests | [Testing](Testing) |
| Check requirement status | [User Stories](User-Stories) and [Requirements Traceability](Requirements-Traceability) |
| See defects and risks | [Known Issues](Known-Issues) |
| Look up a term | [Glossary](Glossary) |
| Find the team and licenses | [Credits and Licenses](Credits-and-Licenses) |

## Project objective

Develop an integrated document management system that automates the upload, organization, classification and retrieval of documents, ensuring traceability, digital preservation and security.

Original specific objectives, kept as the project scope:

- Authentication and security: registration, login, password recovery and secure access.
- User and organization management: users, roles, groups, instructors and dependencies.
- Documents and structure: hierarchical folders, upload with metadata and classification.
- Regulation and traceability: deadline management, acts and PQRS handling.
- Access and control: search, download, deletion, restoration and archiving.
- Automation and notifications: alerts and automatic generation of acts and radicados.

## Technology summary

| Layer | Technology |
|---|---|
| Backend | PHP 8.2 or newer, Laravel 12, Sanctum, Spatie Laravel Permission |
| Frontend | React 18, Inertia.js 2, Vite 7, Tailwind CSS 4, daisyUI 5 |
| Documents | DomPDF, PDF merger and FPDI, Simple QrCode, Maatwebsite Excel |
| Database | MySQL 8 |
| Tests | Pest 3 and Vitest 4 |

The user interface is in Spanish only.
