# Programming Rules and Workflow

**Project:** Car Rental Platform

**Technology:** PHP and Laravel 13

**Nature:** Mandatory technical standard

> This document establishes the non-negotiable implementation rules by layer and the official collaboration workflow.

---

## 0. General Principles (apply to every layer)

- **No Service classes.** The use of Service classes (e.g. `ProductService`, `PaymentService`) is prohibited in this project.
- **Where reusable logic goes.** Business logic must not be duplicated across controllers, and it must not live in a Service class either. It must be placed in exactly one of these locations, whichever fits the case:
  1. As a method on the Eloquent Model the logic belongs to (preferred, when the logic concerns that entity's own data).
  2. As a plain Trait, when several models share the same behavior.
  3. As a plain Helper/Utility class with static methods, only when the logic does not belong to any single model (e.g. a pure calculation with no entity behind it).
  A controller method itself must only orchestrate: receive the (validated) request, call the Model/Trait/Helper, and return the response.
- **Minimize framework tooling.** Use Laravel's own tools as little as strictly necessary. When the framework offers more than one way to do the same thing, the team commits to exactly one approach for the whole project — never mix styles for the same kind of task.
- **Imports at the top.** Every `use` import statement must be grouped and placed at the top of the file (right after the header comment and the `namespace` line), never declared mid-file.
- **No global variables.** Global variables are prohibited, because a variable defined in one place and used in another makes its origin impossible to trace. If global-like state is genuinely required, create a dedicated class responsible for holding and exposing that state.
- **Instance naming.** Variables that hold an object instance must start with a lowercase letter and use `camelCase` (e.g. `$car = new Car();`, never `$Car`).
- **No constructor property promotion.** Declaring attributes directly inside a constructor's parameter list (e.g. `public function __construct(private string $name) {}`) is prohibited. Attributes must be declared explicitly as class properties and assigned inside the constructor's body.
- **Constructor placement.** The constructor must be declared immediately after the class's attribute declarations, before any other method.

```php
class Car
{
    private string $model;
    private string $plate;

    public function __construct(string $model, string $plate)
    {
        $this->model = $model;
        $this->plate = $plate;
    }

    public function getModel(): string
    {
        return $this->model;
    }
}
```

- **Private attributes.** All class attributes must be declared `private`, except where Eloquent itself requires a different visibility (`$fillable`, `$hidden`, `$guarded`, `casts()` — see Section 1.8).
- **`user`, never `customer`.** The user entity, and every variable, table, route, or controller referring to it, must always be named `user` (`User`, `users`, `$user`). Renaming it to `customer`, `client`, or any other synonym is prohibited anywhere in the project.
- **Open/Closed Principle.** Classes must be designed to be open for extension but closed for modification: prefer adding new code (subclasses, new methods) over editing code that already works and is in use elsewhere.
- **Explicit dependencies.** Every dependency a class needs must be explicit and visible, normally through constructor injection. A class must never silently reach for a global, a static call, or a hidden dependency it does not declare.
- **Descriptive variable naming.** A variable must be named after what it actually holds.
  - A variable holding a route must describe the route, e.g. `$cartRoute` for the route to the shopping cart — not `$route` or `$path`.
  - A variable holding a collection retrieved from a model must be named after that model, in plural. For example, `$baseDrones = BaseDrone::query()->get();` is correct; `$drones = BaseDrone::query()->get();` is not.
- **Session storage.** Only primitive values or arrays may be stored in the session. Storing objects in the session is prohibited.
- **Formatting.** Every method must be separated from the previous one by a blank line, and a blank line must separate a `return` statement from any code that follows it in the same block (see also the Style Guide, Section 1.3).
- **Comments policy.** All explanatory, inline, or block comments must be removed from the code, **except**:
  1. The mandatory header block (`Author`, `Date`, `Description`) required in Section 3 of this document.
  2. The PHPDoc header block of an Eloquent model documenting its database attributes and, when applicable, its relationships (Section 1.8).
- **Author accuracy.** The `Author` line(s) in a file's header must reflect only the people who actually wrote or modified that specific file. Do not list a contributor who did not work on that file, and do not remove a contributor who did.
- **Functional grouping naming.** Wherever the project separates code by functional group (Controllers, Requests, Views), there are exactly **three** groups: `Admin`, `User`, and `Authentication`. The name `Auth` must never be used on its own as a folder or namespace label — any existing `Auth` folder must be merged into `Authentication` so the naming stays consistent across the whole project.

---

## 1. Strict Layer Rules

### 1.1 Routes

- All web routes must be defined exclusively in `routes/web.php`.
- All console routes must be defined exclusively in `routes/console.php`.
- Route files may only connect a URL to a controller method.
- Validation, queries, object creation, session access, and business logic must not be placed in route files.
- Controllers must be imported using `use`, matching their location inside `Admin`, `User`, or `Authentication` (Section 1.2).
- Routes must use class references:

```php
[ProductController::class, 'index']
```

- Using controllers as strings is prohibited:

```php
'ProductController@index'
```

- **There is only one accepted way to build a route path:** define a variable for the base segment and concatenate the rest onto it. Writing a full path as a bare inline string is prohibited.
- Do not, however, create a separate variable for a sub-segment that is used only once (e.g. `create`). A one-time segment is concatenated directly as a string literal onto the base variable — it does not get its own variable.

```php
// Correct
$productPath = 'products';

Route::get($productPath, [ProductController::class, 'index'])->name('product.index');
Route::get($productPath.'/create', [ProductController::class, 'create'])->name('product.create');

// Incorrect: full path as a bare literal string
Route::get('products/create', [ProductController::class, 'create'])->name('product.create');

// Incorrect: a dedicated variable created for a segment used only once
$createPath = 'create';
```

- Route variables must be local to the `web.php` file, written in English, and use `camelCase`.
- Every route must have a name assigned through `name()`.
- The appropriate HTTP method must be used:

  - `GET`: retrieve or display information.
  - `POST`: store information.
  - `PUT` or `PATCH`: update information.
  - `DELETE`: delete information.

- Modifying data through `GET` routes is prohibited.
- Routes must remain compact, readable, and free of unnecessary blank lines.
- `routes/web.php` must begin with the mandatory header comment (Section 3) listing every author who has contributed to the routes file: Isabella Cadavid, Isabella Ocampo, Alejandro Correa, and Wendy Atehortua.
- Since controllers and views are organized into `Admin`, `User`, and `Authentication` folders, every route definition and `use` import must be updated to reference the controller's new namespaced location.

### 1.2 Controllers

- Controllers coordinate the request, models, and response. They must not contain HTML or visual elements.
- Controllers are not designed to be reused.
- **Folder organization is mandatory.** Every controller must live inside one of exactly three folders under `app/Http/Controllers`: `Admin`, `User`, or `Authentication`. No controller may remain directly inside `app/Http/Controllers`; any controller that is not administrative and is not part of authentication belongs in `User`.

```text
app/Http/Controllers/Admin/ProductController.php
app/Http/Controllers/User/ProfileController.php
app/Http/Controllers/Authentication/LoginController.php
```

- Controllers must not create tables, databases, or storage structures.
- Controllers must not contain hard-coded lists of products or other records. All persisted catalog/domain data must be obtained through Eloquent models backed by migrations and seeders (Sections 1.7 and 1.10).
- If, exceptionally, a controller needs static reference data that does not yet exist in the database, that data must be extracted into a dedicated `data` class/file outside the controller (e.g. `app/Data/ProductData.php`) — it must never be written inline inside the controller.
- Calling `$request->validate()` inside a controller is prohibited.
- All validation must be implemented in a `FormRequest` class.
- No Service classes exist in this project (Section 0). Reusable logic must go to the corresponding Model method, a Trait, or a Helper/Utility class — never be duplicated inside multiple controllers, and never live in a Service.
- Every method parameter must have an explicit type:

```php
public function save(ProductSaveRequest $request): RedirectResponse

public function show(int $id): View
```

- Every method must declare its return type.
- Methods that display a view must return `View`.
- Methods that redirect must return `RedirectResponse`.
- Whenever data is sent to a view, it must be placed inside an associative array named exactly `$viewData`.
- The `$viewData` rule applies even when only one value is sent:

```php
$viewData = [];
$viewData['title'] = 'Products';
$viewData['products'] = $products;

return view('product.index')->with('viewData', $viewData);
```

- All `$viewData` keys must be written in English and use `camelCase`.
- `compact()` must not be used to send data to a view; always build `$viewData` explicitly.
- When a controller method only forwards the request to another route or controller (a redirect), building a `$viewData` array is not required.
- Controllers must access model columns through getters.

**Correct:**

```php
$product->getName()
```

**Incorrect:**

```php
$product->name
$product['name']
```
- Reusable dependencies must be received through constructor dependency injection (Section 0).

### 1.3 Validation

- Every form that receives user input must have a corresponding `FormRequest` class.
- FormRequest classes must be stored inside `app/Http/Requests`, organized into the same three functional groups used by controllers: `Admin`, `User`, and `Authentication`.

```text
app/Http/Requests/Admin/ProductSaveRequest.php
app/Http/Requests/User/ProfileUpdateRequest.php
app/Http/Requests/Authentication/LoginRequest.php
```

- The FormRequest class name must clearly indicate the operation it validates.

**Examples:**

```text
ProductSaveRequest
ProductUpdateRequest
```
- The `authorize()` method must return `bool`.

```php
public function authorize(): bool
{
    return true;
}
```
- The `rules()` method must return `array`.

```php
public function rules(): array
{
    return [
        'name' => [
            'required',
            'string',
            'max:255',
        ],
        'price' => [
            'required',
            'integer',
            'min:1',
        ],
    ];
}
```
- Controllers must work exclusively with validated data.

```php
$validatedData = $request->validated();
```
- Calling `$request->validate()` from a controller is prohibited.

**Incorrect:**

```php
$validatedData = $request->validate([
    'name' => ['required', 'string'],
]);
```
**Correct:**

```php
public function store(ProductSaveRequest $request): RedirectResponse
{
    $validatedData = $request->validated();

    // Use only $validatedData from this point forward.
}
```
- Validation rules must correspond exactly to the data types and restrictions defined in the related migration.

### 1.4 Views

- All HTML must be placed exclusively inside Blade files.
- Building HTML inside controllers, models, requests, services, or route files is prohibited.
- Opening and closing raw PHP tags (`<?php ... ?>`) inside `.blade.php` files is prohibited. All logic must be resolved in the controller and passed to the view through `$viewData`; the view may only use Blade directives (`@if`, `@foreach`, `{{ }}`, etc.).
- No class of any kind (Service, Model, Helper) may be instantiated or called directly from a view. No Service classes exist in this project (Section 0).
- The use of **NPM and Vite is prohibited**. Views must not include `@vite(...)` directives or any dependency compiled by Node/NPM. The project must run autonomously with plain PHP and a web server (PHP's built-in server or Apache/MAMP); static CSS/JS must be linked through a CDN or served directly from the `public/` folder.
- Views must be stored inside `resources/views`, organized into the same three functional groups used by controllers: `Admin`, `User`, and `Authentication`.

```text
resources/views/Admin/product/index.blade.php
resources/views/User/profile/index.blade.php
resources/views/Authentication/login.blade.php
```

- Folder names for views must use kebab-case when they contain more than one word. For example, the folder must be named `car-ranking`, never `carranking`.
- Every controller that returns views must have an associated folder inside its functional group. The folder name must be singular and lowercase.

**Example:**

```text
ProductController (inside Admin)
resources/views/Admin/product/
```
- Every controller method that displays a page must have an associated view.

**Example:**

```text
ProductController::index()
```

It must return:

```php
view('admin.product.index')
```

This corresponds to:

```text
resources/views/Admin/product/index.blade.php
```
- All views must extend the master layout:

```blade
@extends('layouts.app')
```
- Only `resources/views/layouts/app.blade.php` may contain the general HTML structure:

```html
<html>
<head>
<body>
```
- Repeating the complete HTML structure inside child views is prohibited.
- Child views must use sections:

```blade
@section('title', $viewData['title'])

@section('content')
    ...
@endsection
```
- Views must receive arrays exclusively through `$viewData`.
- When a view accesses a model attribute, it must use a getter.

**Correct:**

```blade
{{ $product->getName() }}
```

**Incorrect:**

```blade
{{ $product->name }}
{{ $product['name'] }}
```

- Links and image paths must be defined inside views.

```blade
<img src="{{ asset('images/product.png') }}" alt="Product">
```
- Controllers must not send image links through `$viewData`, unless the URL is data stored in the database.
- If a JavaScript block is required by a view, the JavaScript code must be placed in a file inside `resources/js`, not written inline in the Blade file.
- Every form must include CSRF protection:

```blade
@csrf
```
- Update and delete forms must specify the corresponding HTTP method:

```blade
@method('PUT')
@method('DELETE')
```
- Validation messages must be displayed through `$errors`.
- Different languages must not be mixed within the same interface.
- If the application is bilingual, all visible text must use translation files.
- Translation keys must be written in English, and each page must display only the selected language.

### 1.5 Eloquent and Queries

- Only **Eloquent** may be used to access the database.
- Writing or executing raw SQL is prohibited.
- **Concatenating a variable into a query string — escaped or not — is prohibited.** Dynamic values must always be passed through Eloquent's query builder methods or parameter bindings, which handle escaping automatically. Manual escaping does not make manual concatenation acceptable.

**Incorrect:**

```php
$query = "SELECT * FROM products WHERE name = '".$name."'";
```

- Each Eloquent model must represent a database table.
- Controllers, FormRequests, interfaces, Services, Service Providers, Traits, and Helpers must not represent database tables.
- Table names must be plural and use `snake_case`.

**Correct examples:**

```text
products
order_details
users
rental_locations
```
**Incorrect examples:**

```text
Product
orderDetail
UserTable
```
- Column names must use `snake_case`.

**Correct examples:**

```text
license_plate
created_at
product_id
emergency_contact_name
```
**Incorrect examples:**

```text
licensePlate
createdAt
ProductId
```
- Eager Loading must be used when related data is required for multiple records.

```php
$products = Product::query()
    ->with('comments')
    ->get();
```
- Eager Loading must be used to prevent the N+1 query problem.
- Eager Loading does not necessarily mean that Eloquent executes only one SQL query. It means that Eloquent avoids executing an additional query for every individual record.
- Accessing relationships repeatedly inside a loop is prohibited when the relationships have not been loaded beforehand.

**Incorrect:**

```php
$products = Product::query()->get();

foreach ($products as $product) {
    $comments = $product->comments()->get();
}
```

**Correct:**

```php
$products = Product::query()
    ->with('comments')
    ->get();

foreach ($products as $product) {
    $comments = $product->getComments();
}
```
- Relationship getters must retrieve relationships that were previously loaded with Eager Loading.

### 1.6 Interfaces

- An interface may only exist in the codebase if it is actively implemented by a class **and** actually used (type-hinted, injected, or resolved) somewhere in the application.
- Any interface that is not being used must be deleted. Do not keep interfaces "for later" or as unused scaffolding.

### 1.7 Migrations

- All new database tables must be created through migrations.
- Each new domain table must have its own migration file.

**Example:**

```text
database/migrations/2026_09_11_120000_create_products_table.php
```
- Every migration must implement `up()` and `down()` methods with the `void` return type.

```php
public function up(): void
{
    // Create or modify the database structure.
}

public function down(): void
{
    // Reverse exactly what was performed by up().
}
```

- The `up()` method must create or modify the database structure.
- The `down()` method must reverse exactly what was performed by the `up()` method.
- Table names must be plural and use `snake_case`.
- Column names must use `snake_case`.
- Every domain table must have a primary key.

```php
$table->id();
```
- Every domain table must include timestamps.

```php
$table->timestamps();
```
- Foreign keys must use a type compatible with the primary key of the related table.
- Foreign keys should preferably be created using `foreignId()` and `constrained()`.
- Migrations must not insert initial, sample, or test data.
- Initial and test data must be created through Factories and Seeders.
- A migration that has already been executed in a shared environment must not be modified.
- When an existing table needs to be changed, a new migration must be created.

**Incorrect:**

```text
Modify a migration that was already pushed and executed by other team members.
```

**Correct:**

```bash
php artisan make:migration add_status_to_reservations_table
```

#### Executing migrations

To execute all pending migrations:

```bash
php artisan migrate
```

This command preserves the existing information and executes only migrations that have not been executed previously.
To verify the status of every migration:

```bash
php artisan migrate:status
```

To reverse all migrations:

```bash
php artisan migrate:reset
```

To delete all tables and execute every migration again:

```bash
php artisan migrate:fresh
```
To delete all tables, execute every migration, and run all Seeders:

```bash
php artisan migrate:fresh --seed
```
Before executing migrations after modifying the local configuration, clear the Laravel configuration cache:

```bash
php artisan config:clear
```

#### Recommended migration verification sequence

```bash
php artisan config:clear
php artisan migrate:fresh --seed
php artisan migrate:status
```
---

### 1.8 Models

- Every model must be stored inside `app/Models`.

```text
app/Models/Product.php
app/Models/Car.php
app/Models/Reservation.php
```

- Model names must be singular and use `PascalCase`.

**Correct:**

```text
Product
Car
```

**Incorrect:**

```text
products
cars
```

- Every model must include **exactly one** PHPDoc block immediately above the class. Duplicating or repeating the attributes documentation block for the same model is prohibited.
- The PHPDoc block must document all database columns, their types, nullability, and purpose.
- Attributes must be documented using `$this->attributes`.

**Mandatory format:**

```php
 * $this->attributes['attribute_name'] - type - description
```

**Example:**

```php
/**
 * USER ATTRIBUTES
 * $this->attributes['id']                          - int         - contains the user primary key
 * $this->attributes['role']                        - string      - contains the user role
 * $this->attributes['name']                        - string      - contains the user first name
 */
```
- If a model defines Eloquent relationships, the same header block must also document each relationship (in a separate group, below the attributes), stating the relationship name, its return type, and the related model.

**Example:**

```php
/**
 * USER ATTRIBUTES
 * $this->attributes['id']   - int    - contains the user primary key
 * $this->attributes['name'] - string - contains the user first name
 *
 * USER RELATIONSHIPS
 * reservations - HasMany - Reservation
 */
```
- Database columns must not be declared as regular private class properties because Eloquent manages them dynamically through `$attributes`.

**Incorrect:**

```php
private string $name;
private int $price;
```
- Do not add a `/** @use HasFactory<ModelFactory> */` docblock above the `use HasFactory;` trait declaration.
- All modifiable attributes must have explicitly typed getters and setters.
- The primary key must have a getter.

```php
public function getId(): int
{
    return (int) $this->attributes['id'];
}
```

- Creating a `setId()` method is prohibited.

**Incorrect:**

```php
public function setId(int $id): void
{
    $this->attributes['id'] = $id;
}
```
- Getter and setter names must use `camelCase`.

```php
getLicensePlate()
setLicensePlate()
getEmergencyContactName()
setEmergencyContactName()
```
- Getters must return the type corresponding to the attribute.

```php
public function getName(): string
{
    return $this->attributes['name'];
}
```
- Setters must receive an explicitly typed parameter and return `void`.

```php
public function setName(string $name): void
{
    $this->attributes['name'] = $name;
}
```
- Nullable attributes must use nullable types.
- Accessing model columns through public properties or arrays outside getters and setters is prohibited.

**Incorrect:**

```php
$product->name;
$product['name'];
```

**Correct:**

```php
$product->getName();
$product->setName('Example');
```
- **Timestamps, in full:** every domain table must always track when a record was created and last modified. This has two independent parts, and both are mandatory:
  1. At the **migration** level, every domain table must include `$table->timestamps()` (Section 1.7) so the `created_at` / `updated_at` columns exist.
  2. At the **model** level, Eloquent manages those columns automatically by default. Declaring `public $timestamps = true;` is redundant and therefore prohibited. Only declare this property explicitly when a table intentionally has **no** timestamps (`public $timestamps = false;`).
- When `casts()` declares an attribute as `datetime` (or `date`), the corresponding getter must return the casted value directly. Manually re-parsing it with `Carbon::parse()` inside the getter is prohibited, since the cast already returns a `Carbon` instance.

**Incorrect:**

```php
public function getCreatedAt(): Carbon
{
    return Carbon::parse($this->attributes['created_at']);
}
```

**Correct:**

```php
public function getCreatedAt(): Carbon
{
    return $this->created_at;
}
```
- Every model must include `$fillable` with the attributes allowed for mass assignment.
- If a model uses `$guarded` instead of, or alongside, `$fillable`, it must list exactly the attributes that must never be mass-assignable, e.g. `$guarded = ['id'];`.
- `$fillable`, `$hidden`, `$guarded`, and casts may retain the visibility required by Eloquent. They do not need to be private.
- Sensitive attributes must be declared in `$hidden`.
- Special data types must be declared in `casts()`.
- Eloquent relationship methods must declare their corresponding return type, and must be encapsulated behind their own getter (and setter, where mutation is required).
- Relationship methods must follow the singular/plural convention: `hasMany` relationships are named in plural (e.g. `comments()`), `belongsTo`/`hasOne` relationships are named in singular (e.g. `product()`).
- If a relationship is going to be traversed or shown in a view, the controller must eager-load it (`with('relation')`) to avoid the N+1 problem.

---

### 1.9 Factories

- Factories must be stored inside `database/factories`.

```text
database/factories/ProductFactory.php
database/factories/CarFactory.php
database/factories/UserFactory.php
```

- A Factory defines a reusable pattern for generating valid test data.
- Do not add a `/** @extends Factory<Model> */` docblock annotation above the Factory class declaration.
- If a Factory physically exists for a model, that model must use the `HasFactory` trait.
- If no Factory physically exists for a model, the model must not use `HasFactory`.
- The data generated by a Factory must comply with:

  - The migration column types.
  - The migration nullability.
  - Unique constraints.
  - Foreign-key constraints.
  - FormRequest validation rules.

- Factories must not manually generate the primary key, `created_at`, or `updated_at`.

**Incorrect:**

```php
return [
    'id' => 1,
    'name' => fake()->name(),
    'created_at' => now(),
    'updated_at' => now(),
];
```

**Correct:**

```php
return [
    'name' => fake()->name(),
    'description' => fake()->sentence(),
    'price' => fake()->numberBetween(50000, 500000),
];
```

- Factory variable names, methods, attributes, and states must be written in English.
- A Factory must return an array.

---

### 1.10 Seeders

- Seeders must be stored inside `database/seeders`.

```text
database/seeders/ProductSeeder.php
database/seeders/CarSeeder.php
database/seeders/PaymentSeeder.php
database/seeders/ReservationSeeder.php
database/seeders/DatabaseSeeder.php
```

- Every seeder must belong to exactly **one** domain entity. A seeder must never create records that belong to a different entity inside it.

**Incorrect:**

```text
ReservationSeeder creates both reservations and payments.
```

**Correct:**

```text
ReservationSeeder creates only reservations.
PaymentSeeder creates only payments, referencing existing reservations.
```
- Every new domain table must have enough test data to verify the required functionality.
- Seeders must create independent records before creating dependent records.
- Controllers must not be used to create initial or test data.
- Every `run()` method must return `void`.
- The main `DatabaseSeeder` must call every domain seeder explicitly, respecting dependency order.

```php
public function run(): void
{
    $this->call([
        UserSeeder::class,
        CategorySeeder::class,
        CarSeeder::class,
        ReservationSeeder::class,
        PaymentSeeder::class,
    ]);
}
```
- Seeders must be executable through:

```bash
php artisan db:seed
```
- The complete project must be reconstructable using:

```bash
php artisan migrate:fresh --seed
```
---

### 1.11 Tests (deferred)

- Automated testing is **out of scope** for the current phase of the project.
- No custom test classes may exist inside `tests/` at this time; any test files currently in the codebase must be removed.
- This decision will be revisited in a future iteration, at which point this section will be updated with the mandatory testing rules.

---

## 2. GitHub Workflow — Cumulative Methodology

### Mandatory Principles

| Rule | Mandatory requirement |
|---|---|
| Repository | Forks are not used. Every team member clones the main repository. |
| `main` | Protected, stable production branch. |
| `development` | Protected cumulative integration branch. |
| `feature/user-story-name` | One separate branch per user story. |
| Sequence | Development proceeds one story at a time, not through unrestricted parallel work. |
| Authorization | Before a user story begins, the coordinator confirms that the previous one was merged into `development`. |
| Origin | Every new branch starts from the latest `development` version. |
| Integration | Every change ends with a commit, push, and Pull Request targeting `development`. |
| Approval | The coordinator reviews, approves, and merges. |
| Protection | Direct pushes to `main` or `development` are prohibited. |
| Acceptance Criteria | Every change must be proposed and communicated to the coordinator before implementation. |

### Official Sequence

```bash
git switch development
git pull origin development
git switch -c feature/Hu-04-vehicle-catalog

# Work, verify, and run Pint before committing.
./vendor/bin/pint
git add <files>
git commit -m "feat: add vehicle catalog"
git push -u origin feature/Hu-04-vehicle-catalog
```

After the push, a Pull Request is opened against `development`. The next story must not begin until the coordinator confirms the merge and the availability of the new cumulative version.

---

## 3. Internal Documentation Rules

Every created or modified `.php`, `.blade.php`, or `.mysql` file must begin with a comment block containing:

- `Author`: the full name of the person responsible for the change.
- `Date`: the change date in `YYYY-MM-DD` format.
- `Description`: a short, specific description written in English.

In PHP files, the block must be the **first content after `<?php`**. In Blade or SQL files, it must be the first content in the file. If several authors contribute, one `Author` line must be added for each contributor who actually worked on that file; existing correct attribution must not be removed, and incorrect attribution (an author who did not work on that file) must not be kept either.

**PHP example:**

```php
<?php

/**
 * Author: Isabella Cadavid Posada
 * Date: 2026-09-11
 * Description: Manages the vehicle catalog domain model.
 */

namespace App\Models;
```

**Blade example:**

```blade
{{--
    Author: Isabella Cadavid Posada
    Date: 2026-09-11
    Description: Displays the vehicle catalog.
--}}
```

**SQL example:**

```sql
/*
 * Author: Isabella Cadavid Posada
 * Date: 2026-09-11
 * Description: Defines the initial vehicle catalog data.
 */
```

This is the **only** kind of comment allowed in the project, together with the model attribute/relationship PHPDoc block described in Section 1.8 (see also Section 0, General Principles).

---

## 4. Commit Convention — Conventional Commits

| Type | Mandatory use | Example |
|---|---|---|
| `feat` | New functionality | `feat: add category CRUD` |
| `fix` | Bug fix | `fix: prevent duplicate license plates` |
| `test` | Add or update tests | `test: cover car registration validation` |
| `docs` | Documentation only | `docs: update installation guide` |
| `refactor` | Internal change without changing behavior | `refactor: extract rental cost calculation` |
| `chore` | Maintenance, configuration, or auxiliary work | `chore: update development dependencies` |
| `style` | Formatting without functional changes | `style: apply Pint formatting` |

### Mandatory Rules

- One commit represents one logical change. Mixing a feature with an unrelated fix, or combining types such as `feat` and `fix` in the same commit, is prohibited.
- The message must use an imperative or present-tense verb, be written in lowercase, and precisely describe the change.
- Official repository messages are written in English to comply with the project-wide code language policy.

**Format:**

```text
type: imperative description
```

---

## 5. Final Golden Rule — Pull Request Condition

> **OFFICIAL WARNING:** Before opening a Pull Request against `development`, the code must comply with **100% of the rules in both documents**, without exception. This expressly includes running Laravel Pint, providing the mandatory `Author`, `Date`, and `Description` comments, using English exclusively in code, comments, and technical documentation, having no Service classes, having no unused interfaces, having no NPM/Vite dependencies, and respecting the `Admin` / `User` / `Authentication` folder organization across Controllers, Requests, and Views. Any Pull Request that violates even one of these directives will be **rejected immediately** and referred back to this documentation for complete correction.