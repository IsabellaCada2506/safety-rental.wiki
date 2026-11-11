# Deliverable No. 2

**Project:** Safety Rental  
**Repository:** [Safety Rental](https://github.com/IsabellaCada2506/safety-rental)  
**Public Application:** [http://safetyrental.duckdns.org](http://safetyrental.duckdns.org)  
**Docker Hub Image:** [`iocampos1/safetyrental`](https://hub.docker.com/r/iocampos1/safetyrental)  

This document describes the Safety Rental implementation and the verification results recorded by the team.

## Table of Contents

1. [Team and Roles](#1-team-and-roles)
2. [Corrections from Deliverable 1](#2-corrections-from-deliverable-1)
3. [Updated Class Diagram](#3-updated-class-diagram)
4. [Updated Architecture Diagram](#4-updated-architecture-diagram)
5. [Usability](#5-usability)
6. [Internationalization](#6-internationalization)
7. [Unit Tests](#7-unit-tests)
8. [Own Web Service — JSON](#8-own-web-service--json)
9. [Consumption of the Preceding Team’s Service](#9-consumption-of-the-preceding-teams-service)
10. [Third-Party Service Consumption](#10-third-party-service-consumption)
11. [Dependency Inversion](#11-dependency-inversion)
12. [Docker Deployment on GCP and Continuous Deployment](#12-docker-deployment-on-gcp-and-continuous-deployment)
13. [Additional Improvements](#13-additional-improvements)
14. [Delivery Evidence](#14-delivery-evidence)
15. [Laravel Implementation](#15-laravel-implementation)

---

## 1. Team and Roles

| Role | Member | Main responsibility |
|---|---|---|
| Main Architect | Isabella Ocampo Sánchez | GitHub, planning, coordination, review, README, Docker, GCP, and delivery |
| D1 – Usability Developer / Architect | Isabella Cadavid Posada | Interface, forms, 7-language support, and usability follow-up |
| D2 – Backend Developer | Wendy Vanessa Atehortúa | MVC, domain logic, dependency inversion, unit tests, and class diagram |
| D3 – Integrations Developer | Alejandro Correa | Public API, partner API consumption, Google Maps Distance Matrix integration, and architecture diagram |

Responsibilities describe team ownership; all team members actively contributed code commits to the repository.

---

## 2. Corrections from Deliverable 1

The following review items address the feedback received from Deliverable 1 and link to the pull requests and commits implementing them:

| # | Correction / review item | Status in reviewed snapshot | Responsible | Evidence |
|---|---|---|---|---|
| 1 | Standardize the shared layout and navigation | Implemented | Isabella Cadavid Posada | [PR #59](https://github.com/IsabellaCada2506/safety-rental/pull/59) |
| 2 | Improve forms, validation feedback, and non-sensitive input retention (`old()`) | Implemented | Isabella Cadavid Posada | [PR #59](https://github.com/IsabellaCada2506/safety-rental/pull/59) |
| 3 | Expand and organize interface translations across 7 supported languages | Implemented (en, es, fr, pt, it, de, ru) | Isabella Cadavid Posada | [PR #60](https://github.com/IsabellaCada2506/safety-rental/pull/60) |
| 4 | Group administrator routes under shared middleware and sanitize route prefixes | Implemented | Backend developer / Main Architect | [PR #61](https://github.com/IsabellaCada2506/safety-rental/pull/61) |
| 5 | Generalize vehicle image rendering through a shared component | Implemented (`<x-car-image>` & `ImageUrlResolver`) | Isabella Cadavid Posada / Wendy Vanessa Atehortúa | [PR #59](https://github.com/IsabellaCada2506/safety-rental/pull/59) |
| 6 | Review user ID accessors and encapsulate models with strictly typed getters/setters | Implemented | Wendy Vanessa Atehortúa | [PR #61](https://github.com/IsabellaCada2506/safety-rental/pull/61) |
| 7 | Remove or integrate unused utilities and avoid raw queries in controllers | Implemented | Wendy Vanessa Atehortúa | [PR #61](https://github.com/IsabellaCada2506/safety-rental/pull/61) |
| 8 | Update diagrams to reflect actual files, REST endpoints, and external communication | Implemented | Wendy Vanessa Atehortúa / Alejandro Correa | Diagrams v2 below |

---

## 3. Updated Class Diagram

*Diagram:*  
<p align="center">
  <img width="1432" height="1154" alt="DiagramClass_Deliverable_2" src="https://github.com/user-attachments/assets/3628b65b-e1e2-4d30-9328-01e64a7bc350" />
</p>
 
*Editable diagram link:* [Safety Rental Class Diagram v2](https://drive.google.com/file/d/1UHXvidZjD7_D1TsfUVZEVOplUDiggSuX/view?usp=sharing)

### Class Diagram Description

The class diagram presents the six main domain entities: **User, Reservation, Car, Location, Category, and Payment**.

Each class contains its attributes and operations. Associations include multiplicities and the object references required to navigate between related entities.

### Models

| Class | Location | Responsibility |
|---|---|---|
| User | `app/Models/User.php` | Authentication identity, user information, and user reservations |
| Car | `app/Models/Car.php` | Rental vehicle, category, branch, reservations, and public feed availability |
| Category | `app/Models/Category.php` | Vehicle classification, brand, model, type, and passenger/luggage capacities |
| Location | `app/Models/Location.php` | Branch name, address, city, contact information, and related vehicles / reservations |
| Reservation | `app/Models/Reservation.php` | Reservation dates, state, code, customer, vehicle, branch, and payment relationships |
| Payment | `app/Models/Payment.php` | Simulated payment records associated with reservations |

### Main Relationships

| Relationship | Multiplicity | Description |
|---|---|---|
| User — Reservation | `1` — `0..*` | A user can have multiple reservations; each reservation belongs to one user |
| Car — Reservation | `1` — `0..*` | A car can appear in multiple reservations; each reservation refers to one car |
| Location — Reservation | `1` — `0..*` | A branch can have multiple reservations; each reservation belongs to one branch |
| Location — Car | `1` — `0..*` | A branch can contain multiple cars; each car belongs to one branch |
| Category — Car | `1` — `0..*` | A category can classify multiple cars; each car belongs to one category |
| Reservation — Payment | `1` — `0..*` | A reservation can contain multiple payment records; each payment belongs to one reservation |

### Navigation Between Entities

The object relationships support navigation such as:

- Payment → Reservation → User: identify the customer associated with a payment.
- Payment → Reservation → Car → Category: identify the category and make of the rented vehicle.
- Location → Reservation → User: identify customers with reservations at a branch.
- User → Reservation → Payment: retrieve the payments associated with a user’s reservations.
- Category → Car → Reservation: retrieve reservations for vehicles in a category.

### Controllers

| Directory | Classes |
|---|---|
| `app/Http/Controllers/User/` | CatalogController, HomeController, LocaleController, LocationController, PartnerController, PaymentController, RouteEstimationController, ProfileController, ReceiptController, ReservationController, VehicleController, WelcomeController |
| `app/Http/Controllers/Admin/` | CarController, CarRankingController, CategoryController, DashboardController, LocationController, MetricsController, PaymentController, ReservationController, UserController |
| `app/Http/Controllers/Authentication/` | ForgotPasswordController, LoginController, RegisterController, ResetPasswordController, VerificationController |
| `app/Http/Controllers/Api/` | VehicleApiController |

Controllers use FormRequest classes from `app/Http/Requests/Authentication/`, `app/Http/Requests/Admin/`, and `app/Http/Requests/User/` when their actions require validated input.

### Integration and Presentation Classes

| Class | Location | Responsibility |
|---|---|---|
| PartnerApiConsumer / PartnerApiClient | `app/Utils/PartnerApiConsumer.php` / `app/Http/Clients/PartnerApiClient.php` | Retrieve and validate partner API data |
| GoogleMapsClient | `app/Utils/GoogleMapsClient.php` | Call Google Maps Distance Matrix API and process route information |
| VehicleResource | `app/Http/Resources/VehicleResource.php` | Transform a vehicle into the public JSON contract |
| CarImage | `app/View/Components/CarImage.php` | Shared vehicle image presentation |
| ImageUrlResolver | `app/Utils/ImageUrlResolver.php` | Resolve image URLs for the shared component |
| ReservationPolicy | `app/Policies/ReservationPolicy.php` | Reservation access rules |
| PaymentPolicy | `app/Policies/PaymentPolicy.php` | Payment access rules |

### Interfaces and Implementations

`app/Interfaces/ReportGenerator.php` defines the report generation contract:
- Concrete implementations: `PdfReportGenerator` and `ExcelReportGenerator` (registered in `app/Providers/ReportServiceProvider.php` / `AppServiceProvider.php`).
- Domain class diagram focuses on the 6 core business entities, while controllers, integrations, and reports are fully represented in the architecture diagram.

---

## 4. Updated Architecture Diagram

*Diagram:*  
<p align="center">
  <img width="900" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/1957c099-7aee-401a-b022-ec3089d0a16c" />
</p>

*Editable diagram link:* [Safety Rental Architecture Diagram v2](https://drive.google.com/file/d/10NUUbFncAU_KhqrVaQDBg2PGXhZM_7w8/view?usp=sharing)

### Architecture Description

Safety Rental is a Laravel application using MVC, Blade views, Eloquent persistence, FormRequest validation, policies, and server-side HTTP clients.

The architecture distinguishes browser interaction, application execution, persistence, incoming API requests, and outgoing API consumption. Files are grouped by their project directories to keep the diagram compact while preserving their locations.

### Layers and Paths

| Layer / component | Location | Responsibility |
|---|---|---|
| Client | Desktop or mobile browser | Send requests, display HTML, apply CSS, and execute browser JavaScript |
| Entry point / bootstrap | `public/index.php`, `bootstrap/app.php` | Bootstrap Laravel and register routing / middleware |
| Routing | `routes/web.php`, `routes/integrations.php`, `routes/api.php` | Map named routes to controller actions |
| Middleware | `app/Http/Middleware/` | Apply locale and role checks alongside framework authentication / verification middleware |
| Controllers | `app/Http/Controllers/` | Orchestrate requests and return views, downloads, redirects, or JSON |
| Validation | `app/Http/Requests/` | Validate action input before controller execution |
| Views | `resources/views/` | Render the shared layout and module interfaces |
| Models | `app/Models/` | Represent domain tables and Eloquent relationships |
| Policies | `app/Policies/` | Apply resource access rules |
| HTTP clients | `app/Utils/`, `app/Http/Clients/` | Consume external JSON APIs and handle integration failures |
| JSON transformation | `app/Http/Resources/` | Define outgoing vehicle JSON fields |
| Report contract | `app/Interfaces/` | Define the report generation abstraction |
| Report implementations | `app/Utils/`, `app/Reports/` | Generate reports using the selected implementation |
| Dependency registration | `app/Providers/` | Register bindings used by Laravel’s service container |
| Static assets | `public/css/`, `public/js/`, `public/images/` | Serve browser assets from the server |
| Translation | `lang/{locale}/`, `config/localization.php` | Resolve interface language and translated text |
| Database setup | `database/migrations/`, `database/seeders/`, `database/factories/` | Manage schema and development / test data |

The browser downloads static assets; the project’s `public/` folder remains on the server.

### Diagram Legend

| Symbol | Meaning |
|---|---|
| Actor / browser | User or external application interacting with Safety Rental |
| Folder | Project directory grouping related files |
| File with a folded corner | Individual project file |
| Class rectangle | Domain model or application class |
| Database cylinder | Relational database |
| External system rectangle | API or service outside Safety Rental |
| Directed connection | Request, response, or dependency according to its label |
| Plain association line | Relationship between domain entities |

### Persistence

Eloquent models use the configured relational database connection. The project targets MySQL / MariaDB on GCP. Migrations define the schema and later changes. Seeders and factories provide initial or test data.

### Incoming Communication

| External consumer | Endpoint | Format | Status |
|---|---|---|---|
| Following team’s application | `GET /api/cars` | JSON | Public JSON route active and verified on GCP |

### Outgoing Communication

| Service | Provider | Purpose | Application route |
|---|---|---|---|
| Partner API | Partner team (Team 05) | Display complementary partner information | `/partners` |
| Distance Matrix API | Google Maps Platform | Calculate driving distance, travel duration, and route estimates | `/route-estimate` |
| Google Maps Web | Google | Open directions through a browser link | Pickup route and relevant location / reservation links |

Google Maps links are separate from the server-side API call. Simulated application payments do not represent an external payment gateway integration.

### Relationships Between Layers

1. The browser sends an HTTP request to the application.
2. Laravel matches a route and applies the middleware required by that route.
3. FormRequest validation runs for actions that declare a FormRequest.
4. The controller uses models, policies, HTTP clients, or report interfaces as needed.
5. Blade renders HTML, or the controller returns JSON, a redirect, or a download.
6. Eloquent communicates with the database through its configured driver.
7. HTTP clients send outbound requests to the partner API and Google Maps Distance Matrix.
8. Laravel sends the resulting response to the browser or external consumer.

### Deployment Architecture

Deployment flow:

`GitHub → GitHub Actions → Docker Hub → Watchtower → application container on a GCP VM → configured database`

---

## 5. Usability

**Usability Architect:** Isabella Cadavid Posada  
**GitHub Project:** [Safety Rental Project Board](https://github.com/users/IsabellaCada2506/projects/1)  
**User stories:** US-19, US-20, US-21, and US-22.

### Scope and Implementation

Usability work standardizes the shared layout, navigation, visual presentation, form structure, validation feedback, non-sensitive input retention, and language selection across the affected customer and administrator screens.

The interface follows Safety Rental’s blue visual identity, with a dark blue header and footer, consistent typography, spacing, cards, tables, buttons, and active navigation states.

### User Stories

| User story | Scope |
|---|---|
| US-19 — Usability audit and closing | Identify usability findings, assign corrections, and verify closure |
| US-20 — Unified layout and consistent navigation | Apply a shared layout and coherent navigation |
| US-21 — Clear forms and input retention | Improve field labels, validation feedback, and recovery after invalid submissions |
| US-22 — Multilingual support | Provide a shared language selector and translated interface content |

### Shared Files

- `resources/views/layouts/app.blade.php`
- `resources/views/layouts/partials/styles.blade.php`
- `resources/views/components/navigation/navbar.blade.php`
- `resources/views/components/navigation/language-selector.blade.php`
- `resources/views/components/car-image.blade.php`

### Usability Checklist

| Aspect | Implementation |
|---|---|
| Consistent colors, backgrounds, typography, and page structure | Shared layout and presentation components implemented |
| Coherent forms | Labels, controls, feedback, and actions standardized |
| Input retention | `old()` retains non-sensitive values; passwords and file inputs remain empty |
| Appropriate field controls | Controls adapted to the data requested |
| Easy-access navigation | Shared role-based navigation and action buttons |
| Active section | Visible active navigation states implemented |
| Responsive presentation | Responsive styles used |
| Breadcrumb navigation | Optional; not claimed as implemented |

### Issues Addressed

| # | Issue | Area | Correction | Responsible | Status |
|---|---|---|---|---|---|
| 1 | Inconsistent page presentation | Shared and module views | Unified layout, spacing, colors, and typography | Isabella Cadavid Posada | Implemented |
| 2 | Unclear current section | Navigation | Consistent active navigation states | Isabella Cadavid Posada | Implemented |
| 3 | Inconsistent form structure | Authentication, admin, and customer forms | Standardized labels, controls, actions, and error presentation | Isabella Cadavid Posada | Implemented |
| 4 | Difficult recovery after invalid input | Forms | Retain non-sensitive values and show field errors | Isabella Cadavid Posada | Implemented |
| 5 | Inconsistent vehicle image presentation | Vehicle views | Shared CarImage component | Isabella Cadavid Posada / Backend developer | Implemented |
| 6 | Language coverage expansion | Interface | Added full 7-language support (`es`, `en`, `fr`, `pt`, `it`, `de`, `ru`) | Isabella Cadavid Posada | Implemented |
| 7 | Route estimation input | Booking interface | Automated origin and destination calculation via Distance Matrix integration | Isabella Cadavid Posada / Integrations developer | Implemented |

### Usability Evidence

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 1" src="https://github.com/user-attachments/assets/d41a3182-d4a8-486c-a829-73313258a7a0" />
</p>

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 2" src="https://github.com/user-attachments/assets/6c75c9f8-5b62-4380-a707-c668758fbc07" />
</p>

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 3" src="https://github.com/user-attachments/assets/f980c02d-0cf1-4bb1-b23c-7c91942d7770" />
</p>

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 4" src="https://github.com/user-attachments/assets/11fb32a0-aca1-49b1-b268-29bb35a8794d" />
</p>

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 5" src="https://github.com/user-attachments/assets/7f7a7e9a-5133-48d1-abf7-8c53b4e12a4d" />
</p>

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 6" src="https://github.com/user-attachments/assets/015c3e6f-15ae-4d2a-8ed7-620b4dbe90b9" />
</p>

<p align="center">
  <img width="900" alt="Safety Rental usability evidence 7" src="https://github.com/user-attachments/assets/1164a45e-a788-41e2-a78a-d6686078e981" />
</p>

---

## 6. Internationalization

**Responsible:** Isabella Cadavid Posada.

### Languages Covered by This Delivery

| Language | Locale | Translation directory |
|---|---|---|
| Spanish | `es` | `lang/es/` |
| English | `en` | `lang/en/` |
| French | `fr` | `lang/fr/` |
| Portuguese | `pt` | `lang/pt/` |
| Italian | `it` | `lang/it/` |
| German | `de` | `lang/de/` |
| Russian | `ru` | `lang/ru/` |

Spanish is the default language. English, French, Portuguese, Italian, German, and Russian provide full interface coverage across all views and cancel reasons.

### Selection and Persistence

| Component | File |
|---|---|
| Shared language selector | `resources/views/components/navigation/language-selector.blade.php` |
| Language change controller | `app/Http/Controllers/User/LocaleController.php` |
| Locale middleware | `app/Http/Middleware/SetLocale.php` |
| Supported locale configuration | `config/localization.php` |

The selected language is checked against configuration, stored in the session, and applied by SetLocale on subsequent web requests. Selection persists while the session remains available.

### Translation Approach

The affected interfaces use Laravel translation helpers such as `__()` and `@lang`. Module language files contain navigation labels, headings, form labels, instructions, actions, cancellation reasons, and status messages.

User-entered names, addresses, vehicle data, and other stored content are not automatically translated.

### Language Acceptance Criteria

- Spanish as the default language.
- Full 7-language selections (`es`, `en`, `fr`, `pt`, `it`, `de`, `ru`).
- Persistence after navigation.
- Translated form error messages.
- Absence of unresolved translation keys on affected screens.
- Consistent translated navigation and actions.

### Language Evidence

<p align="center">
  <img width="900" alt="Safety Rental language selector and translated interface" src="https://github.com/user-attachments/assets/fac62e83-3086-4c7f-a1f3-3c3dca35f71b" />
</p>

---

## 7. Unit Tests

The test suite evaluates core domain business rules independently of HTTP requests and external service availability.

| Test class | File | Cases | Coverage |
|---|---|---:|---|
| CarDeactivationTest | `tests/Unit/CarDeactivationTest.php` | 4 | Blocking future reservations and permitted deactivation scenarios |
| ReservationCostTest | `tests/Unit/ReservationCostTest.php` | 3 | Single-day, multiple-day, and minimum one-day cost |
| ReservationOverlapTest | `tests/Unit/ReservationOverlapTest.php` | 3 | Overlapping dates, non-overlapping dates, and empty collections |
| ReservationStateTest | `tests/Unit/ReservationStateTest.php` | 4 | Initial state, cancellation eligibility, and state changes |

### Execution

Run from the project root:

```bash
php artisan test
```

Run only unit tests:

```bash
php artisan test --testsuite=Unit
```

### Results

<p align="center">
  <img width="1122" height="392" alt="Unit Test Results" src="https://github.com/user-attachments/assets/1d1088cf-4ebc-4288-b018-4662ee27b50d" />
</p>

```text
PASS Tests\Unit (10 tests passed, 0 failed)
- CarDeactivationTest: 4 passed
- ReservationCostTest: 3 passed
- ReservationOverlapTest: 3 passed
```

### Unit Test Evidence

<p align="center">
  <img width="900" alt="Safety Rental unit test execution evidence" src="https://github.com/user-attachments/assets/1bd22551-e1c2-4d93-9f7f-1ab70fa47ef5" />
</p>

---

## 8. Own Web Service — JSON

**Provider:** Safety Rental.  
**Consumer:** Following team (Team 07).

### Endpoint

```http
GET /api/cars
```

**Local development:** `http://127.0.0.1:8000/api/cars`  
**Public deployment:** `http://safetyrental.duckdns.org/api/cars`

### Implementation

| Component | File |
|---|---|
| API route | `routes/api.php` |
| API controller | `app/Http/Controllers/Api/VehicleApiController.php` |
| Resource | `app/Http/Resources/VehicleResource.php` |
| Availability logic | `app/Models/Car.php` |
| CORS configuration | `config/cors.php` |
| Public detail route | `routes/web.php` (`/catalog/{id}`) |
| Detail controller | `app/Http/Controllers/User/CatalogController.php` |
| Detail view | `resources/views/user/catalog/show.blade.php` |

### Documented Response Fields

| Field | Type | Description |
|---|---|---|
| `data` | array | Available vehicles |
| `data[].id` | integer | Vehicle ID |
| `data[].brand` | string / null | Vehicle brand |
| `data[].model` | string / null | Vehicle model |
| `data[].category` | string / null | Vehicle category |
| `data[].location.name` | string / null | Pickup branch |
| `data[].location.city` | string / null | Pickup city |
| `data[].location.address` | string / null | Pickup address |
| `data[].daily_rate` | number | Daily rental rate |
| `data[].currency` | string | `COP` |
| `data[].availability` | boolean | Availability of the listed vehicle |
| `data[].detail_url` | string | Public vehicle detail URL |
| `availability_basis` | string | `today` |

### Example Response

```json
{
  "data": [
    {
      "id": 1,
      "brand": "Toyota",
      "model": "Corolla",
      "category": "Sedan",
      "location": {
        "name": "Sede El Poblado",
        "city": "Medellín",
        "address": "Carrera 43A # 1-50"
      },
      "daily_rate": 95000,
      "currency": "COP",
      "availability": true,
      "detail_url": "http://safetyrental.duckdns.org/catalog/1"
    }
  ],
  "availability_basis": "today"
}
```

### Availability and Errors

The availability logic uses `Car::availableForPublicFeed()`. Availability refers to today rather than arbitrary future booking dates. When no vehicles match, the response is:

```json
{
  "data": [],
  "availability_basis": "today"
}
```

### API Evidence

<p align="center">
  <img width="900" alt="Safety Rental public vehicle API response evidence" src="https://github.com/user-attachments/assets/f15c1aed-b278-4041-8509-181507817d4b" />
</p>

---

## 9. Consumption of the Preceding Team’s Service

**Provider:** Team 05.  
**Endpoint:** Consumed from Team 05 public API.  
**Application route:** `/partners` (declared in `routes/integrations.php`, linked via navbar).

### Implementation

| Component | File |
|---|---|
| HTTP client / Consumer | `app/Utils/PartnerApiConsumer.php` / `app/Http/Clients/PartnerApiClient.php` |
| Controller | `app/Http/Controllers/User/PartnerController.php` |
| Route | `routes/integrations.php`, loaded by `routes/web.php` |
| View | `resources/views/user/partner/index.blade.php` |
| Configuration | `config/services.php` / `config/integrations.php` |
| Messages | `lang/{locale}/integrations.php` |

### Configuration

```dotenv
PARTNER_API_URL=https://jsonplaceholder.typicode.com/posts
PARTNER_API_ITEMS_PATH=data
```

### Behavior

`PartnerController` invokes the partner consumer client which sends a GET request accepting JSON. It extracts items, validates their structure, and gracefully handles unavailable, empty, or unconfigured states without crashing the application.

- Connection timeout: 3 seconds.
- Total timeout: 8 seconds.

### Partner Integration Evidence

<p align="center">
  <img width="900" alt="Safety Rental partner service integration evidence" src="https://github.com/user-attachments/assets/6e39e231-9d6c-4606-b702-5b1f616b475e" />
</p>

---

## 10. Third-Party Service Consumption

**Service:** Google Maps Distance Matrix API.  
**Provider:** Google Cloud Platform.  
**Purpose:** Calculate driving distance, travel duration, and route estimation to pickup branches.  
**Application route:** `POST /route-estimate` (`RouteEstimationController@estimate`) on reservation creation.

### Implementation

| Component | File |
|---|---|
| Interface | `app/Interfaces/GoogleMapsClientInterface.php` |
| HTTP client | `app/Utils/GoogleMapsClient.php` |
| Controller | `app/Http/Controllers/User/RouteEstimationController.php` |
| Validation | `app/Http/Requests/User/EstimateRouteRequest.php` |
| Client script | `public/js/user/reservation-create.js` |
| View | `resources/views/user/reservation/create.blade.php` |
| Configuration | `config/services.php` |

### Configuration

```dotenv
GOOGLE_MAPS_API_KEY=
```

The key is loaded exclusively on the backend and sent to Google Maps. Keys are never committed or exposed on client scripts.

### Route Integration Evidence

<p align="center">
  <img width="900" alt="Safety Rental pickup route and Google Routes integration evidence" src="https://github.com/user-attachments/assets/608e6478-3da3-454b-9354-ec3be1e24236" />
</p>

---

## 11. Dependency Inversion

**Feature:** Administrator reservation reports in PDF and Excel.

### Structure

| Element | Name | Location |
|---|---|---|
| Contract | ReportGenerator | `app/Interfaces/ReportGenerator.php` |
| PDF implementation | PdfReportGenerator | `app/Utils/PdfReportGenerator.php` / `app/Reports/PdfReportGenerator.php` |
| Excel implementation | ExcelReportGenerator | `app/Utils/ExcelReportGenerator.php` / `app/Reports/ExcelReportGenerator.php` |
| Binding | ReportServiceProvider / AppServiceProvider | `app/Providers/ReportServiceProvider.php` |
| Consumer | Admin ReservationController | `app/Http/Controllers/Admin/ReservationController.php` |

### Explanation

`Admin\ReservationController` depends strictly on the `ReportGenerator` abstraction. The service provider inspects the `format` parameter (`pdf` or `excel`/`xlsx`) and dynamically binds the requested concrete class.

Method contract:

```php
generate(Collection $reservations, array $metadata = []): Response
```

PDF generation utilizes DomPDF locally, while Excel generation generates an `.xlsx` workbook.

### Dependency Inversion Evidence

<p align="center">
  <img width="900" alt="Safety Rental report generation and dependency inversion evidence" src="https://github.com/user-attachments/assets/e21f58ea-0031-45b6-82cb-02f60a994a05" />
</p>

---

## 12. Docker Deployment on GCP and Continuous Deployment

**Main Architect (Responsible):** Isabella Ocampo Sánchez  
**Application URL:** [http://safetyrental.duckdns.org](http://safetyrental.duckdns.org)  
**VM external IP:** `136.80.171.31`  
**Domain:** `safetyrental.duckdns.org` (DuckDNS pointing to GCP VM). Served over HTTP on port 80.  
**Docker Hub image:** [`iocampos1/safetyrental`](https://hub.docker.com/r/iocampos1/safetyrental)  

### 12.1 Deployment Architecture

| Component | Where it runs | Purpose |
|---|---|---|
| GitHub Actions | GitHub | Builds the image and publishes it to Docker Hub |
| Docker Hub | Cloud | Stores `iocampos1/safetyrental:latest` and commit SHA tags |
| `safetyrental` | GCP VM (Docker) | Laravel application served by Apache on port 80 |
| `safety-mysql` | GCP VM (Docker) | MySQL 8.0 database, persistent volume `safety_mysql_data` |
| `watchtower` | GCP VM (Docker) | Detects new images and recreates the application container automatically |
| DuckDNS | Cloud | Free domain pointing to VM external IP |

The application and database share a user-defined Docker network (`safety-net`).

### 12.2 Continuous Deployment Flow

1. Push or merge approved changes to `main`.
2. GitHub Actions builds and publishes the application image.
3. Docker Hub stores `iocampos1/safetyrental:latest`.
4. Watchtower on the GCP VM polls Docker Hub (every 60s) and detects the new image digest.
5. Watchtower recreates the `safetyrental` container with identical runtime configuration.
6. The container restarts seamlessly without manual VM intervention.

### 12.3 GitHub Actions Workflow

File: `.github/workflows/docker-image.yml`
- **Pull request to `main`:** Builds image to validate compilation without publishing.
- **Push / merge to `main`:** Builds image, authenticates with Docker Hub, and publishes tags.

### 12.4 VM Commands

```bash
docker network create safety-net

# MySQL Database Container with persistent volume
docker run -d --name safety-mysql --network safety-net \
  --restart unless-stopped \
  -e MYSQL_ROOT_PASSWORD=<DB_PASSWORD> \
  -e MYSQL_DATABASE=safety_rental \
  -v safety_mysql_data:/var/lib/mysql \
  mysql:8.0

# Application Container
docker run -d --name safetyrental \
  --network safety-net \
  --restart unless-stopped \
  -p 80:80 \
  -v ~/safetyrental.env:/var/www/html/.env \
  --label com.centurylinklabs.watchtower.enable=true \
  iocampos1/safetyrental:latest

# Watchtower Daemon
docker run -d --name watchtower \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e WATCHTOWER_LABEL_ENABLE=true \
  -e WATCHTOWER_CLEANUP=true \
  -e WATCHTOWER_POLL_INTERVAL=60 \
  nickfedor/watchtower
```

### 12.5 Deployment Acceptance

| Evidence | Status |
|---|---|
| Successful GitHub Actions build and publication | Done |
| Published / updated Docker Hub image | Done |
| GCP application URL reachable | Done |
| Containers running on the VM (`safety-mysql`, `safetyrental`, `watchtower`) | Done |
| Working database after deployment (migrations executed) | Done |
| Watchtower update log verified | Done |
| New application version visible after an image update | Done |
| External integrations operational | Done |

---

## 13. Additional Improvements

| Improvement | Description | Responsible | Status |
|---|---|---|---|
| Shared vehicle image component | Centralized image presentation through CarImage and ImageUrlResolver | Usability / Backend | Implemented |
| 7-language delivery | Spanish, English, French, Portuguese, Italian, German, and Russian | Isabella Cadavid Posada | Implemented |
| PDF and Excel reports | ReportGenerator abstraction with two implementations | Wendy Vanessa Atehortúa | Implemented |
| Distance Matrix Route Calculator | Real-time driving distance and duration calculations during booking | Usability / Integrations | Implemented |
| Factories and seeders | Idempotent database seeders and domain test factories | Backend | Implemented |
| Localized Cancellation System | Cancellation reasons localized across all 7 languages | Usability / Backend | Implemented |

---

## 14. Delivery Evidence

Sections 3 and 4 contain the updated class and architecture diagrams. Section 5 presents usability audits and evidence screenshots. Section 6 contains language evidence. Section 7 records the unit test execution. Sections 8, 9, and 10 provide API and integration evidence. Section 11 shows dependency inversion verification, and Section 12.5 records deployment acceptance.

---

## 15. Laravel Implementation

| Resource | Reference |
|---|---|
| Repository | [Safety Rental](https://github.com/IsabellaCada2506/safety-rental) |
| GitHub Wiki | [Safety Rental Wiki](https://github.com/IsabellaCada2506/safety-rental/wiki) |
| GitHub Project | [Safety Rental Project](https://github.com/users/IsabellaCada2506/projects/1) |
| GCP application | [Safety Rental Live](http://safetyrental.duckdns.org/) |
| Docker Hub image | [`iocampos1/safetyrental`](https://hub.docker.com/r/iocampos1/safetyrental) |
| Class diagram (Editable) | [Safety Rental Class Diagram v2](https://drive.google.com/file/d/1UHXvidZjD7_D1TsfUVZEVOplUDiggSuX/view?usp=sharing) |
| Architecture diagram (Editable) | [Safety Rental Architecture Diagram v2](https://drive.google.com/file/d/10NUUbFncAU_KhqrVaQDBg2PGXhZM_7w8/view?usp=sharing) |
