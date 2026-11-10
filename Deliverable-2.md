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

- **User:** cliente o administrador. Guarda nombre, apellido, fecha de nacimiento, dirección, licencia, contacto de emergencia, identificación, EPS, correo y contraseña. Roles `admin` y `customer`.
- **Car:** vehículo rentable. Placa, color, SOAT, licencia de tránsito, tarifa diaria, kilometraje, imagen, descripción y estado `Active` o `Deactivated`.
- **Category:** marca, modelo, tipo y capacidad de pasajeros y maletas. Un carro pertenece a una categoría.
- **Location:** sede de entrega. Nombre, dirección, sede, teléfono y ciudad.
- **Reservation:** reserva de un cliente. Código, estado (`pending`, `confirmed`, `cancelled`, `completed`), fechas, carro y sede. Calcula días y total.
- **Payment:** pago simulado de una reserva. Código, monto, método (`Credit Card`, `Debit Card`, `Bank Transfer`, `PSE Debit`), código de transacción y estado (`pending`, `completed`, `refunded`, `failed`).

#### Controllers

- **Authentication:** `LoginController`, `RegisterController`, `ForgotPasswordController`, `ResetPasswordController`, `VerificationController`.
- **User:** `WelcomeController`, `HomeController`, `ProfileController`, `CatalogController`, `LocationController`, `ReservationController`, `PaymentController`, `ReceiptController`, `LocaleController`.
- **Admin:** `DashboardController`, `CarController`, `CategoryController`, `LocationController`, `ReservationController`, `PaymentController`, `CarRankingController`, `MetricsController`, `UserController`.
- **Integraciones, en el PR #72:** `VehicleApiController`, `PartnerController`, `RouteEstimateController`.

#### Helpers

- **PartnerFleetHelper:** consume el JSON del equipo anterior y normaliza los vehículos.
- **GoogleRoutesHelper:** calcula distancia y duración con Google Maps Routes API.
- **ReservationPricingUtil:** calcula el valor de la reserva.
- **ReservationCodeGenerator:** genera el código de la reserva.
- **ImageUrlResolver:** resuelve la URL de la imagen del carro.
- **LocationReferenceChecker:** comprueba si una sede todavía está referenciada.

#### Interfaces and Implementations (Dependency Inversion)

En el PR [#69](https://github.com/IsabellaCada2506/safety-rental/pull/69), todavía sin merge:

- **ReportGenerator** → **PdfReportGenerator**, **ExcelReportGenerator**

### Relationships Between Classes

- **Category ↔ Car:** uno a muchos. Cada carro pertenece a una categoría y la categoría agrupa varios carros.
- **Location ↔ Car:** uno a muchos. El carro está asignado a una sede.
- **Location ↔ Reservation:** uno a muchos. La reserva se recoge en una sede.
- **User ↔ Reservation:** uno a muchos. El cliente crea varias reservas.
- **Car ↔ Reservation:** uno a muchos. Un carro puede tener varias reservas en el tiempo.
- **Reservation ↔ Payment:** una reserva tiene un pago principal y también el historial de pagos.
- **ReportGenerator ← PdfReportGenerator:** implements.
- **ReportGenerator ← ExcelReportGenerator:** implements.
- **ReservationPolicy y PaymentPolicy:** autorizan las acciones del cliente y del administrador sobre reservas y pagos.

### Changes from Deliverable 1

PENDIENTE de contrastar con el diagrama del entregable 1. Con el código actual, los agregados visibles frente a un diagrama que solo tuviera usuarios son:

- Modelos `Car`, `Category`, `Location`, `Reservation` y `Payment`, con sus relaciones.
- Separación de controladores en `Admin`, `User` y `Authentication`.
- Políticas, Form Requests y utilidades de precio, código e imagen.
- API pública, consumo del equipo anterior y Google Routes, en el PR #72.
- Interfaz `ReportGenerator` con PDF y Excel, en el PR #69.
---
 
## 4. Updated Architecture Diagram
 
**Link:** [Safety Rental Architecture Diagram v2]([LINK_DRIVE])
 
<img width="800" height="750" alt="Architecture Diagram v2" src="[URL_IMAGEN]" />
<!-- Obligatorio: mostrar cómo apps externas se comunican con TUS servicios y cómo TU app se comunica con otros servicios. -->
 
### Architecture Diagram Description

Safety Rental es una aplicación Laravel 13 con patrón MVC. El navegador habla con rutas web y vistas Blade. Otro equipo consume el catálogo JSON. El servidor sale hacia la API del equipo anterior y hacia Google Maps Routes API. La persistencia es Eloquent sobre MySQL. El despliegue pedido por la plantilla (Docker Hub, Watchtower y una VM de GCP) todavía no está en el repositorio. El diagrama del PR #73 propone Cloud Run. Usen en la entrega el flujo que realmente dejen funcionando.

### Client

El cliente es el navegador. El visitante ve la página de bienvenida, el registro y el login. El cliente autenticado y verificado usa catálogo, sedes, reservas, pago y perfil. El administrador usa el panel, carros, categorías, sedes, reservas, pagos, ranking, métricas y usuarios. La barra de navegación y el pie viven en `resources/views/layouts/app.blade.php`.

### Middleware, Routes, Controllers, Views, Models, Policies

- **Routes:** `routes/web.php`. Cada ruta apunta a un método de controlador. No hay closures de negocio.
- **Middleware:** `auth`, `guest`, `verified`, `signed`, `admin` (`EnsureUserIsAdmin`), `user` (`EnsureUserIsUser`) y `SetLocale`.
- **Controllers:** reciben el Form Request ya validado, arman `$viewData` y devuelven vista, redirección o JSON.
- **Views:** Blade bajo `resources/views`, agrupadas en `authentication`, `user` y `admin`. Comparten `layouts.app` y la navbar.
- **Models:** Eloquent en `app/Models`, con getters y setters.
- **Policies:** `ReservationPolicy` y `PaymentPolicy`.

### Services Layer

La lógica externa no está en controladores. Está en helpers:

- `app/Helpers/PartnerFleetHelper.php`
- `app/Helpers/GoogleRoutesHelper.php`

La lógica de dominio que no es HTTP está en `app/Utils`: precio, código de reserva, imagen y referencias de sede. No existe la carpeta `app/Services`.

### Persistence

Eloquent con MySQL. En local la base se llama `safety_rental`. Migraciones en `main`:

- usuarios, sesiones y tokens de restablecimiento
- `categories`, `cars`, `locations`, `reservations`, `payments`
- `location_id` en carros y `reservation_id` en pagos

Seeders: `UserSeeder`, `CategorySeeder`, `CarSeeder`, `LocationSeeder`, `ReservationSeeder`, `PaymentSeeder`.

### Incoming Communication (external apps → our services)

Implementado en el PR #72. En `main` todavía no está.

| External consumer | Endpoint consumed | Format |
|---|---|---|
| PENDIENTE: equipo y nombre del proyecto que consume la API | `GET /api/vehicles` | JSON |
| PENDIENTE: el mismo equipo, detalle de un vehículo | `GET /api/vehicles/{id}` | JSON |

### Outgoing Communication (our app → other services)

| Service | Provider | Purpose | Where it is used |
|---|---|---|---|
| API de flota del equipo anterior. PENDIENTE: número, nombre y URL | Equipo anterior. El diagrama interno dice Team 05; hay que confirmarlo | Mostrar vehículos aliados | `GET /partners` |
| Google Maps Routes API | Google | Distancia y duración en carro hasta una sede | `GET /route-estimates` |

### Deployment Architecture

PENDIENTE. El `Dockerfile` existe solo en el PR #73 (`php:8.3-cli`, puerto 8000, `php artisan serve`). No hay workflow de GitHub Actions, ni imagen publicada verificada, ni IP.

Cuando el despliegue de la plantilla quede hecho, el flujo es:

`GitHub → GitHub Actions → Docker Hub → Watchtower → Docker container on GCP VM → Cloud SQL`

Si entregan Cloud Run, cambien esta línea para que coincida con el diagrama y con la VM real. No dejen las dos versiones.

### Relationships Between Layers

- **Client ↔ Server:** el navegador envía formularios HTTPS y recibe Blade. La sesión guarda al usuario y el idioma.
- **Controllers → Helpers / Utils:** el controlador no llama APIs externas ni calcula el precio. Delega en `PartnerFleetHelper`, `GoogleRoutesHelper` y `ReservationPricingUtil`.
- **Helpers / Models → MySQL y APIs externas:** los modelos persisten con Eloquent. Los helpers hacen el HTTP y traducen errores de configuración, conexión, timeout, HTTP, cuerpo vacío y JSON inválido.
---
 
## 5. Usability

**Usability Architect:** Isabella Cadavid Posada

**GitHub Project (usability tasks):** https://github.com/users/IsabellaCada2506/projects/1

### Usability Checklist

Marquen la casilla solo después de ver la pantalla. Lo que sigue es lo que el código de `main` ya permite afirmar.

| Aspect | Verified | Notes |
|---|---|---|
| All views share the same visual structure (colors, backgrounds, fonts) | ☑ en código | Todas extienden `layouts.app`, con Bootstrap 5.3.3, navbar `safety-navbar` y las mismas fuentes. Falta la captura. |
| Forms are well designed and structurally coherent | ☑ en código | Registro, perfil, carro, categoría, sede, reserva y pago comparten el layout. Falta recorrerlos y anotar defectos. |
| Forms keep entered data when there are errors (`old()`; passwords and files are not repopulated) | ☑ en código | `old()` está en crear y editar carro, categoría, sede, usuario, login, registro, recuperar contraseña, perfil, pago y reserva. Confirmen que las contraseñas no se rellenan. |
| Fields use the right type (text, select, radio, textarea, date, etc.) | ☐ | PENDIENTE: revisar en el navegador email, password, date, select y number. |
| Easy-access buttons (main menu, side menus, footer) | ☑ menú principal | La navbar lleva a inicio, catálogo, reservas, perfil y administración. No hay menú lateral. |
| **Optional:** breadcrumb navigation | ☐ | No aparece en las vistas de `main`. Déjenlo sin marcar si no lo agregan. |
| **Optional:** responsive (desktop and mobile) | ☐ | El layout tiene `viewport` y Bootstrap. PENDIENTE: captura de celular y de escritorio. |
 
### Usability Issues Found and Fixed - pendiente 
 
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
- **Language files:** `lang/en/*.php` y `lang/es/*.php`: `auth`, `authentication`, `car`, `catalog`, `category`, `general`, `location`, `metrics`, `passwords`, `payment`, `ranking`, `reservation`, `user`, `validation`
- **Language selector:** botón en `resources/views/components/navigation/navbar.blade.php`. Hace `POST /locale/{lang}`. `LocaleController` guarda `locale` en sesión y `SetLocale` lo aplica en la siguiente petición. `APP_LOCALE=es` y `APP_FALLBACK_LOCALE=en` en el README.
- **Rule followed:** las vistas de `main` usan `__()` / `@lang`. El JSON de error de `VehicleApiController` todavía dice `Vehicle not found.` en inglés fijo; conviene pasarlo por `__()` antes de la entrega.

| Screen | English | Spanish |
|---|---|---|
| [Home] | <img width="350" src="[URL]" /> | <img width="350" src="[URL]" /> |
| [Form] | <img width="350" src="[URL]" /> | <img width="350" src="[URL]" /> |
 
---
 
## 7. Unit Tests
 
| # | Test | File | What it verifies |
|---|---|---|---|
| 1 | `test_single_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | El costo de un día es la tarifa diaria |
| 2 | `test_multiple_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | El costo de varios días es tarifa por número de días |
| 3 | `test_same_date_returns_minimum_one_day` | `tests/Unit/ReservationCostTest.php` | La misma fecha de inicio y fin cobra mínimo un día |
| 4 | `test_overlapping_dates_are_detected` | `tests/Unit/ReservationOverlapTest.php` | Dos rangos que se cruzan se detectan |
| 5 | `test_non_overlapping_dates_are_not_detected` | `tests/Unit/ReservationOverlapTest.php` | Dos rangos separados no se marcan como traslape |
| 6 | `test_empty_collection_does_not_overlap` | `tests/Unit/ReservationOverlapTest.php` | Una lista vacía de reservas no produce traslape |
| 7 | `test_new_reservation_is_pending_and_cancellable` | `tests/Unit/ReservationStateTest.php` | Una reserva nueva queda pendiente y se puede cancelar |
| 8 | `test_confirmed_reservation_is_cancellable` | `tests/Unit/ReservationStateTest.php` | Una reserva confirmada se puede cancelar |
| 9 | `test_cancelled_reservation_is_not_cancellable` | `tests/Unit/ReservationStateTest.php` | Una reserva cancelada ya no se puede cancelar |
| 10 | `test_state_can_be_changed_via_setter_and_reflected_by_getters` | `tests/Unit/ReservationStateTest.php` | El setter de estado se refleja en los getters |
| 11 | `test_cannot_deactivate_with_pending_future_reservation` | `tests/Unit/CarDeactivationTest.php` | No se desactiva un carro con una reserva futura pendiente |
| 12 | `test_cannot_deactivate_with_confirmed_future_reservation` | `tests/Unit/CarDeactivationTest.php` | No se desactiva un carro con una reserva futura confirmada |
| 13 | `test_can_deactivate_with_no_future_reservations` | `tests/Unit/CarDeactivationTest.php` | Sí se desactiva un carro sin reservas futuras |
| 14 | `test_can_deactivate_when_only_cancelled_reservations_exist` | `tests/Unit/CarDeactivationTest.php` | Sí se desactiva si las reservas futuras están canceladas |
 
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
| Helper | `app/Helpers/PartnerFleetHelper.php` |
| Data | `app/Data/PartnerVehicleData.php` |
| Controller | `app/Http/Controllers/User/PartnerController.php` |
| Route | `routes/web.php` (`GET /partners`, nombre `partners.index`) |
| View | `resources/views/user/partner/index.blade.php` |

**Error handling:** el helper distingue configuración ausente, fallo de conexión, timeout, error HTTP, JSON inválido y lista vacía. La vista debe mostrar el mensaje traducido correspondiente. Hasta que el otro equipo publique su URL, el diagrama permite apuntar `PARTNER_API_URL` al propio `/api/vehicles` para probar el cliente HTTP.
 
<img width="700" alt="Allied service view" src="[URL_CAPTURA]" />
---
 
## 10. Third-Party Service Consumption

**Service:** Google Maps Routes API, método `computeRoutes`

**Provider:** Google

**Purpose:** estimar kilómetros y minutos en carro desde la ubicación del usuario hasta una sede de Safety Rental.

**Where it appears:** `GET /route-estimates`, vista `resources/views/user/route-estimate/show.blade.php`, formulario `resources/views/components/route-estimate-form.blade.php`.

**Configuration:** la llave y la URL viven en variables de entorno, leídas por `config/services.php`:

- `GOOGLE_MAPS_API_KEY`
- `GOOGLE_ROUTES_API_URL` (`https://routes.googleapis.com/directions/v2:computeRoutes`)
- `GOOGLE_ROUTES_TIMEOUT` (8 segundos)

La llave se envía solo en el header `X-Goog-Api-Key` desde el servidor. No se imprime en Blade ni en JavaScript.

**Error handling:** mismos casos que la flota aliada: sin configuración, sin conexión, timeout, HTTP, respuesta vacía y JSON inválido. El usuario ve un mensaje traducido.
 
<img width="700" alt="Third-party service" src="[URL_CAPTURA]" />
---
 
## 11. Dependency Inversion
 
**Feature:** [e.g. PDF and Excel reports / payment simulation / data loading]
 
| Element | Name | Location |
|---|---|---|
| Interface | `ReportGenerator` | `app/Interfaces/ReportGenerator.php` |
| Concrete class A | `PdfReportGenerator` | `app/Reports/PdfReportGenerator.php` |
| Concrete class B | `ExcelReportGenerator` | `app/Reports/ExcelReportGenerator.php` |
| Binding | `AppServiceProvider` | `app/Providers/AppServiceProvider.php` |
| Consumer | `Admin\ReservationController` | `app/Http/Controllers/Admin/ReservationController.php` |

### How it works

`ReservationController` recibe `ReportGenerator` por el constructor. No instancia PDF ni Excel. `AppServiceProvider` elige la clase según el query `format` de la petición: `excel` o `xlsx` construye `ExcelReportGenerator`; cualquier otro valor construye `PdfReportGenerator`.

La ruta es `GET /admin/reservations/report`.

- PDF: `/admin/reservations/report` o `/admin/reservations/report?format=pdf`
- Excel: `/admin/reservations/report?format=excel`

```php
$this->app->bind(ReportGenerator::class, function (Application $app): ReportGenerator {
    $format = strtolower((string) request()->query('format', 'pdf'));

    if ($format === 'excel' || $format === 'xlsx') {
        return $app->make(ExcelReportGenerator::class);
    }

    return $app->make(PdfReportGenerator::class);
});
```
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

`DOCKERHUB_USER`, `DOCKERHUB_TOKEN1`, `APP_KEY`, `APP_URL`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `GOOGLE_MAPS_API_KEY`, `PARTNER_API_URL`, `PARTNER_API_TOKEN`
 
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
| Faker / seeders | `DatabaseSeeder` carga usuarios, categorías, carros, sedes, reservas y pagos de prueba. Los carros usan URLs de imagen. Cuentas de prueba documentadas en el README: `admin@safetyrental.test` / `password` y `customer@safetyrental.test` / `password`. | Equipo. El README no asigna un solo autor del seeder. |
| Home banner | La bienvenida usa la sección `welcome-hero` y el inicio del cliente usa `dash-hero`, dentro de `layouts.app`. | Isabella Cadavid Posada, autora de esas vistas |
| Navigation | Navbar con marca, enlaces de cliente y de administrador, y selector de idioma. | Isabella Cadavid Posada y Alejandro Correa Marin |
| PDF receipt | El cliente descarga el recibo de una reserva pagada en `/reservations/{id}/receipt`. | En `main`, commit `d9957e3` |
| Ranking and metrics | `/admin/car-ranking` lista los carros más rentados. `/admin/metrics` resume reservas y pagos. | En `main`, commits `f0e37b3` y `b7e6ee2` |
| User management | El administrador lista, edita y elimina usuarios en `/admin/users`. | En `main`, commit `b03ead1` |

Paginación, subida de archivos y menú lateral no están en `main`. La imagen del carro es un texto URL (`setImage`), no un archivo subido. No las incluyan salvo que las implementen.
 
---
 
## 15. Laravel Implementation

**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)

**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)

**GCP Link:** PENDIENTE. Quedará [Safety Rental](http://PENDIENTE_IP/) cuando la sección 12 tenga IP.

**Docker Hub:** [iocampos1/safetyrental](https://hub.docker.com/r/iocampos1/safetyrental)