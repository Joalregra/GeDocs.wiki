# Credits and Licenses

## Development team

| Name | Role |
|---|---|
| Genesis Elizabeth Navas Lara | Documentation |
| Juan Manuel Velez | Backend |
| Lydia Sierra | Scrum Master |
| Luisa Coy | Backend |
| Sebastian Castellanos | Frontend |
| Johan Alexis Rendón Granada | Testing (QA) |
| Juan Camilo Sanchez Fernandez | Frontend and backend |
| Juan Manuel Rios Ricaurte | Frontend |
| Julio Alexis Hoyos | Full stack |

The project is a training project developed for SENA (Servicio Nacional de Aprendizaje, Colombia). Responsibilities per user story are listed on the [User Stories](User-Stories) page.

## Project license

- `composer.json` declares the license `MIT`. This value comes from the Laravel skeleton.
- The repository does not contain a `LICENSE` file. Without that file the declaration in `composer.json` is the only statement, and the copyright holder and year are not defined. The team should add a `LICENSE` file if the project is meant to be redistributed.

## Third party licenses

Licenses below are the values declared by the installed packages (`composer.lock` and `node_modules/*/package.json`, checked against upstream commit `4a17c20`). Re-check them with your package manager before redistributing the software.

### Backend (Composer)

| Package | Version in `composer.lock` | License |
|---|---|---|
| laravel/framework | 12.55.1 | MIT |
| inertiajs/inertia-laravel | 2.0.22 | MIT |
| laravel/sanctum | 4.3.1 | MIT |
| spatie/laravel-permission | 6.25.0 | MIT |
| barryvdh/laravel-dompdf | 3.1.2 | MIT |
| dompdf/dompdf | 3.1.5 | LGPL-2.1 |
| webklex/laravel-pdfmerger | 1.3.2 | MIT |
| setasign/fpdi | 2.6.6 | MIT |
| simplesoftwareio/simple-qrcode | 4.2.0 | MIT |
| maatwebsite/excel | 3.1.68 | MIT |
| phpoffice/phpspreadsheet | 1.30.2 | MIT |
| tightenco/ziggy | 2.6.2 | MIT |
| laraveles/spanish | 1.5.0 | MIT |
| laravel/breeze (dev) | 2.4.1 | MIT |
| pestphp/pest (dev) | 3.8.6 | MIT |

### Frontend (npm)

| Package | Installed version | License |
|---|---|---|
| react, react-dom | 18.3.1 | MIT |
| @inertiajs/react | 2.2.15 | MIT |
| vite | 7.1.12 | MIT |
| laravel-vite-plugin | 2.0.1 | MIT |
| tailwindcss, @tailwindcss/postcss | 4.1.16 | MIT |
| daisyui | 5.3.10 | MIT |
| @headlessui/react | 2.2.9 | MIT |
| @heroicons/react | 2.2.0 | MIT |
| @szhsin/react-menu | 4.5.1 | MIT |
| axios | 1.13.6 | MIT |
| sonner | 2.0.7 | MIT |
| pdfjs-dist | 5.5.207 | Apache-2.0 |
| vitest | 4.1.0 | MIT |
| @testing-library/react | 16.3.2 | MIT |
| jsdom | 29.0.0 | MIT |

### Database

MySQL Community Edition is distributed under the GNU General Public License version 2. The application connects to MySQL as a separate server and does not redistribute it.

The original wiki also listed OAuth2 and JWT, Docker and GitHub Actions. The project does not use any of them: authentication uses Laravel sessions and Sanctum tokens, there is no Docker configuration and there is no CI workflow.

## Regulatory references

The project was designed with the following Colombian and international references in mind. The code does not implement a certified compliance mechanism for any of them.

- Law 594 of 2000 (General Archives Law of Colombia).
- Law 1581 of 2012 (personal data protection). The PQRS form includes a consent statement.
- ISO 15489, records management.
- ISO 14721 (OAIS), reference model for digital preservation.
- Guidelines of the General Archive of the Nation about retention schedules (TRD).

## Related projects

- ORFEO: open source document management system used in Colombian public institutions. It is a reference for correspondence registration, retention schedules and document traceability.
- Institutional PQRS platforms used by public entities.
- Document management systems in universities and training centers.
- Institutional repositories on NAS or cloud storage.

## Tools used by the team

Visual Studio Code (editor), GitHub (version control), Figma (interface mockups), Postman (API testing), Laravel Pail (log viewer), Laravel Pint (code formatter), Laravel Sail (declared, not configured) and Concurrently (parallel development processes).

## Design resources

- Interface mockups in Figma: [Gestión Documental](https://www.figma.com/design/CivbQzrHOjt1lqVruvMF9x/Gesti%C3%B3n-Documental?node-id=390-519&t=BLVE68lb8aMjBG7q-0).
- Screenshots of the real interface: [Screenshots](Screenshots).
- Diagrams drawn with diagrams.net (draw.io). The editable files are in the `source` folder of the wiki repository, see [Architecture](Architecture#diagrams).
