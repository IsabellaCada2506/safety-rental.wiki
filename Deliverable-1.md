# Deliverable No. 1 

## 1. Team Logo

### Team Identity: Safety Rental

Safety Rental is the identity that represents our team and unifies the way we communicate the project. The name combines the main service provided by the platform—vehicle rental—with the principle that guides our work: safety. It gives the team a clear, professional, and memorable identity that can be consistently associated with our documentation, presentations, repository, project board, and application.

### Team Presence

Great project teams have a distinct personality and communicate with one voice. For this reason, the Safety Rental team uses the same name, logo, visual identity, terminology, and documentation style throughout the project. This consistency allows other people to recognize our work and associate each presentation, document, meeting, and software component with the same team.

The team is committed to delivering well-prepared presentations and producing documentation that is clear, accurate, professional, and consistent. The Safety Rental name will be used regularly when communicating with classmates, instructors, users, and other project stakeholders. The logo will also be included in the most important project materials to strengthen the team's presence and create a recognizable identity.

### Logo Description

The Safety Rental logo combines the silhouette of a car with a protective shield. The car represents mobility and the vehicle rental service, while the shield represents safety, trust, responsibility, and the protection of customers and their information. The golden color communicates quality, optimism, and energy, while the burgundy background provides a professional, modern, and reliable appearance. Its simple geometric design makes the logo easy to recognize and suitable for the application, documentation, presentations, and GitHub resources.

### Team Logo Image

> 
<img width="273" height="271" alt="image" src="https://github.com/user-attachments/assets/e1376ea9-21e9-40f3-b952-8e15a651ad02" />


---

## 2. Definitive Verbal Model

### Project Description

Safety Rental is a web platform designed to modernize and simplify private vehicle rental in Medellín.

The system centralizes the vehicle offering by categories and physical locations, allowing users to check availability, compare vehicle characteristics, and make reservations in an organized and efficient manner. This reduces the delays that may occur in face-to-face or informal vehicle rental processes.

### Project Scope (MVP)

#### Included Features

- Correctly display the list, details, and filtering of cars classified by specifications such as model, brand, and passenger capacity, and associate them with their corresponding location.
- Register and verify reservation requests for available vehicles and automatically calculate the cost according to the selected dates.
- Provide registration and login with role separation between administrators and customers.
- Provide an independent interface for administrators with permission to create, read, update, and delete resources.
- Display the different available pickup or return locations with their corresponding location information.

#### Features Outside the MVP Scope

- The MVP does not include a GPS tracking system or the automatic collection and transmission of data from remote locations.
- It does not cover physical inspection management or damage control during the physical pickup or return of a vehicle because this project focuses on a simulated academic environment.
- It does not integrate with production banking payment gateways. A controlled payment-processing simulation is used through the `Payment` model.

### Involved Actors

- **Visitor:** This user browses the public section of the platform and is not registered in the system. The visitor can view the available locations and browse the general catalog.
- **Customer:** A customer is a registered and authenticated user. The system stores the customer's personal information, such as driver's license and telephone number, among other information. The customer can check real-time vehicle availability, make reservations, and process a payment.
- **Administrator:** This user profile has permission to access the control panel and manage the business. The administrator performs CRUD operations on resources such as vehicles, categories, and locations, and also manages reservation and payment statuses.

### Benefits of the Proposal

This proposal provides significant benefits to customers because it offers a centralized, intuitive, and permanently accessible channel for finding a vehicle suited to their immediate needs, trip, and budget. Customers receive transparent information about prices, specifications, and pickup locations, avoiding the possible delays of an in-person rental system.

For the business, this proposal integrates all information in one place, reduces common operational errors, automates data synchronization and persistence, and provides administrative control for managing different organizational aspects such as reservations, charges, and location assignments.

---

## 3. Class Diagram

**Link:** [Safety Rental Class Diagram](https://drive.google.com/file/d/1UHXvidZjD7_D1TsfUVZEVOplUDiggSuX/view?usp=sharing)

> **<img width="1232" height="924" alt="image" src="https://github.com/user-attachments/assets/ac68958f-8346-4751-a435-e8e799165d40" />**

---

## 4. Architecture Diagram

**Link:** [Safety Rental Architecture Diagram](https://drive.google.com/file/d/1JwfI6QBrMRdDBhDVkRV-badCFHV3zQsN/view?usp=sharing)

> **<img width="351" height="441" alt="image" src="https://github.com/user-attachments/assets/4194b1c8-141c-4e1e-87d5-991da752d23b" />**

El cliente (navegador móvil o de escritorio) envía peticiones HTTP a routes/web.php, que las enruta hacia el CarController dentro de la capa de Controllers. El controlador depende de la capa de Views (Blade: cars, layout) para renderizar la respuesta, y de la capa de Models (Eloquent: Car) para obtener o modificar datos. Los modelos se comunican con la base de datos MySQL a través del ORM de Eloquent, cuyo esquema es definido por las Migrations (create_cars_table). Las flechas punteadas rojas indican dependencia entre capas, las negras indican comunicación directa, y las naranjas representan el ciclo de request/response HTTP con el cliente.

El Diagrama se hizo con Car como modelo de referencia, pero la misma estructura de carpetas (Views/Controllers/Models/Migrations) se repite para el resto de entidades: Reserve, Location, Payment, Category, State y User.

---

## 5. Laravel Implementation

**Repository Link:** [Safety Rental Repository](https://github.com/IsabellaCada2506/safety-rental)

**Project Link:** [Safety Rental GitHub Project](https://github.com/users/IsabellaCada2506/projects/1)

**GCP Link:** ________________________________________
