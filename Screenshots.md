# Screenshots

Screens of the running GeDocs interface, grouped by area. Each caption names the user story it illustrates (see [User Stories](User-Stories)) and, when useful, the module that describes it (see [Modules](Modules)).

The original design is in Figma: [Gestión Documental mockups](https://www.figma.com/design/CivbQzrHOjt1lqVruvMF9x/Gesti%C3%B3n-Documental?node-id=390-519&t=BLVE68lb8aMjBG7q-0). The real interface differs from the mockups in some places.

How they were taken: local instance with test data (see [Getting Started](Getting-Started#local-test-data-optional)), Chromium, 2 November 2026. Window size 1440 by 900 pixels unless the caption says otherwise. The interface is in Spanish only, so menu labels are quoted as they appear. Users: Admin, except the notification screens, which were taken as an Instructor.

## Contents

- [Access](#access)
- [PQRS](#pqrs)
- [File explorer](#file-explorer)
- [Electronic index and PDF builder](#electronic-index-and-pdf-builder)
- [Administration](#administration)
- [Notifications](#notifications)

## Access

Story HU001.

![Login](images/hu001-login.png)

*Login ("Iniciar sesion").*

![Registration](images/hu001-register.png)

*Registration. An Aprendiz also selects a sheet ("Ficha").*

![Forgot password](images/hu001-forgot-password.png)

*Password recovery.*

## PQRS

Stories HU007, HU008 and HU012.

![Inbox](images/hu008-inbox-filters.png)

*"Bandeja de Entrada" with search, type chips, month and sheet or dependency filter (HU008).*

![PQR reader panel](images/hu008-pqr-reader.png)

*Reader panel with the requester data, description, attachments and the response box (HU008).*

![Outbox](images/hu008-outbox.png)

*"Bandeja de Salida": answered and closed requests (HU008).*

![Deadline colors](images/hu007-deadline-colors.png)

*Deadline colors: green, yellow and red, and a request without deadline. Window of 1440 by 1250 pixels (HU007).*

![Deadline menu](images/hu007-deadline-menu.png)

*"Asignar fecha límite": 10, 15 or 30 days (HU007).*

![Dependency selector](images/hu004-dependency-selector.png)

*Assignment of the request to a dependency (HU004, HU008).*

![Expired section](images/hu007-expired-section.png)

*"Vencidos": archived requests (HU007).*

![PQR form](images/hu008-pqr-form.png)

*"Diligenciar PQRS" creation form (HU008).*

![Response letter editor](images/hu012-response-letter.png)

*Response letter editor, full page (HU012).*

![Response email](images/notification-email.png)

*Email received by the citizen when a PQR is answered (HU012).*

## File explorer

Stories HU003, HU005, HU006, HU009, HU010 and HU013.

![Sheets in the explorer](images/hu003-explorer-sheets.png)

*"Mis Fichas" (HU003).*

![Yearly periods](images/hu005-yearly-periods.png)

*"Periodos Anuales" (HU005).*

![Create year](images/hu005-create-year.png)

*"Crear Nuevo Año": generates the default folder structure (HU005).*

![Folder tree](images/hu005-folder-tree.png)

*"Carpetas" panel with sections, series and subseries expanded. Window of 1920 by 1080 pixels (HU005).*

![Explorer toolbar](images/hu009-explorer-toolbar.png)

*Toolbar with search, dependency filter, list and grid toggle and "Acciones" (HU009).*

![Acciones menu](images/hu003-explorer-actions.png)

*"Acciones": Nueva Carpeta, Subir Archivo, Crear PDF and Generar TRD (HU003).*

![Upload dialog](images/hu006-upload-modal.png)

*"Subir archivos" (HU006).*

![File selected for upload](images/hu006-upload-selected.png)

*File selected in the upload dialog (HU006).*

![File uploaded](images/hu006-file-uploaded.png)

*Uploaded file with the standardized name and the short hash (HU006).*

![File menu](images/hu009-file-menu.png)

*Item menu: Descargar, Detalles, Editar, Mover and Mover a la papelera (HU009).*

![File details](images/hu009-file-details.png)

*"Detalles" of a file (HU009).*

![Selection bar](images/hu013-selection-bar.png)

*Selection bar with the download button (HU013).*

![Confirm deletion](images/hu010-confirm-trash.png)

*"Confirmar Eliminación" (HU010).*

![Trash](images/hu010-trash.png)

*"Archivo / Papelera" with a restorable file (HU010).*

![Empty trash](images/hu010-trash-empty.png)

*Empty trash (HU010).*

## Electronic index and PDF builder

Stories HU009 and HU012.

![Electronic index](images/hu009-electronic-index.png)

*"Indice Electrónico" of a dependency (HU009). It can take close to a minute to load with the default folder tree, see [Known Issues](Known-Issues).*

![PDF builder](images/hu012-create-pdf.png)

*"Crear PDF" (HU012).*

## Administration

Stories HU002, HU003 and HU004.

![Apprentices list](images/hu002-users-list.png)

*"Lista de Aprendices" and the settings menu of an Admin (HU002).*

![User details](images/hu002-users-detail.png)

*"Detalles de Usuario" (HU002).*

![Sheets list](images/hu003-sheets.png)

*"Lista de Fichas" (HU003).*

![Dependencies](images/hu004-dependencies.png)

*"Dependencias" (HU004).*

## Notifications

Story HU011. Taken as an Instructor.

![Notifications](images/hu011-notifications.png)

*Notifications with a pending "Nuevo Aprendiz" request.*

![Access request](images/hu011-notification-detail.png)

*"Solicitud de Acceso" with "Aceptar" and "Rechazar".*
