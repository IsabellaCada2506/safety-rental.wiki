# Programming Rules and Workflow

**Project:** Car Rental Platform  
**Technology:** PHP and Laravel 13  
**Nature:** Mandatory technical standard

> This document establishes the non-negotiable implementation rules by layer and the official collaboration workflow.

---

## 1. Strict Layer Rules

### 1.1 Routes

- All web routes must be defined exclusively in `routes/web.php`.
- All console routes must be defined exclusively in `routes/console.php`.
- Route files may only connect a URL to a controller method.
- Validation, queries, object creation, session access, and business logic must not be placed in route files.
- Controllers must be imported using `use`.
- Routes must use class references:

```php
[ProductController::class, 'index']
```

- Using controllers as strings is prohibited:

```php
'ProductController@index'
```

- The main route segments must be stored in variables and reused through concatenation:

```php
$basePath = '/';
$productPath = 'products';
$createPath = 'create';

Route::get(
    $basePath.$productPath.'/'.$createPath,
    [ProductController::class, 'create']
)->name('product.create');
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

### 1.2 Controllers

- Controllers coordinate the request, models, and response. They must not contain HTML or visual elements.
- Controllers are not designed to be reused.
- Reusable functions must not be placed inside controllers.
- If an operation can be used by different controllers, it must be moved to a utility class or dependency.
- Controllers must not create tables, databases, or storage structures.
- Controllers must not contain manually written lists of products or other records.
- Persistent data must be obtained through Eloquent models.
- Calling `$request->validate()` inside a controller is prohibited.
- All validation must be implemented in a `FormRequest` class.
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
- Reusable dependencies must be received through constructor dependency injection.

### 1.3 Validation

- Every form that receives user input must have a corresponding `FormRequest` class.
- FormRequest classes must be stored inside:

```text
app/Http/Requests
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
- Views must be stored inside `resources/views`.
- Every controller that returns views must have an associated folder inside `resources/views`. The folder name must be singular and lowercase.

**Example:**

```text
ProductController
resources/views/product/
```
- Every controller method that displays a page must have an associated view.

**Example:**

```text
ProductController::index()
```

It must return:

```php
view('product.index')
```

This corresponds to:

```text
resources/views/product/index.blade.php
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
- Concatenating variables inside SQL queries is prohibited.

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

---

### 1.6 Migrations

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

### 1.7 Models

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

- Every model must include a PHPDoc block immediately above the class.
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
- Database columns must not be declared as regular private class properties because Eloquent manages them dynamically through `$attributes`.

**Incorrect:**

```php
private string $name;
private int $price;
```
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
- Every model must explicitly declare timestamps.

```php
public $timestamps = true;
```
- Every model must include `$fillable` with the attributes allowed for mass assignment.
- Every model must include `$guarded` with the primary key.
- `$fillable`, `$guarded`, `$hidden`, and casts may retain the visibility required by Eloquent. They do not need to be private.
- Sensitive attributes must be declared in `$hidden`.
- Special data types must be declared in `casts()`.
- Eloquent relationship methods must declare their corresponding return type.

---

### 1.8 Factories

- Factories must be stored inside `database/factories`.

```text
database/factories/ProductFactory.php
database/factories/CarFactory.php
database/factories/UserFactory.php
```

- A Factory defines a reusable pattern for generating valid test data.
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

### 1.9 Seeders

- Seeders must be stored inside `database/seeders`.

```text
database/seeders/ProductSeeder.php
database/seeders/CarSeeder.php
database/seeders/DatabaseSeeder.php
```

- Every new domain table must have enough test data to verify the required functionality.
- Seeders must create independent records before creating dependent records.
- Controllers must not be used to create initial or test data.
- Every `run()` method must return `void`.
- The main `DatabaseSeeder` must call the required Seeders in the correct dependency order.

```php
public function run(): void
{
    $this->call([
        UserSeeder::class,
        CategorySeeder::class,
        CarSeeder::class,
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

In PHP files, the block must be the **first content after `<?php`**. In Blade or SQL files, it must be the first content in the file. If several authors contribute, one `Author` line must be added for each contributor; existing attribution must not be removed.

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
---

## 4. Commit Convention — Conventional Commits

| Type | Mandatory use | Example |
|---|---|---|
| `feat` | New functionality | `feat: add category CRUD` |
| `fix` | Bug fix | `fix: prevent duplicate license plates` |
| `test` | Add or update tests | `test: cover car registration validation` |
| `docs` | Documentation only | `docs: update installation guide` |
| `refactor` | Internal change without changing behavior | `refactor: extract rental cost service` |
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

> **OFFICIAL WARNING:** Before opening a Pull Request against `development`, the code must comply with **100% of the rules in both documents**, without exception. This expressly includes running Laravel Pint, providing the mandatory `Author`, `Date`, and `Description` comments, and using English exclusively in code, comments, and technical documentation. Any Pull Request that violates even one of these directives will be **rejected immediately** and referred back to this documentation for complete correction.
