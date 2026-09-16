# Deliverable No. 1 

## 1. Team Logo

### Team Identity: Safety Rental

Safety Rental is the identity that represents our team and unifies the way we communicate the project. The name combines the main service provided by the platform vehicle rental with the principle that guides our work: safety. It gives the team a clear, professional, and memorable identity that can be consistently associated with our documentation, presentations, repository, project board, and application.

### Team Presence

Great project teams have a distinct personality and communicate with one voice. For this reason, the Safety Rental team uses the same name, logo, visual identity, terminology, and documentation style throughout the project. This consistency allows other people to recognize our work and associate each presentation, document, meeting, and software component with the same team.

The team is committed to delivering well-prepared presentations and producing documentation that is clear, accurate, professional, and consistent. The Safety Rental name will be used regularly when communicating with classmates, instructors, users, and other project stakeholders. The logo will also be included in the most important project materials to strengthen the team's presence and create a recognizable identity.

### Logo Description

The Safety Rental logo combines the silhouette of a car with a protective shield. The car represents mobility and the vehicle rental service, while the shield represents safety, trust, responsibility, and the protection of customers and their information. The golden color communicates quality, optimism, and energy, while the burgundy background provides a professional, modern, and reliable appearance. Its simple geometric design makes the logo easy to recognize and suitable for the application, documentation, presentations, and GitHub resources.

### Team Logo Image

> 
<img width="273" height="271" alt="image" src="https://github.com/user-attachments/assets/e1376ea9-21e9-40f3-b952-8e15a651ad02" />

### Other Image

> 
<img width="662" height="364" alt="image" src="https://github.com/user-attachments/assets/3035fd73-60e1-45b1-9866-25a630482622" />


---

## 2. Definitive Verbal Model

### Project Description

Safety Rental is a web platform designed to modernize and simplify private vehicle rental in Medellín.

The system centralizes the vehicle offering by categories and physical locations, allowing users to check availability, compare vehicle characteristics, and make reservations in an organized and efficient manner. This reduces the delays that may occur in face-to-face or informal vehicle rental processes.

### Project Scope (MVP)

### Included Features

- Properly display the list, details, and filtering of cars classified by specifications (model, brand, and passenger capacity) and associated with their corresponding location.  
- Registration and verification of reservation requests for available vehicles, as well as automatic cost calculation based on dates.  
- Registration and login with role separation (Admin vs. Client).  
- Independent interface for administrators with permissions for creation, reading, updating, and deletion of resources.  
- Display the different available locations with their corresponding address data.  

### Features Outside the MVP Scope

- No GPS tracking system or automatic data collection and transmission from remote locations is included.  
- Does not cover physical inspection management or damage control during vehicle delivery or return, since this project is focused on a simulated environment for academic purposes.  
- Does not integrate connection with production banking payment gateways (a controlled simulation of payment processing is used through the Payment model).  

---

## Involved Actors

### Client
A registered and authenticated user in the system. Their personal information is recorded, such as driver’s license, phone number, among others. They have permission to check real-time vehicle availability, make reservations, and process payments.

### Administrator
This user profile has permission to access the control panel to manage the business. They perform CRUD actions on different resources such as vehicles, categories, and locations, as well as manage the status of reservations and payments.

---

## Proposal Benefit

This proposal represents a significant benefit for clients, as it offers a centralized, intuitive, and accessible channel at all times to find the vehicle that will accompany them on their personalized trip according to their immediate needs, budget, etc. They will obtain transparent communication with prices, specifications, and pickup locations, avoiding possible delays of a face-to-face rental system.

For the business, this proposal integrates all information in one place, reducing common operational errors, automating synchronization and data persistence, and providing administrative control to manage different aspects of the organization such as reservations, charges, and location assignments.


---

## 3. Class Diagram

**Link:** [Safety Rental Class Diagram](https://drive.google.com/file/d/1UHXvidZjD7_D1TsfUVZEVOplUDiggSuX/view?usp=sharing)

**<img width="1432" height="1124" alt="DiagramClass_Deliverable_1 drawio (3)" src="https://github.com/user-attachments/assets/14d6344e-14e2-4b42-9a60-0cc319b65c3d" />**


# Class Diagram Description

The class diagram represents the static structure of Safety Rental, a web application focused on vehicle management and rental. The model is composed of the classes User, Car, Category, Location, Reservation, and Payment, which represent the main entities involved in the process of vehicle management, reservations, and payments.


## User Class

The User class represents the system’s users, storing personal, contact, and driver’s license information. It also contains the attribute **role**, which allows differentiating the type of user and, therefore, the actions they can perform within the system.  
A user can be associated with multiple reservations through the relationship with the **Reservation** class.

## Car Class

The Car class represents the vehicles available for rent and contains information such as license plate, color, SOAT, price, transit license, description, mileage, image, and status.  
Each vehicle is associated with a location through **Location**, which determines where it is located, and with a category through **Category**, which classifies it according to characteristics such as model, brand, type, and capacity.  
Additionally, a vehicle can be associated with multiple reservations over time.

## Category Class

The Category class allows organizing and classifying vehicles according to their characteristics.  
A category contains information such as model, brand, type, passenger capacity, and luggage capacity, and can be associated with multiple vehicles.

## Location Class

The Location class represents the physical locations where vehicles are managed.  
It contains information such as address, name, branch, phone number, and city.  
A location can contain multiple vehicles, while each vehicle is associated with a single location.

## Reservation Class

The Reservation class represents the booking of a vehicle made by a user.  
It contains information specific to the reservation, such as its code, status, start date, and end date.  
It also maintains associations with **User**, **Car**, and **Payment**, allowing identification of who made the reservation, which vehicle was reserved, and the corresponding payment information.

## Payment Class

The Payment class represents the payment associated with a reservation.  
It contains information such as code, amount, payment method, transaction code, status, and date, allowing the registration of information related to the transaction made for the reservation.


## Class Operations

The classes also contain operations represented by **getter()** and **setter()** methods, used to access and modify entity attributes, as well as other operations related to the management of different system resources.

---

## Relationships Between Classes

- **Location ↔ Car**: One-to-many (1 : 0..*), since a location can contain zero or several vehicles, while each vehicle belongs to a single location.  
- **Category ↔ Car**: One-to-many (1 : 0..*), since a category can be associated with zero or several vehicles, while each vehicle belongs to a single category.  
- **User ↔ Reservation**: One-to-many (1 : 0..*), since a user can make zero or several reservations, while each reservation corresponds to a single user.  
- **Car ↔ Reservation**: One-to-many (1 : 0..*), since a vehicle can have zero or several reservations over time, while each reservation corresponds to a single vehicle.  
- **Reservation ↔ Payment**: One-to-one (1 : 1), since each reservation has a single associated payment, and each payment corresponds to a single reservation.

---

## 4. Architecture Diagram

**Link:** [Safety Rental Architecture Diagram](https://drive.google.com/file/d/1diMOgHk-R3BzAJrsO6uXJ5heWBM4akpv/view?usp=drive_link)

> **<<img width="800" height="750" alt="WhatsApp Image 2026-09-15 at 10 47 54 PM" src="https://github.com/user-attachments/assets/24e602fa-5a4c-46a6-ad12-f87531c236b6" />>**

# Architecture Diagram Description

The architecture diagram represents the runtime structure of Safety Rental, a Laravel web application for vehicle consultation, reservations, and payments. The system follows the MVC pattern: the client sends HTTP requests, the server routes them through middleware to controllers, and controllers coordinate Blade views, Eloquent models, and access policies before returning HTML, CSS, JavaScript, or a PDF response. Controllers, views, and routes are grouped into three areas: authentication, customer (`User`), and administration (`Admin`).

## Client

The Client represents users accessing the application from a mobile or desktop browser. Communication with the Laravel server uses the HTTP protocol: the client sends requests and receives responses containing views, styles, scripts, or downloadable documents.

## Auth and Middleware

Incoming requests pass through authentication and authorization middleware before reaching the application routes. The diagram includes `auth`, `verified`, `admin`, and `customer`.

- `auth` requires an authenticated session.
- `verified` requires a confirmed email address.
- `admin` restricts access to the administrative panel.
- `customer` restricts access to the customer area, so an administrator cannot use customer routes and a customer cannot use admin routes.

This layer assigns each private action to the appropriate type of user.

## Routes

`routes/web.php` is the central routing file. It maps each URL and HTTP method to a controller action and defines the request/response path between the client and the rest of the server.

## Views

The Views layer contains the Blade templates that make up the user interface, grouped by application area:

- **authentication:** login, registration, email verification, and password recovery/reset.
- **user:** customer area, including welcome, home, profile, catalog, locations, reservations, payment, and the receipt PDF template.
- **admin/dashboard:** administrative panel.
- **layouts:** shared page structure.
- **components:** reusable fragments such as the navbar and car image.

Controllers render these views; the views do not access the database directly.

## Controllers

Controllers receive requests from the routes and orchestrate each use case. They are organized in the same three groups as the views:

- **Authentication\*Controller:** login, registration, session management, email verification, and password recovery/reset.
- **User\*Controller:** customer flow, including Welcome, Home, Profile, Catalog, Location, Reservation, Payment, Receipt, and Locale (language switch between `en` and `es`).
- **Admin\*Controller:** administration of cars, categories, locations, reservations, payments, users, ranking, and metrics.

## Models

The Models layer represents the main domain entities: User, Car, Category, Location, Reservation, and Payment. Controllers depend on these Eloquent models to persist and retrieve data. Relationships among them (`belongsTo` / associated collections) describe how reservations connect users, vehicles, locations, categories, and payments.

## Policies

**PaymentPolicy** and **ReservationPolicy** define access rules for payments and reservations. Controllers use them so that only an authorized user (owner or administrator, according to each rule) can view, pay, cancel, refund, or download a receipt.

## Mail

The mail component, configured with the log driver in local environments, supports email verification related to the authentication flow.

## Persistence

Eloquent ORM translates model operations into SQL. MySQL stores the data. Domain migrations (`create_users_table`, `create_categories_table`, `create_cars_table`, `create_locations_table`, `create_reservations_table`, `create_payments_table`) define the tables that support those models.

## Relationships Between Layers

- **Client ↔ Server:** request/response over HTTP.
- **Middleware ↔ Routes ↔ Controllers:** communication of the inbound request to the matching action, after `auth`, `verified`, `admin`, or `customer` rules are applied as required.
- **Controllers → Views:** controllers select and populate the templates returned to the client (`authentication`, `user`, `admin`, `layouts`, and `components`).
- **Controllers → Models:** controllers depend on Eloquent models for business data.
- **Controllers → Policies:** controllers depend on policies to authorize sensitive actions.
- **Models ↔ Eloquent ↔ MySQL ↔ Migrations:** persistence of the domain and evolution of the database schema.

---

## 5. Laravel Implementation

**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)

**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)

**GCP Link:** [Safety Rental](http://136.116.192.153/)

**GCP Link:** [Safety Rental](https://34.42.174.16/)

