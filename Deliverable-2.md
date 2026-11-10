# Deliverable No. 2
  
## 1. Team and Roles
 
**Project name:** Safety Rental
 
| Role | Member | Main responsibility |
|---|---|---|
| Main Architect | Isabella Ocampo Sánchez | GitHub, planning, coordination, review, README, Docker, GCP and delivery |
| D1 – Usability Developer / Architect | Isabella Cadavid Posada | Interface, forms, languages and usability follow-up |
| D2 – Backend Developer | Wendy Vanessa Atehortúa | MVC, services, dependency inversion, unit tests and class diagram |
| D3 – Integrations Developer | Alejandro Correa | Own API, two external consumptions and architecture diagram |
 
---
 
## 2. Corrections from Deliverable 1
  
| # | Correction requested by the instructor | Status | Responsible | Evidence (PR / commit) |
|---|---|---|---|---|
| 1 | [Correction] | ✅ Done / ⏳ Pending | [Name] | [Link] |
| 2 | [Correction] | | | |
| 3 | [Correction] | | | |
 
---
 
## 3. Updated Class Diagram
 
**Link:** [Safety Rental Class Diagram v2]([LINK_DRIVE])
 
<img width="1432" height="1124" alt="Class Diagram v2" src="[URL_IMAGEN]" />
### Class Diagram Description
 
[Describe brevemente el diagrama: qué clases incluye ahora (modelos, controladores, servicios, interfaces) y qué cambió respecto al Deliverable 1.]
 
### Main Classes
 
#### Models
- **[Model]:** [description]
- **[Model]:** [description]
#### Controllers
- **[Controller]:** [description]
#### Services
- **[Service]:** [description]
#### Interfaces and Implementations (Dependency Inversion)
- **[InterfaceName]** → **[ConcreteClassA]**, **[ConcreteClassB]**
### Relationships Between Classes
 
- **[ClassA] ↔ [ClassB]:** [type of relationship and why]
- **[InterfaceName] ← [ConcreteClassA]:** implements
- **[InterfaceName] ← [ConcreteClassB]:** implements
### Changes from Deliverable 1
 
- [Change 1]
- [Change 2]
---
 
## 4. Updated Architecture Diagram
 
**Link:** [Safety Rental Architecture Diagram v2]([LINK_DRIVE])
 
<img width="800" height="750" alt="Architecture Diagram v2" src="[URL_IMAGEN]" />
<!-- Obligatorio: mostrar cómo apps externas se comunican con TUS servicios y cómo TU app se comunica con otros servicios. -->
 
### Architecture Diagram Description
 
[Resumen general: patrón MVC, capas, servicios, despliegue en Docker/GCP.]
 
### Client
[Description]
 
### Middleware, Routes, Controllers, Views, Models, Policies
[Description of each layer, keeping consistency with the code.]
 
### Services Layer
[Services created to separate business logic from controllers.]
 
### Persistence
[Eloquent, MySQL / Cloud SQL, migrations.]
 
### Incoming Communication (external apps → our services)
 
| External consumer | Endpoint consumed | Format |
|---|---|---|
| [Following team's app] | `[GET /api/...]` | JSON |
| [Other] | | |
 
### Outgoing Communication (our app → other services)
 
| Service | Provider | Purpose | Where it is used |
|---|---|---|---|
| [Preceding team's API] | Team [#] | [Purpose] | `/[route]` |
| [Third-party API] | [Company] | [Purpose] | [View / header] |
 
### Deployment Architecture
 
`GitHub → GitHub Actions → Docker Hub → Watchtower → Docker container on GCP VM → Cloud SQL`
 
### Relationships Between Layers
 
- **Client ↔ Server:** [description]
- **Controllers → Services:** [description]
- **Services → Models / External APIs:** [description]
---
 
## 5. Usability
 
**Usability Architect:** [Name]
**GitHub Project (usability tasks):** [Link to project board]
 
### Usability Checklist
 
| Aspect | Verified | Notes |
|---|---|---|
| All views share the same visual structure (colors, backgrounds, fonts) | ☐ | |
| Forms are well designed and structurally coherent | ☐ | |
| Forms keep entered data when there are errors (`old()`; passwords and files are not repopulated) | ☐ | |
| Fields use the right type (text, select, radio, textarea, date, etc.) | ☐ | |
| Easy-access buttons (main menu, side menus, footer) | ☐ | |
| **Optional:** breadcrumb navigation | ☐ | |
| **Optional:** responsive (desktop and mobile) | ☐ | |
 
### Usability Issues Found and Fixed
 
| # | Issue | View / Form | Assigned to | Status |
|---|---|---|---|---|
| 1 | [Issue] | [View] | [Name] | ✅ |
| 2 | [Issue] | | | |
 
### Screenshots
 
| Before | After |
|---|---|
| <img width="400" src="[URL]" /> | <img width="400" src="[URL]" /> |
 
---
 
## 6. Internationalization (2 Languages)
 
- **Languages supported:** English (`en`) and Spanish (`es`)
- **Language files:** `lang/en/*.php`, `lang/es/*.php`
- **Language selector:** [where it is located and how the choice persists, e.g. session / `LocaleController`]
- **Rule followed:** no hard-coded text in controllers or views; everything uses `__()` / `@lang`.
| Screen | English | Spanish |
|---|---|---|
| [Home] | <img width="350" src="[URL]" /> | <img width="350" src="[URL]" /> |
| [Form] | <img width="350" src="[URL]" /> | <img width="350" src="[URL]" /> |
 
---
 
## 7. Unit Tests
 
| # | Test | File | What it verifies |
|---|---|---|---|
| 1 | `[testName]` | `tests/Unit/[File].php` | [Description] |
| 2 | `[testName]` | `tests/Unit/[File].php` | [Description] |
 
**How to run:**
 
```bash
php artisan test
```
 
**Result:**
 
<img width="600" alt="Test results" src="[URL_CAPTURA]" />
---
 
## 8. Own Web Service (JSON)
 
**Provider team:** Safety Rental
**Consumed by:** Team [#] – [Project name]
 
### Endpoint
 
```
GET [http://IP_O_DOMINIO/api/ruta]
```
 
### Fields
 
| Field | Type | Description |
|---|---|---|
| `id` | integer | [Description] |
| `[field]` | string | [Description] |
| `url` | string | Direct link to the item's detail view |
 
### Example Response
 
```json
{
  "data": [
    {
      "id": 1,
      "name": "[Example]",
      "url": "http://[IP]/[route]/1"
    }
  ]
}
```
 
### Error Handling
 
[What the service returns when there is no data or an error occurs.]
 
---
 
## 9. Consumption of the Preceding Team's Service
 
**Provider team:** Team [#] – [Project name]
**Their endpoint:** `[URL]`
**Route in our app:** `/[route]` (e.g. `/productos-aliados`)
 
| Component | File |
|---|---|
| Service | `app/Services/[File].php` |
| Controller | `app/Http/Controllers/[File].php` |
| Route | `routes/web.php` |
| View | `resources/views/[file].blade.php` |
 
**Error handling:** [HTTP errors, timeout, empty data, no connection.]
 
<img width="700" alt="Allied service view" src="[URL_CAPTURA]" />
---
 
## 10. Third-Party Service Consumption
 
**Service:** [Name of the API, e.g. weather API]
**Provider:** [Company]
**Purpose:** [What it shows and why]
**Where it appears:** [Header / specific view]
**Configuration:** URL and key stored in environment variables (`[VARIABLE_NAME]`), never in the repository.
**Error handling:** [HTTP errors, timeout, empty data, no connection.]
 
<img width="700" alt="Third-party service" src="[URL_CAPTURA]" />
---
 
## 11. Dependency Inversion
 
**Feature:** [e.g. PDF and Excel reports / payment simulation / data loading]
 
| Element | Name | Location |
|---|---|---|
| Interface | `[InterfaceName]` | `app/[Path]/[InterfaceName].php` |
| Concrete class A | `[ClassA]` | `app/[Path]/[ClassA].php` |
| Concrete class B | `[ClassB]` | `app/[Path]/[ClassB].php` |
| Binding | `AppServiceProvider` | `app/Providers/AppServiceProvider.php` |
 
### How it works
 
[Explain how the interface is injected into the controller/service and how to switch between the two implementations.]
 
```php
// Example of the binding
$this->app->bind([InterfaceName]::class, [ClassA]::class);
```
 
---
 
## 12. Docker Deployment on GCP and Continuous Deployment
 
**Application IP:** [http://IP_GCP](http://IP_GCP)
**Domain (optional):** [http://domain]
**Docker Hub image:** `iocampos1/safetyrental`
 
### Deployment Flow
 
```
git push / merge to main
        ↓
GitHub Actions (builds image)
        ↓
Docker Hub (publishes iocampos1/safetyrental:latest)
        ↓
Watchtower (detects new image on GCP VM)
        ↓
Container updated automatically
```
 
### Required GitHub Secrets (names only)
 
`DOCKERHUB_USER`, `DOCKERHUB_TOKEN1`, `APP_KEY`, `APP_URL`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `[API_KEY_NAME]`
 
### Workflow
 
File: `.github/workflows/docker-image.yml`
 
- **Pull request to `main`:** builds the image only (validation).
- **Push / merge to `main`:** builds and publishes the image to Docker Hub.
### Commands on the GCP VM
 
```bash
# Run the container from the Docker Hub image
docker run -d --name safetyrental -p 80:80 --restart unless-stopped iocampos1/safetyrental:latest
 
# Run Watchtower
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --interval 60 safetyrental
```
 
### Evidence
 
- [ ] GitHub Actions run ✅ → <img width="500" src="[URL]" />
- [ ] Image updated on Docker Hub → <img width="500" src="[URL]" />
- [ ] Watchtower log updating the container → <img width="500" src="[URL]" />
- [ ] Change visible in the app without touching the VM → <img width="500" src="[URL]" />
---
 
## 13. Additional Improvements
 
<!-- Pagination, file upload, better fakers, side menus, home banner, etc. Deja solo las que realmente implementaron. -->
 
| Improvement | Description | Responsible |
|---|---|---|
| Pagination | [Where it was applied] | [Name] |
| File upload | [What is uploaded] | [Name] |
| Faker / seeders | [What improved] | [Name] |
| Side menu | [Description] | [Name] |
| Home banner | [Description] | [Name] |
| [Other] | | |
 
---
 
## 15. Laravel Implementation
 
**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)
 
**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)
 
**GCP Link:** [Safety Rental](http://[IP_GCP]/)
 
**Docker Hub:** [iocampos1/safetyrental](https://hub.docker.com/r/iocampos1/safetyrental)