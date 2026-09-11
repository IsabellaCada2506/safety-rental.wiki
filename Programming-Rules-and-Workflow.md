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

### 1.5 Models and Database

- Only **Eloquent** may be used. Raw SQL is prohibited.
- Table names must be plural.
- All models and tables must use timestamps.
- Every migration must implement complete and reversible `up()` and `down()` methods.
- **Eager Loading** through `with()` is mandatory when querying relationships to prevent N+1 problems.
- Getters and setters are mandatory for reading or changing attributes. Direct access such as `$car->price` is prohibited.
- Mass assignment must be explicitly controlled through `$fillable` or `$guarded`.
- Every model must have a Factory and use the `HasFactory` trait.
- The project must include Seeders for all required initial or test data.

```php
$cars = Car::query()
    ->with(['category', 'location'])
    ->get();
```

```php
public function getDailyPrice(): float
{
    return (float) $this->attributes['daily_price'];
}

public function setDailyPrice(float $dailyPrice): void
{
    $this->attributes['daily_price'] = $dailyPrice;
}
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

### 3.1 Author Comment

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

### 3.2 Models and Attributes

- Eloquent models **must not declare table columns as class properties**, because Eloquent manages them dynamically through the `$attributes` array.
- Every model must document all its database columns in a PHPDoc block placed immediately above the class.
- Every attribute must be documented using `$this->attributes['attribute_name']`.
- Each documented attribute must include:
  - The exact database column name.
  - A type consistent with the database.
  - Its nullability when applicable.
  - A short and specific description written in English.
- Optional attributes must use nullable types such as `string|null`, `int|null`, or `Carbon|null`.
- Primary keys, foreign keys, timestamps, and special framework attributes must also be documented.
- Attribute names must match the corresponding migration exactly.
- Timestamp attributes must always be included.
- If the model contains relationships, they must be documented in a separate `RELATIONSHIPS` section inside the same PHPDoc block.
- The documentation must be updated whenever a migration adds, removes, renames, or modifies a column.

Every attribute must follow this mandatory format:

```php
 * $this->attributes['attribute_name'] - type - description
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
