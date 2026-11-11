# Deliverable No. 2

**Project:** Safety Rental  
**Repository:** [Safety Rental](https://github.com/IsabellaCada2506/safety-rental)

This document describes the implementation reviewed in ZIP 3 and identifies outstanding delivery checks. **Implemented** means the code is present; it does not mean deployment or live integration has been independently verified. **Pending** means implementation, confirmation, execution results, or delivery evidence is still required.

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
| 4 | Group administrator routes under shared middleware | Pending confirmation in the final branch; the reviewed ZIP repeats middleware declarations | Backend developer / Main Architect | Pending PR / commit link |
| 5 | Generalize vehicle image rendering through a shared component | CarImage component and ImageUrlResolver are present | Isabella Cadavid Posada / Backend developer | Pending PR / commit link |
| 6 | Review use of user ID getters and centralized reservation code generation | Pending final branch review | Backend developer | Pending PR / commit link |
| 7 | Remove or integrate unused utilities | Pending: ReservationCodeGenerator, ReservationPricingUtil, and LocationReferenceChecker have no active application callers in the reviewed ZIP | Backend developer | Pending PR / commit link |
| 8 | Update diagrams to reflect actual files and external communication | Diagram preparation in progress; final insertion and approval pending | Backend developer / Integrations developer | Diagram spaces below |

**Original instructor correction list:** Pending reconciliation with the official feedback. This table is not a substitute for that source.

## 3. Updated Class Diagram

**Diagram:** 
<p align="center">
  <img width="900" alt="Class Diagram" src=" 
<img width="3426" height="2292" alt="image" src="<img width="1432" height="1154" alt="image" src="https://github.com/user-attachments/assets/9af11254-c641-44c6-8816-3f675fed1a2f" />" />
" />
</p>
 
**Editable diagram link:** (https://drive.google.com/file/d/1UHXvidZjD7_D1TsfUVZEVOplUDiggSuX/view?usp=sharing)

### Class Diagram Description

Safety Rental uses Eloquent domain models, MVC controllers, FormRequest validation, authorization policies, HTTP clients, reusable view components, and report generators selected through an interface.

### Models

| Class | Location | Responsibility |
|---|---|---|
| User | `app/Models/User.php` | Authentication identity, user information, and user reservations |
| Car | `app/Models/Car.php` | Rental vehicle, category, branch, reservations, and public feed availability |
| Category | `app/Models/Category.php` | Vehicle classification, make, model, and type |
| Location | `app/Models/Location.php` | Branch name, address, city, contact information, and related vehicles / reservations |
| Reservation | `app/Models/Reservation.php` | Reservation dates, state, code, customer, vehicle, branch, and payment relationships |
| Payment | `app/Models/Payment.php` | Simulated payment records associated with reservations |

### Controllers

| Directory | Classes |
|---|---|
| `app/Http/Controllers/User/` | CatalogController, HomeController, LocaleController, LocationController, PartnerController, PaymentController, PickupRouteController, ProfileController, ReceiptController, ReservationController, VehicleController, WelcomeController |
| `app/Http/Controllers/Admin/` | CarController, CarRankingController, CategoryController, DashboardController, LocationController, MetricsController, PaymentController, ReservationController, UserController |
| `app/Http/Controllers/Authentication/` | ForgotPasswordController, LoginController, RegisterController, ResetPasswordController, VerificationController |
| `app/Http/Controllers/Api/` | VehicleApiController |

Controllers use FormRequest classes from `app/Http/Requests/Authentication/`, `Admin/`, and `User/` where those actions require validated input.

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

- `app/Reports/PdfReportGenerator.php` implements ReportGenerator.
- `app/Reports/ExcelReportGenerator.php` implements ReportGenerator.
- `app/Providers/AppServiceProvider.php` selects the implementation.

### Main Relationships

- User has many reservations; Reservation belongs to User.
- Category has many cars; Car belongs to Category.
- Location has many cars and reservations; Car and Reservation belong to Location.
- Car has many reservations; Reservation belongs to Car.
- Reservation exposes both a selected payment relationship and a payments collection; Payment belongs to Reservation. The diagram must reflect the existing `payment_id` and `reservation_id` schema accurately.
- Report generators implement ReportGenerator.
- Admin ReservationController depends on ReportGenerator rather than constructing a concrete report generator.
- Integration controllers use their corresponding HTTP clients.

### Updates Represented in Version 2

The updated diagram must include report dependency inversion, the public API controller and resource, both HTTP clients, their controllers and validation, policies, and shared image presentation. Unused utilities must not be represented as active dependencies.

## 4. Updated Architecture Diagram

**Diagram:** 
<p align="center">
  <img width="900" alt="Architecture Diagram" src=" 
<img width="3426" height="2292" alt="image" src="<img width="3426" height="2292" alt="image" src="https://github.com/user-attachments/assets/1957c099-7aee-401a-b022-ec3089d0a16c" />" />
" />
</p>

**Editable diagram link:** (https://drive.google.com/file/d/10NUUbFncAU_KhqrVaQDBg2PGXhZM_7w8/view?usp=sharing)

### Architecture Description

Safety Rental is a Laravel application using MVC, Blade views, Eloquent persistence, FormRequest validation, policies, and server-side HTTP clients. The architecture distinguishes browser interaction, application execution, persistence, incoming API requests, and outgoing API consumption.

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
| Reports / bindings | `app/Interfaces/`, `app/Reports/`, `app/Providers/` | Select PDF or Excel report implementations |
| Static assets | `public/css/`, `public/js/`, `public/images/` | Serve browser assets from the server |
| Translation | `lang/{locale}/`, `config/localization.php` | Resolve interface language and translated text |
| Database setup | `database/migrations/`, `database/seeders/`, `database/factories/` | Manage schema and development / test data |

The browser downloads static assets; the project's `public/` folder remains on the server.

### Persistence

Eloquent models use the configured relational database connection. The project targets MySQL / MariaDB. Migrations define the schema and later changes; seeders and factories provide initial or test data.

The final deployment database host and any Cloud SQL setup remain to be confirmed. They are not treated as verified deployment facts.

### Incoming Communication

| External consumer | Endpoint | Format | Status |
|---|---|---|---|
| Following team's application | `GET /api/vehiculos` | JSON | Endpoint implemented; public deployment and consumer confirmation pending |

### Outgoing Communication

| Service | Provider | Purpose | Application route |
|---|---|---|---|
| Partner API | Team 05 | Display complementary partner information | `/aliados` |
| Google Routes API | Google | Calculate driving distance, duration, and instructions | `/catalog/{id}/pickup-route` |
| Google Maps website / app | Google | Open directions through a browser link | Pickup route and relevant location / reservation links |

Google Maps links are separate from the server-side Routes API call. Simulated application payments do not represent an external payment gateway integration.

### Relationships Between Layers

1. The browser sends an HTTP request to the application.
2. Laravel matches a route and applies the middleware required by that route.
3. FormRequest validation runs for actions that declare a FormRequest.
4. The controller uses models, policies, HTTP clients, or report interfaces as needed.
5. Blade renders HTML, or the controller returns JSON, a redirect, or a download.
6. Eloquent communicates with the database through its configured driver; database traffic is not HTTP.
7. HTTP clients send outbound requests to the partner API and Google Routes.

The public vehicle API does not require the customer authentication middleware used by the route planner.

### Deployment Architecture

Target flow, pending operational verification:

`GitHub → GitHub Actions → Docker Hub → Watchtower → application container on a GCP VM → configured database`

The diagram must include a legend for actors, files, folders, layers, databases, external systems, communication, dependencies, HTTP requests / responses, and model relationships.

## 5. Usability

**Usability Architect:** Isabella Cadavid Posada  
**GitHub Project:** https://github.com/users/IsabellaCada2506/projects/1  
**User stories:** US-19, US-20, US-21, and US-22.

### Scope and Implementation

Usability work standardizes the shared layout, navigation, visual presentation, form structure, validation feedback, non-sensitive input retention, and language selection across the affected customer and administrator screens.

The interface follows Safety Rental's blue visual identity, with a dark blue header and footer, consistent typography, spacing, cards, tables, buttons, and active navigation states.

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

Usability findings must be tracked in GitHub with an owner, correction, verification result, and issue / PR reference. Close findings after checking the affected navigation, forms, language behavior, and desktop / mobile presentation in the deployed application.

**Issue / PR references and final GCP verification:** Pending.

<img width="685" height="626" alt="image" src="https://github.com/user-attachments/assets/da276705-aadf-4773-acdd-243175a0f206" />

<img width="1412" height="845" alt="image" src="https://github.com/user-attachments/assets/6ef84312-434d-4b74-9664-77beb7faaedd" />

<img width="769" height="499" alt="image" src="https://github.com/user-attachments/assets/766a8720-e7d0-4f8a-bb3f-b41fefc114f9" />

<img width="582" height="620" alt="image" src="https://github.com/user-attachments/assets/a25967bc-b43d-4a3c-a894-9cabfbe8d727" />

<img width="1344" height="835" alt="image" src="https://github.com/user-attachments/assets/3bff024a-3928-4909-bd33-78cca8aebbac" />

<img width="674" height="491" alt="image" src="https://github.com/user-attachments/assets/73e51482-22a5-4c4a-82ab-715e87cfa053" />

<img width="190" height="593" alt="image" src="https://github.com/user-attachments/assets/605ce891-78b8-4eeb-ba6a-a433a5ab41b2" />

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

Spanish is the default language. French, Portuguese, and Italian extend the existing Spanish / English interface. Other locale entries present in configuration are outside this five-language delivery claim and require a separate completeness review.

### Selection and Persistence

| Component | File |
|---|---|
| Shared language selector | `resources/views/components/navigation/language-selector.blade.php` |
| Language change controller | `app/Http/Controllers/User/LocaleController.php` |
| Locale middleware | `app/Http/Middleware/SetLocale.php` |
| Supported locale configuration | `config/localization.php` |

The selected language is checked against configuration, stored in the session, and applied by SetLocale on subsequent web requests. Selection persists while the session remains available.

### Translation Approach

The affected interfaces use Laravel translation helpers such as `__()` and `@lang`. Module language files contain navigation labels, headings, form labels, instructions, actions, and status messages. Integration text uses `integrations.php` and `pickup.php`.

A translation key must match its file: `__('integrations.open_maps')` reads `open_maps` from `integrations.php`. User-entered names, addresses, vehicle data, and other stored content are not automatically translated.

### Verification

Verify the default language, all five selections, persistence after navigation, form error messages, and the absence of unresolved translation keys on affected screens. A complete final scan is still required before claiming that every interface string has been translated.

**Final deployed language verification:** Pending.

<img width="1337" height="842" alt="image" src="https://github.com/user-attachments/assets/b6fa3a0c-23d8-46bb-85fa-91aac64eb110" />

<img width="1328" height="834" alt="image" src="https://github.com/user-attachments/assets/5ba70ada-f975-44e6-a606-7f4518fdc1dc" />

<img width="1352" height="843" alt="image" src="https://github.com/user-attachments/assets/7a3a68e3-0b27-4d5c-8125-205859e1583c" />

<img width="1322" height="841" alt="image" src="https://github.com/user-attachments/assets/7730f4c1-5ccb-453a-a0f8-458f2eddb010" />

<img width="1348" height="847" alt="image" src="https://github.com/user-attachments/assets/d2abd935-bf45-4059-a291-b4ba6b96b05a" />

<img width="1370" height="845" alt="image" src="https://github.com/user-attachments/assets/ea71e171-80b4-4dd2-b516-906741cc8080" />

<img width="1327" height="848" alt="image" src="https://github.com/user-attachments/assets/207ea18e-1dca-4662-af9e-28b087f57eb6" />

## 7. Unit Tests

The reviewed ZIP contains four unit test classes with 14 test methods.

| Test class | File | Cases | Coverage |
|---|---|---:|---|
| CarDeactivationTest | `tests/Unit/CarDeactivationTest.php` | 4 | Blocking future reservations and permitted deactivation scenarios |
| ReservationCostTest | `tests/Unit/ReservationCostTest.php` | 3 | Single-day, multiple-day, and minimum one-day cost |
| ReservationOverlapTest | `tests/Unit/ReservationOverlapTest.php` | 3 | Overlapping dates, non-overlapping dates, and empty collections |
| ReservationStateTest | `tests/Unit/ReservationStateTest.php` | 4 | Initial state, cancellation eligibility, and state changes |

Run from the project root:

```bash
php artisan test
php artisan test --testsuite=Unit
```

For a specific class:

```bash
php artisan test --filter=ReservationCostTest
```

**Actual execution summary:** [PENDING: paste the terminal result, including passed / failed tests.]

The files' presence does not establish a successful execution. These tests do not confirm real external API consumption or GCP operation.

<img width="722" height="607" alt="image" src="https://github.com/user-attachments/assets/1bd22551-e1c2-4d93-9f7f-1ab70fa47ef5" />

## 8. Own Web Service (JSON)

**Provider:** Safety Rental.  
**Consumer:** Following team — number and project name pending confirmation.

### Endpoint

```http
GET /api/vehiculos
```

Local development: `http://127.0.0.1:8000/api/vehiculos`  
Public deployment: `[PENDING PUBLIC GCP BASE URL]/api/vehiculos`

The consuming team must use the public deployment URL, not localhost.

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

### Fields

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

The host below is illustrative and must be replaced with the deployed host.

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

The controller uses `Car::availableForPublicFeed()`. Availability refers to today, not arbitrary future booking dates. When no vehicles match, the response is:

```json
{"data": [], "availability_basis": "today"}
```

Unexpected errors use Laravel exception handling; the reviewed controller does not define a custom JSON error envelope. Consumers should check HTTP status. Production must disable debug output.

### Pending Acceptance

Publish and test the public endpoint, verify public `detail_url` values, document the final URL / fields / sample in README, and record the architect's confirmation that the following team can consume it.

<img width="943" height="235" alt="image" src="https://github.com/user-attachments/assets/f15c1aed-b278-4041-8509-181507817d4b" />

## 9. Consumption of the Preceding Team's Service

**Provider:** Team 05 — project name pending.  
**Endpoint:** Pending confirmation with the architect.  
**Application route:** `/aliados`.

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

For a response shaped as `{"data": [...]}`, the item path is `data`. If the provider returns a list directly at the JSON root, the path is empty. The actual value must follow the confirmed provider contract.

### Behavior

PartnerController calls PartnerApiClient, which sends a real GET request accepting JSON. It extracts the configured list, validates its structure, and returns items or an error identifier. The Blade view displays actual fields or a translated status message. There is no local JSON fallback.

Connection timeout is 3 seconds; total timeout is 8 seconds.

| Failure | Result |
|---|---|
| Missing / invalid URL | `unconfigured` |
| Unsuccessful HTTP response | `unavailable` |
| Unexpected response structure | `invalid_response` |
| Empty list | `empty` |
| Timeout / connection failure | `connection` |

**Pending:** Obtain the provider URL and JSON contract, configure the environment, and confirm real consumption locally and from GCP.

<img width="1340" height="852" alt="image" src="https://github.com/user-attachments/assets/6e39e231-9d6c-4606-b702-5b1f616b475e" />

## 10. Third-Party Service Consumption

**Service:** Google Maps Routes API.  
**Provider:** Google.  
**Purpose:** Calculate driving distance, estimated travel time, and navigation instructions to the pickup branch.  
**Application route:** `/catalog/{id}/pickup-route`.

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

### Configuration and Request

```dotenv
GOOGLE_MAPS_API_KEY=
```

The key is read by backend configuration and sent in the `X-Goog-Api-Key` header. The provider URL is defined in the reviewed client:

```http
POST https://routes.googleapis.com/directions/v2:computeRoutes
```

The private key must not be committed or exposed in Blade, JavaScript, or Maps links. Add the empty variable name to `.env.example` if it is not already present.

The customer enters an origin address or grants browser geolocation permission. The destination uses the branch address, city, and Colombia. Manual branch coordinate entry is not required by the current client.

Requests use `DRIVE`, `TRAFFIC_AWARE`, `METRIC`, and the active language (`pt` maps to `pt-BR`). Returned distance becomes kilometers; duration becomes estimated minutes. Connection timeout is 3 seconds and total timeout is 10 seconds.

### Errors

Missing configuration, invalid origin, missing destination, HTTP errors, quota limits, invalid / empty route data, and connection failures produce translated messages. The reservation flow remains available when route calculation fails.

### Google Maps Link

The interface also opens `https://www.google.com/maps/dir/?api=1` with origin, destination, and driving mode. This browser link is separate from the Routes API call and does not expose the backend key. Google Maps may recalculate the route or travel time.

**Pending verification:** Complete origin addresses, geolocation permission / denial, correct branch destinations, comparison with intended locations, translated messages, and successful real requests from GCP. Addresses must include their city to reduce ambiguous geocoding.

<img width="742" height="591" alt="image" src="https://github.com/user-attachments/assets/608e6478-3da3-454b-9354-ec3be1e24236" />

## 11. Dependency Inversion

**Feature:** Administrator reservation reports in PDF and Excel.

| Element | Name | Location |
|---|---|---|
| Contract | ReportGenerator | `app/Interfaces/ReportGenerator.php` |
| PDF implementation | PdfReportGenerator | `app/Reports/PdfReportGenerator.php` |
| Excel implementation | ExcelReportGenerator | `app/Reports/ExcelReportGenerator.php` |
| Binding | AppServiceProvider | `app/Providers/AppServiceProvider.php` |
| Consumer | Admin ReservationController | `app/Http/Controllers/Admin/ReservationController.php` |

The controller receives ReportGenerator through constructor injection. Both concrete classes implement `generate(Collection $reservations, array $metadata = []): Response` using the response contract declared by the interface.

The provider selects Excel when the `format` query value is `excel` or `xlsx`; otherwise it selects PDF, including when the parameter is absent.

The implemented binding is:

```php
$this->app->bind(ReportGenerator::class, function (Application $app): ReportGenerator {
    $format = strtolower((string) request()->query('format', 'pdf'));

    if ($format === 'excel' || $format === 'xlsx') {
        return $app->make(ExcelReportGenerator::class);
    }

    return $app->make(PdfReportGenerator::class);
});
```

PDF generation uses DomPDF locally. The Excel implementation generates an `.xlsx` workbook. These are local report implementations, not external API consumptions.

**Pending verification:** Execute both exports and confirm the downloaded files open correctly and respect the report filters.

<img width="1222" height="856" alt="image" src="https://github.com/user-attachments/assets/e21f58ea-0031-45b6-82cb-02f60a994a05" />

## 12. Docker Deployment on GCP and Continuous Deployment

**Application URL / IP:** [PENDING]  
**Optional domain:** [PENDING / NOT CONFIGURED]  
**Target Docker Hub image:** `iocampos1/safetyrental`.

### Status

The reviewed ZIP does not contain the proposed `.github/workflows/docker-image.yml` or Dockerfile. This section records the target deployment plan; a functioning pipeline and GCP deployment are not claimed as completed.

### Target Flow

1. Push or merge approved changes to `main`.
2. GitHub Actions builds and publishes the application image.
3. Docker Hub stores `iocampos1/safetyrental:latest`.
4. Watchtower on the GCP VM detects the new image.
5. The application container is updated using the configured runtime environment and persistent storage.
6. The application connects to its configured database.

### Workflow to Implement / Confirm

**Proposed file:** `.github/workflows/docker-image.yml`.

- Pull requests to `main`: build validation without publication.
- Pushes / merges to `main`: build and publish the image.

### Credentials and Runtime Configuration

| Location | Names / purpose |
|---|---|
| GitHub Actions secrets | `DOCKERHUB_USER`, `DOCKERHUB_TOKEN1`, subject to the final workflow |
| Private runtime environment | `APP_KEY`, `APP_URL`, `APP_ENV`, `APP_DEBUG`, database connection variables, `GOOGLE_MAPS_API_KEY`, `PARTNER_API_URL`, `PARTNER_API_ITEMS_PATH` |

Database credentials and API keys belong in private runtime configuration. They must not be baked into the image or committed. If the final workflow needs additional secrets, document their names only.

### Proposed VM Commands

Run only after the image, network, runtime environment, and persistence requirements have been configured. The environment file below is a placeholder private file on the VM.

```bash
docker run -d --name safetyrental \
  -p 80:80 \
  --restart unless-stopped \
  --env-file /secure/path/safetyrental.env \
  iocampos1/safetyrental:latest
```

```bash
docker run -d --name watchtower \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --interval 60 safetyrental
```

The final setup must confirm persistent uploads / storage, database connectivity, migration execution, public HTTPS access, and the Watchtower version / Docker compatibility before acceptance.

### Deployment Acceptance

| Evidence | Status |
|---|---|
| Successful GitHub Actions build and publication | Pending |
| Published / updated Docker Hub image | Pending confirmation |
| GCP application URL | Pending |
| Watchtower update log | Pending |
| New application version visible after an image update | Pending |
| Working database, uploads, and external integrations after update | Pending |

## 13. Additional Improvements

| Improvement | Description | Responsible | Status |
|---|---|---|---|
| Shared vehicle image component | Centralized image presentation through CarImage and ImageUrlResolver | Usability / Backend | Implemented |
| Five-language delivery | Spanish, English, French, Portuguese, and Italian interface coverage | Isabella Cadavid Posada | Implemented; final review pending |
| PDF and Excel reports | ReportGenerator abstraction with two implementations | Wendy Vanessa Atehortúa | Implemented; export validation pending |
| Pickup route usability | Address input / browser geolocation and Google Maps links | Usability / Integrations | Implemented; real route checks pending |
| Factories and seeders | Domain development / test data | Backend | Present |
| Pagination | No implemented pagination confirmed in the reviewed controllers | Backend | Not claimed as complete |
| File upload | No completed upload flow confirmed by this review | Backend | Not claimed as complete |
| Separate side menu | Not confirmed in the reviewed implementation | Usability | Optional / pending |
| Home banner / carousel | Final behavior and deployed assets require review | Usability | Pending verification |

## 14. Outstanding Delivery Items

- Insert and approve the final class diagram and architecture diagram.
- Add the GitHub Project and relevant issue / PR / commit links.
- Reconcile Deliverable 1 corrections with the instructor's official feedback.
- Confirm the final branch includes the intended code corrections and removes unused code.
- Run the unit tests and record their actual results.
- Verify PDF / Excel exports and final form / navigation behavior.
- Review the five documented interface languages on the deployed application.
- Obtain the Team 05 endpoint / JSON contract and validate real consumption.
- Publish the vehicle API and confirm consumption by the following team through the architect.
- Update README and `.env.example` with the final endpoint / configuration documentation.
- Confirm Google Routes configuration, destination accuracy, restrictions, billing, and GCP requests.
- Implement / confirm the Dockerfile, workflow, image publication, GCP runtime, and automatic updates.

## 15. Laravel Implementation

| Resource | Reference |
|---|---|
| Repository | [Safety Rental](https://github.com/IsabellaCada2506/safety-rental) |
| GitHub Wiki | [Safety Rental Wiki](https://github.com/IsabellaCada2506/safety-rental/wiki) |
| GitHub Project | https://github.com/users/IsabellaCada2506/projects/1 |
| GCP application | [PENDING PUBLIC APPLICATION URL] |
| Docker Hub target | `iocampos1/safetyrental` — publication / accessibility pending confirmation |
| Class diagram | [PENDING FINAL LINK] |
| Architecture diagram | [PENDING FINAL LINK] |

This delivery documents the implemented code and preserves pending items explicitly rather than presenting unverified deployment or integration results as completed work.