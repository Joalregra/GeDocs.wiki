# Glossary

Terms used in the code, the interface and this wiki. The interface is in Spanish, so the Spanish term is given first where it appears on screen.

## Domain terms

| Term | Definition |
|---|---|
| SENA | Servicio Nacional de Aprendizaje, the Colombian national training institution for which GeDocs is developed |
| Ficha (sheet) | A SENA training group, identified by a number such as `3002085`. Stored in `sheet_numbers`. Instructors and apprentices are linked to sheets |
| Aprendiz (apprentice, learner) | A learner of a sheet. The role name in the code is `Aprendiz`. The original documentation also says "Learner" |
| Instructor | Teacher in charge of one or more sheets. Approves apprentice registrations of the sheet |
| Dependencia (dependency) | An organizational unit inside a sheet that receives and answers PQRS and owns folders. The role `Dependencia` belongs to staff of a dependency |
| Ventanilla Unica (single window) | The default dependency created with every sheet. It receives all PQRS that do not name another dependency. It is a dependency, not a role, and it cannot be renamed or deleted |
| PQRS | Peticiones, Quejas, Reclamos y Sugerencias: petitions, complaints, claims and suggestions submitted by citizens |
| Radicado | Registration number given to a received or sent document. In GeDocs it is a three digit number (see [Data Model](Data-Model#radicado-numbers)) |
| REC and ENV | Origin codes of attachments: `REC` received (from the citizen) and `ENV` sent (from the institution) |
| Acta (act) | Official minutes or record. In GeDocs it is only one document type of the PDF builder. Automatic acts are not implemented |
| Carta, circular, informe, constancia | Letter, circular, report and certificate: document types of the PDF builder |
| Constancia de Recibido | Receipt certificate PDF generated for a received PQR |
| Explorador (explorer) | The file explorer module |
| Indice electronico (electronic index) | Page that lists the files of a sheet, year and dependency with their code and hash |
| Papelera (trash) | Logical deletion area. Items have `active = false` and can be restored |
| Vencidos | Expired. Name of the menu item that lists archived PQRS whose deadline passed |
| Serie, Subserie, Seccion, Subseccion | Levels of the archival classification. In GeDocs they are labels in `folders.department`, not separate tables |
| TRD | Tabla de Retencion Documental (records retention schedule): an archival instrument that defines retention periods and final disposition. GeDocs does not implement a TRD entity. The "Generar TRD" button exports a PQRS register |
| Ley 594 de 2000 | Colombian General Archives Law |
| Ley 1581 de 2012 | Colombian personal data protection law, referenced in the PQRS form consent |

## Technical terms

| Term | Definition |
|---|---|
| Laravel | PHP web framework used for the backend |
| Inertia.js | Library that connects Laravel controllers with React pages without building a separate REST API for page rendering |
| React | JavaScript library used for the interface |
| Vite | Frontend build tool and development server |
| Tailwind CSS and daisyUI | Utility CSS framework and component library used for styling. The theme is named "GeDocs" |
| Sanctum | Laravel package for token and session based API authentication |
| Spatie Laravel Permission | Package that manages roles and permissions. Only roles are used |
| Eloquent | Laravel ORM |
| SPA | Single Page Application: pages update without a full reload |
| Soft delete | Logical deletion. The row stays in the table with a flag (`active = false`) or a `deleted_at` timestamp |
| SHA256 | Hash function used to fingerprint file contents |
| PDF/A | ISO standard for long term preservation of PDF documents. Not implemented in GeDocs |
| DomPDF | PHP library that renders HTML templates to PDF |
| FPDI and PDF merger | Libraries used to stamp a QR cover page and to merge PDFs |
| Pest and Vitest | Test frameworks for the backend and the frontend |
| Scheduler | Laravel task scheduler. It runs the automatic archiving of expired PQRS |
