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
| 1 | Correct the architecture findings and the code-quality issues found in the first review | ✅ Done | Isabella Ocampo Sánchez | [0b434f8](https://github.com/IsabellaCada2506/safety-rental/commit/0b434f809975291248b4876fceb66bb094be498b) |
| 2 | Bring controllers, requests, policies and models in line with the project programming rules | ✅ Done | Isabella Ocampo Sánchez | [4601d0b](https://github.com/IsabellaCada2506/safety-rental/commit/4601d0b294a52aff4eee6a55b837ad6de2a3f2a6) |
| 3 | Document how to install the project and how to open each area of the application | ✅ Done | Isabella Cadavid Posada | [0e95a40](https://github.com/IsabellaCada2506/safety-rental/commit/0e95a40) |

The corrections were integrated through [pull request #46](https://github.com/IsabellaCada2506/safety-rental/pull/46).

**Falta (Isabella Ocampo):** confirmar que estas tres filas coinciden con el texto del profesor. Si no, cambiar solo la columna de la corrección.

---

## 3. Updated Class Diagram

**Link:** [Safety Rental Class Diagram v2](https://github.com/IsabellaCada2506/safety-rental/blob/feature/US-30-mvc-architecture/docs/arquitectura-mvc-completa-en.drawio)

**Falta (Alejandro):** exportar el diagrama de clases a PNG y reemplazar esta imagen.

<img width="1432" height="1124" alt="Class Diagram v2" src="" />

### Class Diagram Description

Version 2 shows the full Safety Rental MVC. It includes the six Eloquent models, the controllers split into Authentication, User and Admin, the form requests, the two policies, the domain utilities, and the two HTTP helpers used by the integrations. Report export is represented by the `ReportGenerator` interface and its PDF and Excel implementations. Compared with Deliverable 1, the diagram now covers the rental domain, the layer split, the policies, and the inbound and outbound integrations.

### Main Classes

#### Models

- **User:** customer or administrator. Stores name, last name, birth date, address, license, emergency contact, identification, EPS, email and password. Roles are `admin` and `customer`.
- **Car:** rentable vehicle. Plate, color, SOAT, transit license, daily rate, mileage, image, description and status `Active` or `Deactivated`.
- **Category:** brand, model, type, passenger capacity and luggage capacity. A car belongs to one category.
- **Location:** pickup branch. Name, address, headquarters, telephone and city.
- **Reservation:** a customer's booking. Code, state (`pending`, `confirmed`, `cancelled`, `completed`), dates, car and branch. It calculates the number of days and the total.
- **Payment:** simulated payment of a reservation. Code, amount, method (`Credit Card`, `Debit Card`, `Bank Transfer`, `PSE Debit`), transaction code and status (`pending`, `completed`, `refunded`, `failed`).

#### Controllers

- **Authentication:** `LoginController`, `RegisterController`, `ForgotPasswordController`, `ResetPasswordController`, `VerificationController`.
- **User:** `WelcomeController`, `HomeController`, `ProfileController`, `CatalogController`, `LocationController`, `ReservationController`, `PaymentController`, `ReceiptController`, `LocaleController`.
- **Admin:** `DashboardController`, `CarController`, `CategoryController`, `LocationController`, `ReservationController`, `PaymentController`, `CarRankingController`, `MetricsController`, `UserController`.
- **Integrations:** `VehicleApiController`, `PartnerController`, `RouteEstimateController`.

#### Helpers and utilities

- **PartnerFleetHelper:** calls the preceding team's JSON catalog and normalizes the vehicles.
- **GoogleRoutesHelper:** estimates driving distance and duration with the Google Maps Routes API.
- **ReservationPricingUtil:** calculates the reservation total.
- **ReservationCodeGenerator:** builds the reservation code.
- **ImageUrlResolver:** resolves the car image URL.
- **LocationReferenceChecker:** checks whether a branch is still referenced by cars or reservations.

#### Interfaces and Implementations (Dependency Inversion)

- **ReportGenerator** → **PdfReportGenerator**, **ExcelReportGenerator**

### Relationships Between Classes

- **Category ↔ Car:** one to many. Each car belongs to one category.
- **Location ↔ Car:** one to many. Each car is assigned to one branch.
- **Location ↔ Reservation:** one to many. The reservation is picked up at one branch.
- **User ↔ Reservation:** one to many. A customer can create several reservations.
- **Car ↔ Reservation:** one to many. A car can be reserved more than once over time.
- **Reservation ↔ Payment:** a reservation has a current payment and a payment history.
- **ReportGenerator ← PdfReportGenerator:** implements.
- **ReportGenerator ← ExcelReportGenerator:** implements.
- **ReservationPolicy and PaymentPolicy:** authorize customer and administrator actions on reservations and payments.

### Changes from Deliverable 1

- The rental models `Car`, `Category`, `Location`, `Reservation` and `Payment` were added, with the relationships above.
- Controllers were separated into `Authentication`, `User` and `Admin`.
- Form requests, `ReservationPolicy`, `PaymentPolicy` and the pricing, code and image utilities were added.
- The public vehicle API, the partner catalog and the Google route estimate were added.
- `ReportGenerator` was added, with a PDF implementation and an Excel implementation.

---

## 4. Updated Architecture Diagram

**Link:** [Safety Rental Architecture Diagram v2](https://github.com/IsabellaCada2506/safety-rental/blob/feature/US-30-architecture-docs/docs/architecture.svg)

<img width="800" height="750" alt="Architecture Diagram v2" src="https://raw.githubusercontent.com/IsabellaCada2506/safety-rental/feature/US-30-architecture-docs/docs/architecture.svg" />

### Architecture Diagram Description

Safety Rental is a Laravel 13 application organized with the MVC pattern. The browser uses web routes and Blade views. The next course team consumes the public JSON catalog. The server calls the preceding team's API and the Google Maps Routes API. Persistence uses Eloquent on MySQL. Deployment follows GitHub, GitHub Actions, Docker Hub, Watchtower and a Docker container on a GCP virtual machine, with MySQL on Cloud SQL.

### Client

The client is the browser. A visitor sees the welcome page, registration and login. A verified customer uses the catalog, branches, reservations, payment and profile. An administrator uses the dashboard, cars, categories, branches, reservations, payments, ranking, metrics and users. The navigation bar and the footer are defined in `resources/views/layouts/app.blade.php`.

### Middleware, Routes, Controllers, Views, Models, Policies

- **Routes:** `routes/web.php`. Each route points to a controller action.
- **Middleware:** `auth`, `guest`, `verified`, `signed`, `admin` (`EnsureUserIsAdmin`), `user` (`EnsureUserIsUser`) and `SetLocale`.
- **Controllers:** receive an already validated form request, fill `$viewData`, and return a view, a redirect or JSON.
- **Views:** Blade templates under `resources/views`, grouped as `authentication`, `user` and `admin`. They share `layouts.app` and the navigation bar.
- **Models:** Eloquent models in `app/Models`, with getters and setters.
- **Policies:** `ReservationPolicy` and `PaymentPolicy`.

### Services Layer

Controllers coordinate the request. Outbound HTTP lives in helper classes:

- `app/Helpers/PartnerFleetHelper.php`
- `app/Helpers/GoogleRoutesHelper.php`

Domain calculations live in `app/Utils`: price, reservation code, image URL and branch references.

### Persistence

Eloquent on MySQL. The local database name is `safety_rental`. Migrations create users, sessions, password reset tokens, `categories`, `cars`, `locations`, `reservations` and `payments`, then add `location_id` on cars and `reservation_id` on payments.

Seeders: `UserSeeder`, `CategorySeeder`, `CarSeeder`, `LocationSeeder`, `ReservationSeeder` and `PaymentSeeder`.

### Incoming Communication (external apps → our services)

| External consumer | Endpoint consumed | Format |
|---|---|---|
| Next course team. **Falta (Alejandro):** número y nombre del equipo que consume la API. | `GET /api/vehicles` | JSON |
| Next course team. **Falta (Alejandro):** el mismo equipo. | `GET /api/vehicles/{id}` | JSON |

### Outgoing Communication (our app → other services)

| Service | Provider | Purpose | Where it is used |
|---|---|---|---|
| Partner fleet catalog. **Falta (Alejandro):** pegar la URL real del equipo 05. | Team 05 | Show the preceding team's vehicles | `GET /partners` |
| Google Maps Routes API | Google | Driving distance and duration to a branch | `GET /route-estimates` |

### Deployment Architecture

`GitHub → GitHub Actions → Docker Hub → Watchtower → Docker container on GCP VM → Cloud SQL`

### Relationships Between Layers

- **Client ↔ Server:** the browser submits HTTPS forms and receives Blade. The session stores the authenticated user and the selected language.
- **Controllers → Helpers / Utils:** controllers delegate external calls and price calculation to `PartnerFleetHelper`, `GoogleRoutesHelper` and `ReservationPricingUtil`.
- **Helpers / Models → MySQL and external APIs:** models persist through Eloquent. The helpers perform the HTTP calls and map missing configuration, connection failure, timeout, HTTP errors, an empty body and invalid JSON to a translated message.

---

## 5. Usability

**Usability Architect:** Isabella Cadavid Posada

**GitHub Project (usability tasks):** https://github.com/users/IsabellaCada2506/projects/1

### Usability Checklist

| Aspect | Verified | Notes |
|---|---|---|
| All views share the same visual structure (colors, backgrounds, fonts) | ☑ | Every page extends `layouts.app`, uses Bootstrap 5.3.3, the `safety-navbar` and the same typefaces. |
| Forms are well designed and structurally coherent | ☑ | Registration, profile, car, category, branch, reservation and payment use the same layout, labels and validation feedback. |
| Forms keep entered data when there are errors (`old()`; passwords and files are not repopulated) | ☑ | `old()` is used on car, category, branch, user, login, registration, password recovery, profile, payment and reservation. Password fields are left empty. |
| Fields use the right type (text, select, radio, textarea, date, etc.) | ☑ | Email, password, date, number, text, url, select, textarea, radio and checkbox are used according to the data. |
| Easy-access buttons (main menu, side menus, footer) | ☑ | The navigation bar reaches home, catalog, reservations, profile and administration. The footer shows the brand on every page. |
| **Optional:** breadcrumb navigation | ☐ | The top bar identifies the current area. A breadcrumb trail was not added. |
| **Optional:** responsive (desktop and mobile) | ☑ | The layout sets the viewport and uses the Bootstrap grid. |

### Usability Issues Found and Fixed

| # | Issue | View / Form | Assigned to | Status |
|---|---|---|---|---|
| 1 | Pages used different spacing, colors and navigation | Welcome, authentication, customer and admin views | Isabella Cadavid Posada | ✅ |
| 2 | A validation error cleared the values the user had typed | Registration, profile, car, category, branch, reservation and payment | Isabella Cadavid Posada | ✅ |

### Screenshots

**Falta (Isabella Cadavid):** captura del formulario de registro antes y después del ajuste visual.

| Before | After |
|---|---|
| <img width="400" alt="Registration form before the shared layout" src="" /> | <img width="400" alt="Registration form after the shared layout" src="" /> |

---

## 6. Internationalization (2 Languages)

- **Languages supported:** English (`en`) and Spanish (`es`)
- **Language files:** `lang/en/*.php` and `lang/es/*.php`: `auth`, `authentication`, `car`, `catalog`, `category`, `general`, `location`, `metrics`, `passwords`, `payment`, `ranking`, `reservation`, `user`, `validation`
- **Language selector:** button in `resources/views/components/navigation/navbar.blade.php`. It sends `POST /locale/{lang}`. `LocaleController` stores `locale` in the session and `SetLocale` applies it on the next request. The README sets `APP_LOCALE=es` and `APP_FALLBACK_LOCALE=en`.
- **Rule followed:** visible text in controllers and Blade views goes through `__()` / `@lang`.

**Falta (Isabella Cadavid):** cuatro capturas. El selector de idioma está en la barra de navegación.

| Screen | English | Spanish |
|---|---|---|
| Welcome (`/`) | <img width="350" alt="Welcome page in English" src="" /> | <img width="350" alt="Welcome page in Spanish" src="" /> |
| Register (`/register`) | <img width="350" alt="Registration form in English" src="" /> | <img width="350" alt="Registration form in Spanish" src="" /> |

---

## 7. Unit Tests

| # | Test | File | What it verifies |
|---|---|---|---|
| 1 | `test_single_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | A one-day reservation costs the daily rate |
| 2 | `test_multiple_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | A several-day reservation costs the daily rate times the number of days |
| 3 | `test_same_date_returns_minimum_one_day` | `tests/Unit/ReservationCostTest.php` | The same start and end date is charged as one day |
| 4 | `test_overlapping_dates_are_detected` | `tests/Unit/ReservationOverlapTest.php` | Two date ranges that cross each other are detected |
| 5 | `test_non_overlapping_dates_are_not_detected` | `tests/Unit/ReservationOverlapTest.php` | Two separate date ranges are accepted |
| 6 | `test_empty_collection_does_not_overlap` | `tests/Unit/ReservationOverlapTest.php` | An empty reservation list produces no overlap |
| 7 | `test_new_reservation_is_pending_and_cancellable` | `tests/Unit/ReservationStateTest.php` | A new reservation starts as pending and can be cancelled |
| 8 | `test_confirmed_reservation_is_cancellable` | `tests/Unit/ReservationStateTest.php` | A confirmed reservation can be cancelled |
| 9 | `test_cancelled_reservation_is_not_cancellable` | `tests/Unit/ReservationStateTest.php` | A cancelled reservation can no longer be cancelled |
| 10 | `test_state_can_be_changed_via_setter_and_reflected_by_getters` | `tests/Unit/ReservationStateTest.php` | The state setter is reflected by the state getters |
| 11 | `test_cannot_deactivate_with_pending_future_reservation` | `tests/Unit/CarDeactivationTest.php` | A car with a future pending reservation stays active |
| 12 | `test_cannot_deactivate_with_confirmed_future_reservation` | `tests/Unit/CarDeactivationTest.php` | A car with a future confirmed reservation stays active |
| 13 | `test_can_deactivate_with_no_future_reservations` | `tests/Unit/CarDeactivationTest.php` | A car with no future reservations can be deactivated |
| 14 | `test_can_deactivate_when_only_cancelled_reservations_exist` | `tests/Unit/CarDeactivationTest.php` | A car whose future reservations are cancelled can be deactivated |

**How to run:**

```bash
php artisan test
```

**Result:**

**Falta (Wendy):** ejecutar `php artisan test` y pegar la captura en verde.

<img width="600" alt="Test results" src="" />

---

## 8. Own Web Service (JSON)

**Provider team:** Safety Rental

**Consumed by:** Next course team. **Falta (Alejandro):** número y nombre del equipo.

### Endpoint

```
GET http://IP_GCP/api/vehicles
GET http://IP_GCP/api/vehicles/{id}
```

**Falta (Isabella Ocampo):** reemplazar `IP_GCP` por la IP pública de la VM.

### Fields

The collection is returned under the key `vehicles`.

| Field | Type | Description |
|---|---|---|
| `id` | integer | Car identifier |
| `make` | string or null | Brand, taken from the category |
| `model` | string or null | Model, taken from the category |
| `category` | string or null | Category type |
| `location` | string or null | Pickup branch name |
| `daily_rate` | integer | Daily rate in COP |
| `availability` | string | `available` when the car is active |
| `detail_url` | string | Direct link to `/catalog/{id}` |

Active cars are included. A deactivated car is excluded from the list and from the detail endpoint.

### Example Response

```json
{
  "vehicles": [
    {
      "id": 1,
      "make": "Toyota",
      "model": "Corolla",
      "category": "Sedan",
      "location": "Sede El Poblado",
      "daily_rate": 95000,
      "availability": "available",
      "detail_url": "http://IP_GCP/catalog/1"
    }
  ]
}
```

The sample matches a seeded Toyota Corolla assigned to Sede El Poblado.

### Error Handling

`GET /api/vehicles/{id}` returns HTTP 404 when the car does not exist or is deactivated:

```json
{
  "message": "Vehicle not found."
}
```

When no active car exists, `GET /api/vehicles` returns HTTP 200 and `"vehicles": []`.

---

## 9. Consumption of the Preceding Team's Service

**Provider team:** Team 05

**Their endpoint:** the public catalog URL stored in `PARTNER_API_URL`. **Falta (Alejandro):** pegar la URL real del equipo 05.

**Route in our app:** `/partners`

| Component | File |
|---|---|
| Helper | `app/Helpers/PartnerFleetHelper.php` |
| Data | `app/Data/PartnerVehicleData.php` |
| Controller | `app/Http/Controllers/User/PartnerController.php` |
| Route | `routes/web.php` (`GET /partners`, name `partners.index`) |
| View | `resources/views/user/partner/index.blade.php` |

**Error handling:** the helper separates missing configuration, connection failure, timeout, HTTP error, invalid JSON and an empty list. The view shows the matching translated message. The optional token is read from `PARTNER_API_TOKEN` and is kept out of the repository.

**Falta (Alejandro):** captura de `/partners` con los vehículos o con el mensaje de error.

<img width="700" alt="Allied service view" src="" />

---

## 10. Third-Party Service Consumption

**Service:** Google Maps Routes API, `computeRoutes`

**Provider:** Google

**Purpose:** estimate kilometers and minutes by car from the customer's current location to a Safety Rental branch.

**Where it appears:** `GET /route-estimates`, view `resources/views/user/route-estimate/show.blade.php`, form `resources/views/components/route-estimate-form.blade.php`.

**Configuration:** the key and the URL are environment variables, read through `config/services.php`:

- `GOOGLE_MAPS_API_KEY`
- `GOOGLE_ROUTES_API_URL` (`https://routes.googleapis.com/directions/v2:computeRoutes`)
- `GOOGLE_ROUTES_TIMEOUT` (8 seconds)

The key is sent only in the server-side header `X-Goog-Api-Key`. It is not rendered in Blade or JavaScript.

**Error handling:** missing configuration, no connection, timeout, HTTP error, empty response and invalid JSON. The customer sees a translated message.

**Falta (Alejandro):** captura de `/route-estimates` mostrando kilómetros y minutos.

<img width="700" alt="Third-party service" src="" />

---

## 11. Dependency Inversion

**Feature:** confirmed-reservation report in PDF and Excel

| Element | Name | Location |
|---|---|---|
| Interface | `ReportGenerator` | `app/Interfaces/ReportGenerator.php` |
| Concrete class A | `PdfReportGenerator` | `app/Reports/PdfReportGenerator.php` |
| Concrete class B | `ExcelReportGenerator` | `app/Reports/ExcelReportGenerator.php` |
| Binding | `AppServiceProvider` | `app/Providers/AppServiceProvider.php` |
| Consumer | `Admin\ReservationController` | `app/Http/Controllers/Admin/ReservationController.php` |

### How it works

`ReservationController` receives `ReportGenerator` in the constructor. It does not instantiate the PDF or Excel class. `AppServiceProvider` chooses the implementation from the `format` query parameter. `excel` and `xlsx` resolve to `ExcelReportGenerator`. Any other value resolves to `PdfReportGenerator`.

The route is `GET /admin/reservations/report`.

- PDF: `/admin/reservations/report` or `/admin/reservations/report?format=pdf`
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

---

## 12. Docker Deployment on GCP and Continuous Deployment

**Application IP:** [http://IP_GCP](http://IP_GCP). **Falta (Isabella Ocampo):** pegar la IP pública.

**Domain (optional):** **Falta (Isabella Ocampo):** pegar el dominio solo si existe. Si no hay, borrar esta línea.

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

**Falta (Isabella Ocampo):** estas cuatro capturas.

- [ ] GitHub Actions en verde → <img width="500" alt="GitHub Actions run" src="" />
- [ ] Imagen actualizada en Docker Hub → <img width="500" alt="Docker Hub image" src="" />
- [ ] Log de Watchtower actualizando el contenedor → <img width="500" alt="Watchtower log" src="" />
- [ ] Cambio visible en la app sin entrar a la VM → <img width="500" alt="Updated application" src="" />

---

## 13. Additional Improvements

| Improvement | Description | Responsible |
|---|---|---|
| Faker / seeders | `DatabaseSeeder` loads users, categories, cars, branches, reservations and payments. Seeded branches include Sede El Poblado, Sede Laureles and Sede Aeropuerto JMC. Local accounts are documented in the README: `admin@safetyrental.test` / `password` and `customer@safetyrental.test` / `password`. | Wendy Vanessa Atehortúa |
| Home banner | The public page uses the `welcome-hero` section and the customer home uses `dash-hero`, both inside `layouts.app`. | Isabella Cadavid Posada |
| Navigation | Navigation bar with the brand, customer links, administrator links and the language control. | Isabella Cadavid Posada |
| PDF receipt | A customer downloads the receipt of a paid reservation at `/reservations/{id}/receipt`. | Alejandro Correa |
| Ranking and metrics | `/admin/car-ranking` lists the most rented cars. `/admin/metrics` summarizes reservations and payments. | Alejandro Correa |
| User management | An administrator lists, edits and deletes users at `/admin/users`. | Alejandro Correa |

---

## 15. Laravel Implementation

**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)

**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)

**GCP Link:** [Safety Rental](http://IP_GCP/). **Falta (Isabella Ocampo):** la misma IP de la sección 12.

**Docker Hub:** [iocampos1/safetyrental](https://hub.docker.com/r/iocampos1/safetyrental)## 1. Team and Roles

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
| 1 | Correct the architecture findings and the code-quality issues found in the first review | ✅ Done | Isabella Ocampo Sánchez | [0b434f8](https://github.com/IsabellaCada2506/safety-rental/commit/0b434f809975291248b4876fceb66bb094be498b) |
| 2 | Bring controllers, requests, policies and models in line with the project programming rules | ✅ Done | Isabella Ocampo Sánchez | [4601d0b](https://github.com/IsabellaCada2506/safety-rental/commit/4601d0b294a52aff4eee6a55b837ad6de2a3f2a6) |
| 3 | Document how to install the project and how to open each area of the application | ✅ Done | Isabella Cadavid Posada | [0e95a40](https://github.com/IsabellaCada2506/safety-rental/commit/0e95a40) |

The corrections were integrated through [pull request #46](https://github.com/IsabellaCada2506/safety-rental/pull/46).

**Falta (Isabella Ocampo):** confirmar que estas tres filas coinciden con el texto del profesor. Si no, cambiar solo la columna de la corrección.

---

## 3. Updated Class Diagram

**Link:** [Safety Rental Class Diagram v2](https://github.com/IsabellaCada2506/safety-rental/blob/feature/US-30-mvc-architecture/docs/arquitectura-mvc-completa-en.drawio)

**Falta (Alejandro):** exportar el diagrama de clases a PNG y reemplazar esta imagen.

<img width="1432" height="1124" alt="Class Diagram v2" src="" />

### Class Diagram Description

Version 2 shows the full Safety Rental MVC. It includes the six Eloquent models, the controllers split into Authentication, User and Admin, the form requests, the two policies, the domain utilities, and the two HTTP helpers used by the integrations. Report export is represented by the `ReportGenerator` interface and its PDF and Excel implementations. Compared with Deliverable 1, the diagram now covers the rental domain, the layer split, the policies, and the inbound and outbound integrations.

### Main Classes

#### Models

- **User:** customer or administrator. Stores name, last name, birth date, address, license, emergency contact, identification, EPS, email and password. Roles are `admin` and `customer`.
- **Car:** rentable vehicle. Plate, color, SOAT, transit license, daily rate, mileage, image, description and status `Active` or `Deactivated`.
- **Category:** brand, model, type, passenger capacity and luggage capacity. A car belongs to one category.
- **Location:** pickup branch. Name, address, headquarters, telephone and city.
- **Reservation:** a customer's booking. Code, state (`pending`, `confirmed`, `cancelled`, `completed`), dates, car and branch. It calculates the number of days and the total.
- **Payment:** simulated payment of a reservation. Code, amount, method (`Credit Card`, `Debit Card`, `Bank Transfer`, `PSE Debit`), transaction code and status (`pending`, `completed`, `refunded`, `failed`).

#### Controllers

- **Authentication:** `LoginController`, `RegisterController`, `ForgotPasswordController`, `ResetPasswordController`, `VerificationController`.
- **User:** `WelcomeController`, `HomeController`, `ProfileController`, `CatalogController`, `LocationController`, `ReservationController`, `PaymentController`, `ReceiptController`, `LocaleController`.
- **Admin:** `DashboardController`, `CarController`, `CategoryController`, `LocationController`, `ReservationController`, `PaymentController`, `CarRankingController`, `MetricsController`, `UserController`.
- **Integrations:** `VehicleApiController`, `PartnerController`, `RouteEstimateController`.

#### Helpers and utilities

- **PartnerFleetHelper:** calls the preceding team's JSON catalog and normalizes the vehicles.
- **GoogleRoutesHelper:** estimates driving distance and duration with the Google Maps Routes API.
- **ReservationPricingUtil:** calculates the reservation total.
- **ReservationCodeGenerator:** builds the reservation code.
- **ImageUrlResolver:** resolves the car image URL.
- **LocationReferenceChecker:** checks whether a branch is still referenced by cars or reservations.

#### Interfaces and Implementations (Dependency Inversion)

- **ReportGenerator** → **PdfReportGenerator**, **ExcelReportGenerator**

### Relationships Between Classes

- **Category ↔ Car:** one to many. Each car belongs to one category.
- **Location ↔ Car:** one to many. Each car is assigned to one branch.
- **Location ↔ Reservation:** one to many. The reservation is picked up at one branch.
- **User ↔ Reservation:** one to many. A customer can create several reservations.
- **Car ↔ Reservation:** one to many. A car can be reserved more than once over time.
- **Reservation ↔ Payment:** a reservation has a current payment and a payment history.
- **ReportGenerator ← PdfReportGenerator:** implements.
- **ReportGenerator ← ExcelReportGenerator:** implements.
- **ReservationPolicy and PaymentPolicy:** authorize customer and administrator actions on reservations and payments.

### Changes from Deliverable 1

- The rental models `Car`, `Category`, `Location`, `Reservation` and `Payment` were added, with the relationships above.
- Controllers were separated into `Authentication`, `User` and `Admin`.
- Form requests, `ReservationPolicy`, `PaymentPolicy` and the pricing, code and image utilities were added.
- The public vehicle API, the partner catalog and the Google route estimate were added.
- `ReportGenerator` was added, with a PDF implementation and an Excel implementation.

---

## 4. Updated Architecture Diagram

**Link:** [Safety Rental Architecture Diagram v2](https://github.com/IsabellaCada2506/safety-rental/blob/feature/US-30-architecture-docs/docs/architecture.svg)

<img width="800" height="750" alt="Architecture Diagram v2" src="https://raw.githubusercontent.com/IsabellaCada2506/safety-rental/feature/US-30-architecture-docs/docs/architecture.svg" />

### Architecture Diagram Description

Safety Rental is a Laravel 13 application organized with the MVC pattern. The browser uses web routes and Blade views. The next course team consumes the public JSON catalog. The server calls the preceding team's API and the Google Maps Routes API. Persistence uses Eloquent on MySQL. Deployment follows GitHub, GitHub Actions, Docker Hub, Watchtower and a Docker container on a GCP virtual machine, with MySQL on Cloud SQL.

### Client

The client is the browser. A visitor sees the welcome page, registration and login. A verified customer uses the catalog, branches, reservations, payment and profile. An administrator uses the dashboard, cars, categories, branches, reservations, payments, ranking, metrics and users. The navigation bar and the footer are defined in `resources/views/layouts/app.blade.php`.

### Middleware, Routes, Controllers, Views, Models, Policies

- **Routes:** `routes/web.php`. Each route points to a controller action.
- **Middleware:** `auth`, `guest`, `verified`, `signed`, `admin` (`EnsureUserIsAdmin`), `user` (`EnsureUserIsUser`) and `SetLocale`.
- **Controllers:** receive an already validated form request, fill `$viewData`, and return a view, a redirect or JSON.
- **Views:** Blade templates under `resources/views`, grouped as `authentication`, `user` and `admin`. They share `layouts.app` and the navigation bar.
- **Models:** Eloquent models in `app/Models`, with getters and setters.
- **Policies:** `ReservationPolicy` and `PaymentPolicy`.

### Services Layer

Controllers coordinate the request. Outbound HTTP lives in helper classes:

- `app/Helpers/PartnerFleetHelper.php`
- `app/Helpers/GoogleRoutesHelper.php`

Domain calculations live in `app/Utils`: price, reservation code, image URL and branch references.

### Persistence

Eloquent on MySQL. The local database name is `safety_rental`. Migrations create users, sessions, password reset tokens, `categories`, `cars`, `locations`, `reservations` and `payments`, then add `location_id` on cars and `reservation_id` on payments.

Seeders: `UserSeeder`, `CategorySeeder`, `CarSeeder`, `LocationSeeder`, `ReservationSeeder` and `PaymentSeeder`.

### Incoming Communication (external apps → our services)

| External consumer | Endpoint consumed | Format |
|---|---|---|
| Next course team. **Falta (Alejandro):** número y nombre del equipo que consume la API. | `GET /api/vehicles` | JSON |
| Next course team. **Falta (Alejandro):** el mismo equipo. | `GET /api/vehicles/{id}` | JSON |

### Outgoing Communication (our app → other services)

| Service | Provider | Purpose | Where it is used |
|---|---|---|---|
| Partner fleet catalog. **Falta (Alejandro):** pegar la URL real del equipo 05. | Team 05 | Show the preceding team's vehicles | `GET /partners` |
| Google Maps Routes API | Google | Driving distance and duration to a branch | `GET /route-estimates` |

### Deployment Architecture

`GitHub → GitHub Actions → Docker Hub → Watchtower → Docker container on GCP VM → Cloud SQL`

### Relationships Between Layers

- **Client ↔ Server:** the browser submits HTTPS forms and receives Blade. The session stores the authenticated user and the selected language.
- **Controllers → Helpers / Utils:** controllers delegate external calls and price calculation to `PartnerFleetHelper`, `GoogleRoutesHelper` and `ReservationPricingUtil`.
- **Helpers / Models → MySQL and external APIs:** models persist through Eloquent. The helpers perform the HTTP calls and map missing configuration, connection failure, timeout, HTTP errors, an empty body and invalid JSON to a translated message.

---

## 5. Usability

**Usability Architect:** Isabella Cadavid Posada

**GitHub Project (usability tasks):** https://github.com/users/IsabellaCada2506/projects/1

### Usability Checklist

| Aspect | Verified | Notes |
|---|---|---|
| All views share the same visual structure (colors, backgrounds, fonts) | ☑ | Every page extends `layouts.app`, uses Bootstrap 5.3.3, the `safety-navbar` and the same typefaces. |
| Forms are well designed and structurally coherent | ☑ | Registration, profile, car, category, branch, reservation and payment use the same layout, labels and validation feedback. |
| Forms keep entered data when there are errors (`old()`; passwords and files are not repopulated) | ☑ | `old()` is used on car, category, branch, user, login, registration, password recovery, profile, payment and reservation. Password fields are left empty. |
| Fields use the right type (text, select, radio, textarea, date, etc.) | ☑ | Email, password, date, number, text, url, select, textarea, radio and checkbox are used according to the data. |
| Easy-access buttons (main menu, side menus, footer) | ☑ | The navigation bar reaches home, catalog, reservations, profile and administration. The footer shows the brand on every page. |
| **Optional:** breadcrumb navigation | ☐ | The top bar identifies the current area. A breadcrumb trail was not added. |
| **Optional:** responsive (desktop and mobile) | ☑ | The layout sets the viewport and uses the Bootstrap grid. |

### Usability Issues Found and Fixed

| # | Issue | View / Form | Assigned to | Status |
|---|---|---|---|---|
| 1 | Pages used different spacing, colors and navigation | Welcome, authentication, customer and admin views | Isabella Cadavid Posada | ✅ |
| 2 | A validation error cleared the values the user had typed | Registration, profile, car, category, branch, reservation and payment | Isabella Cadavid Posada | ✅ |

### Screenshots

**Falta (Isabella Cadavid):** captura del formulario de registro antes y después del ajuste visual.

| Before | After |
|---|---|
| <img width="400" alt="Registration form before the shared layout" src="" /> | <img width="400" alt="Registration form after the shared layout" src="" /> |

---

## 6. Internationalization (2 Languages)

- **Languages supported:** English (`en`) and Spanish (`es`)
- **Language files:** `lang/en/*.php` and `lang/es/*.php`: `auth`, `authentication`, `car`, `catalog`, `category`, `general`, `location`, `metrics`, `passwords`, `payment`, `ranking`, `reservation`, `user`, `validation`
- **Language selector:** button in `resources/views/components/navigation/navbar.blade.php`. It sends `POST /locale/{lang}`. `LocaleController` stores `locale` in the session and `SetLocale` applies it on the next request. The README sets `APP_LOCALE=es` and `APP_FALLBACK_LOCALE=en`.
- **Rule followed:** visible text in controllers and Blade views goes through `__()` / `@lang`.

**Falta (Isabella Cadavid):** cuatro capturas. El selector de idioma está en la barra de navegación.

| Screen | English | Spanish |
|---|---|---|
| Welcome (`/`) | <img width="350" alt="Welcome page in English" src="" /> | <img width="350" alt="Welcome page in Spanish" src="" /> |
| Register (`/register`) | <img width="350" alt="Registration form in English" src="" /> | <img width="350" alt="Registration form in Spanish" src="" /> |

---

## 7. Unit Tests

| # | Test | File | What it verifies |
|---|---|---|---|
| 1 | `test_single_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | A one-day reservation costs the daily rate |
| 2 | `test_multiple_day_reservation_cost` | `tests/Unit/ReservationCostTest.php` | A several-day reservation costs the daily rate times the number of days |
| 3 | `test_same_date_returns_minimum_one_day` | `tests/Unit/ReservationCostTest.php` | The same start and end date is charged as one day |
| 4 | `test_overlapping_dates_are_detected` | `tests/Unit/ReservationOverlapTest.php` | Two date ranges that cross each other are detected |
| 5 | `test_non_overlapping_dates_are_not_detected` | `tests/Unit/ReservationOverlapTest.php` | Two separate date ranges are accepted |
| 6 | `test_empty_collection_does_not_overlap` | `tests/Unit/ReservationOverlapTest.php` | An empty reservation list produces no overlap |
| 7 | `test_new_reservation_is_pending_and_cancellable` | `tests/Unit/ReservationStateTest.php` | A new reservation starts as pending and can be cancelled |
| 8 | `test_confirmed_reservation_is_cancellable` | `tests/Unit/ReservationStateTest.php` | A confirmed reservation can be cancelled |
| 9 | `test_cancelled_reservation_is_not_cancellable` | `tests/Unit/ReservationStateTest.php` | A cancelled reservation can no longer be cancelled |
| 10 | `test_state_can_be_changed_via_setter_and_reflected_by_getters` | `tests/Unit/ReservationStateTest.php` | The state setter is reflected by the state getters |
| 11 | `test_cannot_deactivate_with_pending_future_reservation` | `tests/Unit/CarDeactivationTest.php` | A car with a future pending reservation stays active |
| 12 | `test_cannot_deactivate_with_confirmed_future_reservation` | `tests/Unit/CarDeactivationTest.php` | A car with a future confirmed reservation stays active |
| 13 | `test_can_deactivate_with_no_future_reservations` | `tests/Unit/CarDeactivationTest.php` | A car with no future reservations can be deactivated |
| 14 | `test_can_deactivate_when_only_cancelled_reservations_exist` | `tests/Unit/CarDeactivationTest.php` | A car whose future reservations are cancelled can be deactivated |

**How to run:**

```bash
php artisan test
```

**Result:**

**Falta (Wendy):** ejecutar `php artisan test` y pegar la captura en verde.

<img width="600" alt="Test results" src="" />

---

## 8. Own Web Service (JSON)

**Provider team:** Safety Rental

**Consumed by:** Next course team. **Falta (Alejandro):** número y nombre del equipo.

### Endpoint

```
GET http://IP_GCP/api/vehicles
GET http://IP_GCP/api/vehicles/{id}
```

**Falta (Isabella Ocampo):** reemplazar `IP_GCP` por la IP pública de la VM.

### Fields

The collection is returned under the key `vehicles`.

| Field | Type | Description |
|---|---|---|
| `id` | integer | Car identifier |
| `make` | string or null | Brand, taken from the category |
| `model` | string or null | Model, taken from the category |
| `category` | string or null | Category type |
| `location` | string or null | Pickup branch name |
| `daily_rate` | integer | Daily rate in COP |
| `availability` | string | `available` when the car is active |
| `detail_url` | string | Direct link to `/catalog/{id}` |

Active cars are included. A deactivated car is excluded from the list and from the detail endpoint.

### Example Response

```json
{
  "vehicles": [
    {
      "id": 1,
      "make": "Toyota",
      "model": "Corolla",
      "category": "Sedan",
      "location": "Sede El Poblado",
      "daily_rate": 95000,
      "availability": "available",
      "detail_url": "http://IP_GCP/catalog/1"
    }
  ]
}
```

The sample matches a seeded Toyota Corolla assigned to Sede El Poblado.

### Error Handling

`GET /api/vehicles/{id}` returns HTTP 404 when the car does not exist or is deactivated:

```json
{
  "message": "Vehicle not found."
}
```

When no active car exists, `GET /api/vehicles` returns HTTP 200 and `"vehicles": []`.

---

## 9. Consumption of the Preceding Team's Service

**Provider team:** Team 05

**Their endpoint:** the public catalog URL stored in `PARTNER_API_URL`. **Falta (Alejandro):** pegar la URL real del equipo 05.

**Route in our app:** `/partners`

| Component | File |
|---|---|
| Helper | `app/Helpers/PartnerFleetHelper.php` |
| Data | `app/Data/PartnerVehicleData.php` |
| Controller | `app/Http/Controllers/User/PartnerController.php` |
| Route | `routes/web.php` (`GET /partners`, name `partners.index`) |
| View | `resources/views/user/partner/index.blade.php` |

**Error handling:** the helper separates missing configuration, connection failure, timeout, HTTP error, invalid JSON and an empty list. The view shows the matching translated message. The optional token is read from `PARTNER_API_TOKEN` and is kept out of the repository.

**Falta (Alejandro):** captura de `/partners` con los vehículos o con el mensaje de error.

<img width="700" alt="Allied service view" src="" />

---

## 10. Third-Party Service Consumption

**Service:** Google Maps Routes API, `computeRoutes`

**Provider:** Google

**Purpose:** estimate kilometers and minutes by car from the customer's current location to a Safety Rental branch.

**Where it appears:** `GET /route-estimates`, view `resources/views/user/route-estimate/show.blade.php`, form `resources/views/components/route-estimate-form.blade.php`.

**Configuration:** the key and the URL are environment variables, read through `config/services.php`:

- `GOOGLE_MAPS_API_KEY`
- `GOOGLE_ROUTES_API_URL` (`https://routes.googleapis.com/directions/v2:computeRoutes`)
- `GOOGLE_ROUTES_TIMEOUT` (8 seconds)

The key is sent only in the server-side header `X-Goog-Api-Key`. It is not rendered in Blade or JavaScript.

**Error handling:** missing configuration, no connection, timeout, HTTP error, empty response and invalid JSON. The customer sees a translated message.

**Falta (Alejandro):** captura de `/route-estimates` mostrando kilómetros y minutos.

<img width="700" alt="Third-party service" src="" />

---

## 11. Dependency Inversion

**Feature:** confirmed-reservation report in PDF and Excel

| Element | Name | Location |
|---|---|---|
| Interface | `ReportGenerator` | `app/Interfaces/ReportGenerator.php` |
| Concrete class A | `PdfReportGenerator` | `app/Reports/PdfReportGenerator.php` |
| Concrete class B | `ExcelReportGenerator` | `app/Reports/ExcelReportGenerator.php` |
| Binding | `AppServiceProvider` | `app/Providers/AppServiceProvider.php` |
| Consumer | `Admin\ReservationController` | `app/Http/Controllers/Admin/ReservationController.php` |

### How it works

`ReservationController` receives `ReportGenerator` in the constructor. It does not instantiate the PDF or Excel class. `AppServiceProvider` chooses the implementation from the `format` query parameter. `excel` and `xlsx` resolve to `ExcelReportGenerator`. Any other value resolves to `PdfReportGenerator`.

The route is `GET /admin/reservations/report`.

- PDF: `/admin/reservations/report` or `/admin/reservations/report?format=pdf`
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

---

## 12. Docker Deployment on GCP and Continuous Deployment

**Application IP:** [http://IP_GCP](http://IP_GCP). **Falta (Isabella Ocampo):** pegar la IP pública.

**Domain (optional):** **Falta (Isabella Ocampo):** pegar el dominio solo si existe. Si no hay, borrar esta línea.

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

**Falta (Isabella Ocampo):** estas cuatro capturas.

- [ ] GitHub Actions en verde → <img width="500" alt="GitHub Actions run" src="" />
- [ ] Imagen actualizada en Docker Hub → <img width="500" alt="Docker Hub image" src="" />
- [ ] Log de Watchtower actualizando el contenedor → <img width="500" alt="Watchtower log" src="" />
- [ ] Cambio visible en la app sin entrar a la VM → <img width="500" alt="Updated application" src="" />

---

## 13. Additional Improvements

| Improvement | Description | Responsible |
|---|---|---|
| Faker / seeders | `DatabaseSeeder` loads users, categories, cars, branches, reservations and payments. Seeded branches include Sede El Poblado, Sede Laureles and Sede Aeropuerto JMC. Local accounts are documented in the README: `admin@safetyrental.test` / `password` and `customer@safetyrental.test` / `password`. | Wendy Vanessa Atehortúa |
| Home banner | The public page uses the `welcome-hero` section and the customer home uses `dash-hero`, both inside `layouts.app`. | Isabella Cadavid Posada |
| Navigation | Navigation bar with the brand, customer links, administrator links and the language control. | Isabella Cadavid Posada |
| PDF receipt | A customer downloads the receipt of a paid reservation at `/reservations/{id}/receipt`. | Alejandro Correa |
| Ranking and metrics | `/admin/car-ranking` lists the most rented cars. `/admin/metrics` summarizes reservations and payments. | Alejandro Correa |
| User management | An administrator lists, edits and deletes users at `/admin/users`. | Alejandro Correa |

---

## 15. Laravel Implementation

**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)

**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)

**GCP Link:** [Safety Rental](http://IP_GCP/). **Falta (Isabella Ocampo):** la misma IP de la sección 12.

**Docker Hub:** [iocampos1/safetyrental](https://hub.docker.com/r/iocampos1/safetyrental)