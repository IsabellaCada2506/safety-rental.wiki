# Implemented Features

Below are the main features implemented in the application, indicating the file and the exact line where the implementation of each begins.

## 1. Search and filter available vehicles

Allows searching and filtering active vehicles according to different criteria, such as search term, category, location, and availability within a date range.

**Implementation start:**

`app/Services/CarService.php`, line **51**

```php
public function searchAndFilter(array $filters): Collection
```

---

## 2. Simulated payment registration

Allows processing simulated payments associated with a reservation, validating that the reservation can be paid and that the received amount matches the reservation value. It also records the transaction result.

**Implementation start:**

`app/Services/PaymentService.php`, line **41**

```php
public function processSimulatedPayment(Reservation $reservation, array $data): Payment
```

---

## 3. Generation and download of PDF receipts

Allows generating and downloading a payment receipt in PDF format for a reservation with a successful payment. The receipt includes information about the reservation, vehicle, dates, amount, and transaction details.

**Implementation start:**

`app/Services/ReceiptService.php`, line **38**

```php
public function downloadPaidReceipt(Reservation $reservation): Response
```

The generation and download of the file is carried out through the view `receipt.download`.

---

## 4. Ranking of the three most rented vehicles

Calculates the vehicles with the highest number of rentals, excluding canceled reservations. The result is ordered deterministically and allows setting a limit of results, used to display the top three vehicles.

**Implementation start:**

`app/Services/CarRankingService.php`, line **20**

```php
public function getTopCars(
    ?string $startDate = null,
    ?string $endDate = null,
    int $limit = 3
): array
```

---

## 5. Reservation and payment metrics

Calculates administrative metrics related to reservations and payments within a date range. Includes counts of reservations by status, values of completed, failed, and refunded payments, as well as the net value of successful payments.

**Implementation start:**

`app/Services/AdminMetricsService.php`, line **33**

```php
public function getMetrics(
    ?string $startDate = null,
    ?string $endDate = null
): array
```

---

## Summary

| # | Feature                                   | File                                   | Line |
| - | ----------------------------------------- | -------------------------------------- | ----: |
| 1 | Search and filter available vehicles      | `app/Services/CarService.php`          |    51 |
| 2 | Simulated payment registration            | `app/Services/PaymentService.php`      |    41 |
| 3 | Generation and download of PDF receipts   | `app/Services/ReceiptService.php`      |    38 |
| 4 | Ranking of the three most rented vehicles | `app/Services/CarRankingService.php`   |    20 |
| 5 | Reservation and payment metrics           | `app/Services/AdminMetricsService.php` |    33 |


## Cars Management

<img width="1919" height="878" alt="image" src="https://github.com/user-attachments/assets/eddb1d26-33db-4b82-9271-97ab01280191" />

## Reservation Management

<img width="1919" height="875" alt="image" src="https://github.com/user-attachments/assets/0e1e1c04-c2ca-4676-826a-a4f136f47c39" />

### Catalog (Customer View)

<img width="1907" height="878" alt="image" src="https://github.com/user-attachments/assets/cc791b6c-078d-4b85-b3e4-d04c4fb15b33" />
