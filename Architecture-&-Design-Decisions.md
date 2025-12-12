Architecture & Design Decisions
1.Architecture Overview

HealthPal is built using a modular monolithic layered architecture that internally follows the MVC pattern.

The system is implemented as a single backend application (monolithic), but it is logically divided into clear layers. Inside the application layer, the MVC design pattern is applied to organize the code structure.
This architectural choice keeps the system simple while ensuring scalability, maintainability, and clear separation of responsibilities.

2.Layered Architecture

The HealthPal system is organized into three main layers, each with a specific role.

Presentation Layer
This layer represents all clients interacting with the system, such as Swagger UI, Postman, or any frontend application. It is responsible for sending HTTP requests and receiving JSON responses from the API.

Application Layer
This layer contains the core logic of the system. It includes the Express server, feature-based routes, controllers, middlewares, and service files. All business logic, request validation, security checks, and external API integrations are handled here.

Data Layer
The data layer is responsible for data persistence. It consists of the MySQL database, Sequelize ORM models, and database configuration. This layer manages database relations, constraints, and ensures data integrity.

Separating the system into these layers improves readability, maintainability, and long-term scalability.

3.MVC Pattern in HealthPal

Within the application layer, HealthPal applies the MVC pattern adapted for REST APIs.

Models define database tables and relationships, such as users, patients, doctors, consultations, donations, NGOs, volunteers, and workshops.

Controllers contain the business logic for each feature, including consultations, donations, dashboards, alerts, payments, and environment data processing.

Routes define RESTful API endpoints and map incoming HTTP requests to the appropriate controllers.

In this API-based system, the view layer is represented by structured JSON responses instead of server-rendered HTML pages.

4.Standard Request Flow

All requests in HealthPal follow a consistent and predictable flow:

Route → Middleware → Controller → Model → Database → JSON Response

This flow ensures centralized authentication, authorization, and validation, while keeping responsibilities clearly separated.

5.Why This Architecture Fits HealthPal

Clear Separation of Concerns
HealthPal includes multiple modules such as consultations, donations, workshops, environmental alerts, medical items, NGOs, volunteers, and trauma support. Each responsibility is isolated within its appropriate layer, making the system easier to maintain, debug, and extend.

Suitable for a Single Relational Database
All system modules share one MySQL database. A layered monolithic MVC architecture is well-suited for managing strong relationships and maintaining data consistency across the platform.

Easy Feature Expansion
New features can be added by introducing a new model, controller, and route without modifying existing modules. This reduces the risk of breaking current functionality and supports continuous system growth.

Architectural Strengths

The architecture provides a modular, feature-based structure that keeps the system organized.
Security and validation are centralized using middlewares.
Each layer can be tested independently, improving reliability.
The codebase remains readable and easy to understand.
The system can scale in the future without major architectural changes.