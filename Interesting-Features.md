# Implemented Features

Below are the main features implemented in the application, indicating the file and the exact line where the implementation of each feature begins, as well as the route that invokes it.

## 1. Search and filter available vehicles

Allows users to search and filter active vehicles according to different criteria, including search term, category, location, and availability within a date range.

**Implementation:**

`app/Http/Controllers/User/CatalogController.php`, line **21**

```php
public function index(FilterCarsRequest $request): View
```

The filtering logic starts at line **25**, where the active vehicle query is created. The search, category, location, and date-availability filters are applied from lines **29–65**.

The controller is invoked by the following route:

`routes/web.php`, line **61**

```php
Route::get($basePath.'/catalog', [CatalogController::class, 'index'])
```

---

## 2. Simulated payment registration

Allows users to process a simulated payment associated with a reservation. It verifies that the reservation can be paid, checks that the submitted amount matches the reservation value, generates payment and transaction codes, determines whether the simulated payment succeeds or fails, and records the payment.

**Implementation:**

`app/Http/Controllers/User/PaymentController.php`, line **44**

```php
public function store(StorePaymentRequest $request, int $id): RedirectResponse
```
When the payment is successful, the payment is associated with the reservation at lines **92–94**.

The controller is invoked by the following route:

`routes/web.php`, line **73**

```php
Route::post($basePath.'/reservations/{id}/payment', [PaymentController::class, 'store'])
```

---

## 3. Generation and download of PDF receipts

Allows users to generate and download a PDF receipt for a reservation with a successful payment. The receipt contains reservation, vehicle, rental dates, payment amount, transaction, payment method, and payment date information.

**Implementation:**

`app/Http/Controllers/User/ReceiptController.php`, line **26**

```php
public function download(int $id): Response|RedirectResponse
```

The reservation and its related payment and vehicle information are loaded at lines **28–30**. The successful-payment verification is performed at lines **34–38**.

The receipt data is prepared from lines **44–59**.

The PDF is generated from the `user.receipt.download` view and downloaded at lines **63–64**:

```php
return $this->pdf->loadView('user.receipt.download', ['viewData' => $viewData])
    ->download($fileName);
```

The controller is invoked by the following route:

`routes/web.php`, line **74**

```php
Route::get($basePath.'/reservations/{id}/receipt', [ReceiptController::class, 'download'])
```

---

## 4. Ranking of the three most rented vehicles

Calculates the vehicles with the highest number of non-cancelled reservations. The vehicles are ordered by rental count and then deterministically by plate and ID. The controller limits the displayed ranking to the first three vehicles with at least one rental.

**Implementation:**

`app/Http/Controllers/Admin/CarRankingController.php`, line **19**

```php
public function index(FilterCarRankingRequest $request): View
```

The rental count is calculated from line **25** using `withCount()`. Cancelled reservations are excluded at line **28**.

The vehicles are ordered by rental count at lines **38–40**.

The top-three selection is performed in the loop beginning at line **46**, with the limit enforced at lines **61–63**.

The controller is invoked by the following route:

`routes/web.php`, line **83**

```php
Route::get($basePath.'/admin/car-ranking', [CarRankingController::class, 'index'])
```

---

## 5. Reservation and payment metrics

Calculates administrative metrics for reservations and payments within an optional date range.

The reservation metrics include the number of reservations in each supported state: pending, confirmed, cancelled, and completed.

The payment metrics include the total amounts of completed, failed, and refunded payments. The `netSuccessfulAmount` value currently contains the same value as `completedAmount`.

**Implementation:**

`app/Http/Controllers/Admin/MetricsController.php`, line **19**

```php
public function index(FilterAdminMetricsRequest $request): View
```

The reservation query and date filtering begin at line **25**. 

The payment query and date filtering begin at line **48**. Payment amounts are calculated at lines **57–71**.

The resulting metrics are passed to the view from lines **73–82**.

The controller is invoked by the following route:

`routes/web.php`, line **107**

```php
Route::get($basePath.'/admin/metrics', [MetricsController::class, 'index'])
```

---

## Summary

| # | Feature                                   | Implementation file                                   | Method       | Start line | Route                |
| - | ----------------------------------------- | ----------------------------------------------------- | ------------ | ---------: | -------------------- |
| 1 | Search and filter available vehicles      | `app/Http/Controllers/User/CatalogController.php`     | `index()`    |         21 | `routes/web.php:61`  |
| 2 | Simulated payment registration            | `app/Http/Controllers/User/PaymentController.php`     | `store()`    |         44 | `routes/web.php:73`  |
| 3 | Generation and download of PDF receipts   | `app/Http/Controllers/User/ReceiptController.php`     | `download()` |         26 | `routes/web.php:74`  |
| 4 | Ranking of the three most rented vehicles | `app/Http/Controllers/Admin/CarRankingController.php` | `index()`    |         19 | `routes/web.php:83`  |
| 5 | Reservation and payment metrics           | `app/Http/Controllers/Admin/MetricsController.php`    | `index()`    |         19 | `routes/web.php:107` |
