# Deliverable No. 2

**Project:** Safety Rental  
**Repository:** [Safety Rental](https://github.com/IsabellaCada2506/safety-rental)

This document describes the reviewed implementation and identifies outstanding delivery checks. **Implemented** means the code is present; it does not mean deployment or live integration has been independently verified. **Pending** means confirmation, execution results, implementation, or delivery evidence is still required.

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
14. [Outstanding Delivery Items](#14-outstanding-delivery-items)
15. [Laravel Implementation](#15-laravel-implementation)

## 1. Team and Roles

| Role | Member | Main responsibility |
|---|---|---|
| Main Architect | Isabella Ocampo Sánchez | GitHub, planning, coordination, review, README, Docker, GCP, and delivery |
| D1 – Usability Developer / Architect | Isabella Cadavid Posada | Interface, forms, languages, and usability follow-up |
| D2 – Backend Developer | Wendy Vanessa Atehortúa | MVC, domain logic, dependency inversion, unit tests, and class diagram |
| D3 – Integrations Developer | Alejandro Correa | Public API, partner API consumption, Google Routes integration, and architecture diagram |

Responsibilities describe team ownership; they do not imply that each assigned feature is complete.

## 2. Corrections from Deliverable 1

The following review items must be associated with their original instructor feedback and the corresponding PR or commit before they are closed.

| # | Correction / review item | Status in reviewed snapshot | Responsible | Evidence |
|---|---|---|---|---|
| 1 | Standardize the shared layout and navigation | Implemented; final usability verification pending | Isabella Cadavid Posada | Pending PR / commit link |
| 2 | Improve forms, validation feedback, and non-sensitive input retention | Implemented; final form-by-form verification pending | Isabella Cadavid Posada | Pending PR / commit link |
| 3 | Expand and organize interface translations | Spanish, English, French, Portuguese, and Italian included; final translation review pending | Isabella Cadavid Posada | Pending PR / commit link |
| 4 | Group administrator routes under shared middleware | Pending confirmation in the final branch | Backend developer / Main Architect | Pending PR / commit link |
| 5 | Generalize vehicle image rendering through a shared component | CarImage component and ImageUrlResolver are present | Isabella Cadavid Posada / Backend developer | Pending PR / commit link |
| 6 | Review use of user ID getters and centralized reservation code generation | Pending final branch review | Backend developer | Pending PR / commit link |
| 7 | Remove or integrate unused utilities | Pending final review of application callers | Backend developer | Pending PR / commit link |
| 8 | Update diagrams to reflect actual files and external communication | Final insertion and approval pending | Backend developer / Integrations developer | Diagrams below |

**Original instructor correction list:** Pending reconciliation with the official feedback. This table is not a substitute for that source.

## 3. Updated Class Diagram

*Diagram:* 
<img width="1432" height="1154" alt="DiagramClass_Deliverable_2" src="https://github.com/user-attachments/assets/3628b65b-e1e2-4d30-9328-01e64a7bc350" />
 
*Editable diagram link:* (https://drive.google.com/file/d/1UHXvidZjD7_D1TsfUVZEVOplUDiggSuX/view?usp=sharing)

### Class Diagram Description

The class diagram presents the six main domain entities: **User, Reservation, Car, Location, Category, and Payment**.

Each class contains its attributes and operations. Associations include multiplicities and the object references required to navigate between related entities.

### Models

| Class | Location | Responsibility |
|---|---|---|
| User | `app/Models/User.php` | Authentication identity, user information, and user reservations |
| Car | `app/Models/Car.php` | Rental vehicle, category, branch, reservations, and public feed availability |
| Category | `app/Models/Category.php` | Vehicle classification, make, model, and type |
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

The final diagram and database relationships must agree with the final implementation.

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
| `app/Http/Controllers/User/` | CatalogController, HomeController, LocaleController, LocationController, PartnerController, PaymentController, PickupRouteController, ProfileController, ReceiptController, ReservationController, VehicleController, WelcomeController |
| `app/Http/Controllers/Admin/` | CarController, CarRankingController, CategoryController, DashboardController, LocationController, MetricsController, PaymentController, ReservationController, UserController |
| `app/Http/Controllers/Authentication/` | ForgotPasswordController, LoginController, RegisterController, ResetPasswordController, VerificationController |
| `app/Http/Controllers/Api/` | VehicleApiController |

Controllers use FormRequest classes from `app/Http/Requests/Authentication/`, `app/Http/Requests/Admin/`, and `app/Http/Requests/User/` when their actions require validated input.

### Integration and Presentation Classes

| Class | Location | Responsibility |
|---|---|---|
| PartnerApiClient | `app/Http/Clients/PartnerApiClient.php` | Retrieve and validate partner API data |
| GoogleMapsRoutesClient | `app/Http/Clients/GoogleMapsRoutesClient.php` | Call Google Routes and process route information |
| VehicleResource | `app/Http/Resources/VehicleResource.php` | Transform a vehicle into the public JSON contract |
| CarImage | `app/View/Components/CarImage.php` | Shared vehicle image presentation |
| ImageUrlResolver | `app/Utils/ImageUrlResolver.php` | Resolve image URLs for the shared component |
| ReservationPolicy | `app/Policies/ReservationPolicy.php` | Reservation access rules |
| PaymentPolicy | `app/Policies/PaymentPolicy.php` | Payment access rules |

There is no custom `app/Services/` layer in this implementation. External API communication belongs to `app/Http/Clients/`.

### Interfaces and Implementations

`app/Interfaces/ReportGenerator.php` defines the report generation contract.

The latest main-branch review identified the report implementations in `app/Utils/` and their registration in `ReportServiceProvider`. These locations must also appear consistently in the architecture diagram and the dependency inversion section.

The domain class diagram focuses on the six business entities. Controllers, HTTP clients, resources, providers, and report dependencies are explained in the architecture diagram.

## 4. Updated Architecture Diagram

*Diagram:* 
<p align="center">
  <img width="900" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/1957c099-7aee-401a-b022-ec3089d0a16c" />
</p>

*Editable diagram link:* (https://drive.google.com/file/d/10NUUbFncAU_KhqrVaQDBg2PGXhZM_7w8/view?usp=sharing)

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
| HTTP clients | `app/Http/Clients/` | Consume external JSON APIs and handle integration failures |
| JSON transformation | `app/Http/Resources/` | Define outgoing vehicle JSON fields |
| Report contract | `app/Interfaces/` | Define the report generation abstraction |
| Report implementations | `app/Utils/` | Generate reports using the selected implementation |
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

Eloquent models use the configured relational database connection. The project targets MySQL / MariaDB.

Migrations define the schema and later changes. Seeders and factories provide initial or test data.

The final deployment database host and any Cloud SQL setup remain to be confirmed.

### Incoming Communication

| External consumer | Endpoint | Format | Status |
|---|---|---|---|
| Following team’s application | `GET /api/cars` | JSON | Endpoint identified in the latest main-branch review; public deployment and consumer confirmation pending |

The earlier `/api/vehiculos` label must be updated wherever it remains in diagrams or documentation.

### Outgoing Communication

| Service | Provider | Purpose | Application route |
|---|---|---|---|
| Partner API | Partner team; final team identification pending reconciliation | Display complementary partner information | `/partners` |
| Google Routes API | Google | Calculate driving distance, duration, and instructions | `/catalog/{id}/pickup-route` |
| Google Maps website / app | Google | Open directions through a browser link | Pickup route and relevant location / reservation links |

The earlier `/aliados` label must be updated wherever it remains.

Google Maps links are separate from the server-side Routes API call. Simulated application payments do not represent an external payment gateway integration.

### Relationships Between Layers

1. The browser sends an HTTP request to the application.
2. Laravel matches a route and applies the middleware required by that route.
3. FormRequest validation runs for actions that declare a FormRequest.
4. The controller uses models, policies, HTTP clients, or report interfaces as needed.
5. Blade renders HTML, or the controller returns JSON, a redirect, or a download.
6. Eloquent communicates with the database through its configured driver.
7. HTTP clients send outbound requests to the partner API and Google Routes.
8. Laravel sends the resulting response to the browser or external consumer.

The public vehicle API does not require the customer authentication middleware used by the route planner.

### Deployment Architecture

Target flow, pending operational verification:

`GitHub → GitHub Actions → Docker Hub → Watchtower → application container on a GCP VM → configured database`

## 5. Usability

**Usability Architect:** Isabella Cadavid Posada  
**GitHub Project:** [Safety Rental Project](https://github.com/users/IsabellaCada2506/projects/1)  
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

| Aspect | Implementation | Final verification |
|---|---|---|
| Consistent colors, backgrounds, typography, and page structure | Shared layout and presentation components implemented | Final review of affected deployed views pending |
| Coherent forms | Labels, controls, feedback, and actions standardized | Valid and invalid submissions to verify |
| Input retention | `old()` retains non-sensitive values; passwords and file inputs remain empty | Form-by-form confirmation pending |
| Appropriate field controls | Controls adapted to the data requested | Final affected-form review pending |
| Easy-access navigation | Shared role-based navigation and action buttons | Link-by-link verification pending |
| Active section | Visible active navigation states implemented | Final route review pending |
| Responsive presentation | Responsive styles used | Desktop / mobile verification pending |
| Breadcrumb navigation | Optional; not claimed as implemented | Not applicable to current delivery claim |

### Issues Addressed

| # | Issue | Area | Correction | Responsible | Status |
|---|---|---|---|---|---|
| 1 | Inconsistent page presentation | Shared and module views | Unified layout, spacing, colors, and typography | Isabella Cadavid Posada | Implemented |
| 2 | Unclear current section | Navigation | Consistent active navigation states | Isabella Cadavid Posada | Implemented |
| 3 | Inconsistent form structure | Authentication, admin, and customer forms | Standardized labels, controls, actions, and error presentation | Isabella Cadavid Posada | Implemented; final checks pending |
| 4 | Difficult recovery after invalid input | Forms | Retain non-sensitive values and show field errors | Isabella Cadavid Posada | Implemented; final checks pending |
| 5 | Inconsistent vehicle image presentation | Vehicle views | Shared CarImage component | Isabella Cadavid Posada / Backend developer | Implemented |
| 6 | Limited language coverage | Interface | Added French, Portuguese, and Italian alongside Spanish and English | Isabella Cadavid Posada | Implemented; final translation review pending |
| 7 | Difficult manual coordinate input | Pickup route interface | Accept an origin address or browser geolocation; use branch address and city for the destination | Isabella Cadavid Posada / Integrations developer | Implemented; live integration review pending |

### Follow-up and Closure

Usability findings must be tracked in GitHub with an owner, correction, verification result, and issue / PR reference.

Findings are closed after checking the affected navigation, forms, language behavior, and desktop / mobile presentation in the deployed application.

**Issue / PR references and final GCP verification:** Pending.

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

Spanish is the default language. French, Portuguese, and Italian extend the existing Spanish / English interface.

Other locale entries present in configuration are outside this five-language delivery claim and require a separate completeness review.

### Selection and Persistence

| Component | File |
|---|---|
| Shared language selector | `resources/views/components/navigation/language-selector.blade.php` |
| Language change controller | `app/Http/Controllers/User/LocaleController.php` |
| Locale middleware | `app/Http/Middleware/SetLocale.php` |
| Supported locale configuration | `config/localization.php` |

The selected language is checked against configuration, stored in the session, and applied by SetLocale on subsequent web requests.

Selection persists while the session remains available.

### Translation Approach

The affected interfaces use Laravel translation helpers such as `__()` and `@lang`.

Module language files contain navigation labels, headings, form labels, instructions, actions, and status messages. Integration text uses `integrations.php` and `pickup.php`.

A translation key must match its file. For example:

```php
__('integrations.open_maps')
```

This expression reads `open_maps` from `integrations.php`.

User-entered names, addresses, vehicle data, and other stored content are not automatically translated.

### Verification

Verify:

- Spanish as the default language.
- All five language selections.
- Persistence after navigation.
- Translated form error messages.
- Absence of unresolved translation keys on affected screens.
- Consistent translated navigation and actions.

**Final deployed language verification:** Pending.

### Language Evidence

<p align="center">
  <img width="900" alt="Safety Rental language selector and translated interface" src="
<img width="1600" height="849" alt="image" src="https://github.com/user-attachments/assets/fac62e83-3086-4c7f-a1f3-3c3dca35f71b" />
" />
</p>

## 7. Unit Tests

The reviewed snapshot contains four unit test classes with 14 test methods.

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

Run a specific class:

```bash
php artisan test --filter=ReservationCostTest
```

### Results

<img width="1122" height="392" alt="image" src="https://github.com/user-attachments/assets/1d1088cf-4ebc-4288-b018-4662ee27b50d" />

PASS Tests\Unit (10 tests passed, 0 failed)
- CarDeactivationTest: 4 passed
- ReservationCostTest: 3 passed
- ReservationOverlapTest: 3 passed

### Unit Test Evidence

<p align="center">
  <img width="900" alt="Safety Rental unit test execution evidence" src="https://github.com/user-attachments/assets/1bd22551-e1c2-4d93-9f7f-1ab70fa47ef5" />
</p>

## 8. Own Web Service — JSON

**Provider:** Safety Rental.  
**Consumer:** Following team — number and project name pending confirmation.

### Endpoint

The latest main-branch review identified:

```http
GET /api/cars
```

**Local development:** `http://127.0.0.1:8000/api/cars`  
**Public deployment:** `[PENDING PUBLIC GCP BASE URL]/api/cars`

The consuming team must use the public deployment URL.

The previous endpoint label, `/api/vehiculos`, must be replaced in any outdated diagram, screenshot description, or README section.

### Implementation

| Component | File |
|---|---|
| API route | `routes/api.php` |
| API controller | `app/Http/Controllers/Api/VehicleApiController.php` |
| Resource | `app/Http/Resources/VehicleResource.php` |
| Availability logic | `app/Models/Car.php` |
| CORS configuration | `config/cors.php` |
| Public detail route | `routes/integrations.php` |
| Detail controller | `app/Http/Controllers/User/VehicleController.php` |
| Detail view | `resources/views/user/vehicle/show.blade.php` |

### Documented Response Fields

The following contract comes from the attached delivery draft. Its exact field names must be reconciled with the final `VehicleResource` before publishing the API documentation.

| Field | Type | Description |
|---|---|---|
| `data` | array | Available vehicles |
| `data[].id` | integer | Vehicle ID |
| `data[].make` | string / null | Vehicle make |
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

This example illustrates the documented contract. The host must be replaced with the deployed host.

```json
{
  "data": [
    {
      "id": 1,
      "make": "Toyota",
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
      "detail_url": "https://YOUR_GCP_HOST/vehicles/1"
    }
  ],
  "availability_basis": "today"
}
```

### Availability and Errors

The documented availability logic uses:

```php
Car::availableForPublicFeed()
```

Availability refers to today rather than arbitrary future booking dates.

When no vehicles match, the documented response is:

```json
{
  "data": [],
  "availability_basis": "today"
}
```

Consumers should check the HTTP status before processing the response.

The final production configuration must disable debug output.

### Pending Acceptance

- Confirm the response contract against the final resource.
- Publish and test the public endpoint.
- Verify that `detail_url` values use the deployed host.
- Document the final URL, fields, and example response in README.
- Record the architect’s confirmation that the following team can consume the service.

### API Evidence

<p align="center">
  <img width="900" alt="Safety Rental public vehicle API response evidence" src="https://github.com/user-attachments/assets/f15c1aed-b278-4041-8509-181507817d4b" />
</p>

## 9. Consumption of the Preceding Team’s Service

**Provider:** Partner team — final team number and project name pending reconciliation.  
**Endpoint:** Pending confirmation with the architect.  
**Application route:** `/partners`.

The draft identified Team 05, while the architecture discussion used Team 03. The final delivery must use the confirmed provider consistently.

### Implementation

| Component | File |
|---|---|
| HTTP client | `app/Http/Clients/PartnerApiClient.php` |
| Controller | `app/Http/Controllers/User/PartnerController.php` |
| Route | `routes/integrations.php`, loaded by `routes/web.php` |
| View | `resources/views/user/partner/index.blade.php` |
| Configuration | `config/integrations.php` |
| Messages | `lang/{locale}/integrations.php` |

### Configuration

```dotenv
PARTNER_API_URL=
PARTNER_API_ITEMS_PATH=data
```

For a response shaped as:

```json
{
  "data": []
}
```

The item path is:

```dotenv
PARTNER_API_ITEMS_PATH=data
```

If the provider returns a list directly at the JSON root, the path is empty.

The actual configuration must follow the confirmed provider contract.

### Behavior

PartnerController calls PartnerApiClient, which sends a GET request accepting JSON.

The client extracts the configured list, validates its structure, and returns items or an error identifier. The Blade view displays the returned fields or a translated status message.

The documented implementation does not use a local JSON fallback.

**Documented connection timeout:** 3 seconds.  
**Documented total timeout:** 8 seconds.

### Error Handling

| Failure | Result |
|---|---|
| Missing / invalid URL | `unconfigured` |
| Unsuccessful HTTP response | `unavailable` |
| Unexpected response structure | `invalid_response` |
| Empty list | `empty` |
| Timeout / connection failure | `connection` |

### Pending Acceptance

- Confirm the provider team and project name.
- Obtain the provider URL and JSON contract.
- Configure the runtime environment.
- Confirm real consumption locally.
- Confirm real consumption from GCP.
- Update the diagram and README with the final provider identification.

### Partner Integration Evidence

<p align="center">
  <img width="900" alt="Safety Rental partner service integration evidence" src="https://github.com/user-attachments/assets/6e39e231-9d6c-4606-b702-5b1f616b475e" />
</p>

## 10. Third-Party Service Consumption

**Service:** Google Maps Routes API.  
**Provider:** Google.  
**Purpose:** Calculate driving distance, estimated travel time, and navigation instructions to the pickup branch.  
**Application route:** `/catalog/{id}/pickup-route`.

### Implementation

| Component | File |
|---|---|
| HTTP client | `app/Http/Clients/GoogleMapsRoutesClient.php` |
| Controller | `app/Http/Controllers/User/PickupRouteController.php` |
| Validation | `app/Http/Requests/User/CalculatePickupRouteRequest.php` |
| Routes | `routes/integrations.php` |
| View | `resources/views/user/pickupRoute/index.blade.php` |
| Browser behavior | `public/js/user/pickup-route.js` |
| Styles | `public/css/integrations.css` |
| Configuration | `config/integrations.php` |
| Messages | `lang/{locale}/pickup.php`, `lang/{locale}/integrations.php` |

### Configuration

```dotenv
GOOGLE_MAPS_API_KEY=
```

The key is read by backend configuration and sent in the `X-Goog-Api-Key` header.

The documented provider endpoint is:

```http
POST https://routes.googleapis.com/directions/v2:computeRoutes
```

The key must remain in private runtime configuration.

Add the empty variable name to `.env.example` if it is not already present.

### Request Flow

1. The customer opens the pickup route interface.
2. The customer enters an origin address or grants browser geolocation permission.
3. FormRequest validates the submitted input.
4. The controller retrieves the pickup branch information.
5. GoogleMapsRoutesClient sends the route request.
6. The application processes the returned distance, duration, and instructions.
7. The view presents the result or a translated error message.

The destination uses the branch address, city, and Colombia. Manual branch coordinate entry is not required by the documented client.

### Route Parameters

The documented requests use:

- `DRIVE`
- `TRAFFIC_AWARE`
- `METRIC`
- The active interface language, with `pt` mapped to `pt-BR`

Returned distance becomes kilometers. Returned duration becomes estimated minutes.

**Documented connection timeout:** 3 seconds.  
**Documented total timeout:** 10 seconds.

### Error Handling

The interface presents translated messages for:

- Missing configuration.
- Invalid origin.
- Missing destination.
- HTTP errors.
- Quota limits.
- Invalid or empty route data.
- Connection failures.

The reservation flow remains available when route calculation fails.

### Google Maps Link

The interface also opens:

```text
https://www.google.com/maps/dir/?api=1
```

The link includes origin, destination, and driving mode.

This browser link is separate from the Routes API call and does not expose the backend key. Google Maps may recalculate the route or travel time.

### Pending Verification

- Complete origin addresses.
- Geolocation permission and denial.
- Correct branch destinations.
- Comparison with the intended locations.
- Translated messages.
- Successful real requests from GCP.

Addresses should include their city to reduce ambiguous geocoding.

### Route Integration Evidence

<p align="center">
  <img width="900" alt="Safety Rental pickup route and Google Routes integration evidence" src="https://github.com/user-attachments/assets/608e6478-3da3-454b-9354-ec3be1e24236" />
</p>

## 11. Dependency Inversion

**Feature:** Administrator reservation reports in PDF and Excel.

### Structure

| Element | Name | Location |
|---|---|---|
| Contract | ReportGenerator | `app/Interfaces/ReportGenerator.php` |
| PDF implementation | PdfReportGenerator | `app/Utils/PdfReportGenerator.php` |
| Excel implementation | ExcelReportGenerator | `app/Utils/ExcelReportGenerator.php` |
| Binding | ReportServiceProvider | `app/Providers/ReportServiceProvider.php` |
| Consumer | Admin ReservationController | `app/Http/Controllers/Admin/ReservationController.php` |

The latest main-branch review places the report implementations in `app/Utils/` and their binding in `ReportServiceProvider`.

References to `app/Reports/` or a report binding in `AppServiceProvider` from the earlier draft must be updated.

### Explanation

The controller depends on the ReportGenerator interface.

The PDF and Excel generators implement the same contract. Laravel’s service container resolves the selected implementation through the registered provider.

This allows the controller to request report generation through the abstraction while each implementation handles its own output format.

### Responsibilities

| Component | Responsibility |
|---|---|
| ReportGenerator | Define the operation shared by report implementations |
| PdfReportGenerator | Generate the PDF report |
| ExcelReportGenerator | Generate the Excel report |
| ReportServiceProvider | Register the report dependency |
| Admin ReservationController | Obtain the report data and request generation |

### Report Generation

The attached draft documents this method contract:

```php
generate(Collection $reservations, array $metadata = []): Response
```

The exact signature and format-selection logic must match the final interface and provider.

PDF generation uses DomPDF locally. The Excel implementation generates an `.xlsx` workbook.

These are local report implementations rather than external API consumptions.

### Pending Verification

- Execute PDF export.
- Execute Excel export.
- Confirm that both downloaded files open correctly.
- Confirm that report filters are respected.
- Confirm provider registration in the final application configuration.
- Ensure that documentation and diagrams use the final file paths.

### Dependency Inversion Evidence

<p align="center">
  <img width="900" alt="Safety Rental report generation and dependency inversion evidence" src="https://github.com/user-attachments/assets/e21f58ea-0031-45b6-82cb-02f60a994a05" />
</p>

## 12. Docker Deployment on GCP and Continuous Deployment
 
**Application URL:** http://safetyrental.duckdns.org

**VM external IP:** 136.80.171.31 *(confirm it is still the current IP before delivery)*

**Optional domain:** `safetyrental.duckdns.org` (free DuckDNS subdomain, pointing to the GCP VM). HTTPS is not configured; the application is served over HTTP.

**Docker Hub image:** `iocampos1/safetyrental`
 
### Status
 
The application is deployed with Docker on a Google Cloud Compute Engine VM and is reachable through the domain above. The image is built and published by GitHub Actions, and the VM runs three containers: the Laravel application, a MySQL database, and Watchtower for automatic updates. Items not yet verified are marked *Pending* in the acceptance table (section 12.7).
 
### 12.1 Architecture of the Deployment
 
| Component | Where it runs | Purpose |
|---|---|---|
| GitHub Actions | GitHub | Builds the image and publishes it to Docker Hub |
| Docker Hub | Cloud | Stores `iocampos1/safetyrental:latest` and one tag per commit SHA |
| `safetyrental` | GCP VM (Docker) | Laravel application served by Apache on port 80 |
| `safety-mysql` | GCP VM (Docker) | MySQL 8.0 database, persistent volume `safety_mysql_data` |
| `watchtower` | GCP VM (Docker) | Detects new images and recreates the labeled application container |
| DuckDNS | Cloud | Free domain name that points to the VM external IP |
 
The application and the database share a user-defined Docker network (`safety-net`), so the application reaches the database through the host name `safety-mysql`. The database port is not published to the internet.
 
### 12.2 Target Flow
 
1. Push or merge approved changes to `main`.
2. GitHub Actions builds the application image and publishes it to Docker Hub.
3. Docker Hub stores `iocampos1/safetyrental:latest`.
4. Watchtower on the GCP VM detects the new image (it polls every 60 seconds).
5. Watchtower recreates the `safetyrental` container using the same runtime configuration (network, mounted environment file, port mapping).
6. The application keeps connecting to the same MySQL container and its persistent volume.
### 12.3 GitHub Actions Workflow
 
File: `.github/workflows/docker-image.yml`
 
| Trigger | Action |
|---|---|
| Pull request to `main` | Builds the image to validate it; it does not log in to Docker Hub or publish |
| Push / merge to `main` | Builds the image, logs in to Docker Hub, and publishes both tags (`latest` and the commit SHA) |
 
Steps: Checkout, Create `.env` from GitHub secrets (build time only), Docker login (push only), Build image, Push image (push only).
 
The `.env` created during the build exists only inside the temporary GitHub runner and is excluded from the image. The image contains no credentials; the runtime configuration lives on the VM.
 
### 12.4 Credentials and Runtime Configuration
 
| Location | Names / purpose |
|---|---|
| GitHub Actions secrets | `DOCKERHUB_USER`, `DOCKERHUB_TOKEN1`, `APP_URL`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `GOOGLE_MAPS_API_KEY` |
| Private `.env` on the VM | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `SESSION_DRIVER`, `QUEUE_CONNECTION`, `CACHE_STORE`, `GOOGLE_MAPS_API_KEY`, `PARTNER_API_URL`, `PARTNER_API_ITEMS_PATH` |
 
The `.env` file is stored on the VM (outside the image and outside the repository) and mounted into the application container. Only the names of the variables are documented here; their values are never committed.
 
### 12.5 VM Commands
 
Network and database (run once; the password is a placeholder):
 
```bash
docker network create safety-net
 
docker run -d --name safety-mysql --network safety-net \
  --restart unless-stopped \
  -e MYSQL_ROOT_PASSWORD=<DB_PASSWORD> \
  -e MYSQL_DATABASE=safety_rental \
  -v safety_mysql_data:/var/lib/mysql \
  mysql:8.0
```
 
Application:
 
```bash
docker run -d --name safetyrental \
  --network safety-net \
  --restart unless-stopped \
  -p 80:80 \
  -v ~/safetyrental.env:/var/www/html/.env \
  --label com.centurylinklabs.watchtower.enable=true \
  iocampos1/safetyrental:latest
```
 
Database tables (run after the first deployment and after any new migration; Watchtower does not run migrations):
 
```bash
docker exec -it safetyrental php artisan migrate --force
docker exec -it safetyrental php artisan db:seed --force
```
 
Watchtower (maintained fork of the archived `containrrr/watchtower`; it only updates containers carrying the `watchtower.enable` label, so the database is never touched):
 
```bash
docker run -d --name watchtower \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e WATCHTOWER_LABEL_ENABLE=true \
  -e WATCHTOWER_CLEANUP=true \
  -e WATCHTOWER_POLL_INTERVAL=60 \
  nickfedor/watchtower
```
 
### 12.6 Persistence, Database, and Domain
 
- **Database persistence:** MySQL data is stored in the Docker volume `safety_mysql_data`, so it survives container updates and VM restarts.
- **Migrations:** executed manually with `php artisan migrate --force` after each deployment that adds tables.
- **Domain:** DuckDNS subdomain `safetyrental.duckdns.org`. A cron job on the VM refreshes the IP record every 5 minutes, so the domain keeps working if the VM external IP changes.
### 12.7 Deployment Acceptance
 
| Evidence | Status |
|---|---|
| Successful GitHub Actions build and publication | Done |
| Published / updated Docker Hub image | Done |
| GCP application URL | Done |
| Containers running on the VM (`safety-mysql`, `safetyrental`, `watchtower`) | Done |
| Working database after deployment (migrations executed) | Done |
| Watchtower update log | Done |
| New application version visible after an image update | Done |
| External integrations after update (Google Maps, partner API) | Done  |

 
### 12.8 Known Limitations
 
- The application is served over HTTP only.
- The database runs inside the same VM as the application; if the VM is deleted, its data is lost unless a backup was exported.
- Watchtower updates the application image but does not run database migrations.

## 13. Additional Improvements

| Improvement | Description | Responsible | Status |
|---|---|---|---|
| Shared vehicle image component | Centralized image presentation through CarImage and ImageUrlResolver | Usability / Backend | Implemented |
| Five-language delivery | Spanish, English, French, Portuguese, and Italian interface coverage | Isabella Cadavid Posada | Implemented; final review pending |
| PDF and Excel reports | ReportGenerator abstraction with two implementations | Wendy Vanessa Atehortúa | Implemented; export validation pending |
| Pickup route usability | Address input / browser geolocation and Google Maps links | Usability / Integrations | Implemented; real route checks pending |
| Factories and seeders | Domain development / test data | Backend | Present |
| Pagination | Final implementation requires confirmation | Backend | Not claimed as complete |
| File upload | Completed upload flow requires confirmation | Backend | Not claimed as complete |
| Separate side menu | Not confirmed in the reviewed implementation | Usability | Optional / pending |
| Home banner / carousel | Final behavior and deployed assets require review | Usability | Pending verification |

## 14. Outstanding Delivery Items

- Insert and approve the final class diagram and architecture diagram.
- Replace the diagram image placeholders with their final GitHub image URLs.
- Insert one representative language image.
- Add relevant issue / PR / commit links.
- Reconcile Deliverable 1 corrections with the instructor’s official feedback.
- Confirm that the final branch includes the intended code corrections and removes unused code.
- Run the unit tests and record their actual results.
- Verify PDF / Excel exports and final form / navigation behavior.
- Review the five documented interface languages on the deployed application.
- Confirm the partner team identification, endpoint, and JSON contract.
- Validate real partner service consumption.
- Publish the vehicle API at the final documented endpoint.
- Confirm consumption by the following team through the architect.
- Reconcile the documented JSON fields with the final VehicleResource.
- Update README and `.env.example` with final endpoint / configuration documentation.
- Confirm Google Routes configuration, destination accuracy, and successful GCP requests.
- Confirm the report implementation paths and ReportServiceProvider registration.
- Implement / confirm the Dockerfile, workflow, image publication, GCP runtime, and automatic updates.
- Update outdated `/api/vehiculos` and `/aliados` references to the final routes.

## 15. Laravel Implementation

| Resource | Reference |
|---|---|
| Repository | [Safety Rental](https://github.com/IsabellaCada2506/safety-rental) |
| GitHub Wiki | [Safety Rental Wiki](https://github.com/IsabellaCada2506/safety-rental/wiki) |
| GitHub Project | [Safety Rental Project](https://github.com/users/IsabellaCada2506/projects/1) |
| GCP application | [Safety Rental] (http://safetyrental.duckdns.org/) |
| Docker Hub target | `iocampos1/safetyrental` — publication / accessibility pending confirmation |
