
<img width="531" height="655" alt="image" src="https://github.com/user-attachments/assets/6edcb13a-ec65-449d-b1dc-46f2ef3377f6" />

The HealthPal project follows a layered and well-organized backend structure that separates responsibilities and improves maintainability and scalability.

## src
This directory contains the main source code of the application.

## certificates
Stores automatically generated PDF attendance certificates for users who register and attend workshops. Each certificate is uniquely identified and serves as official proof of participation.

## config
Contains configuration files such as database configuration.

## controllers
Contains the business logic of the application. Controllers handle incoming requests, process data, and return responses. Each controller is responsible for a specific feature.

## cron
Includes scheduled jobs that run automatically at specific times, such as notifications or background tasks.

## middlewares
Contains middleware functions that run before controllers. These are used for authentication, authorization, validation, and security checks.

## models
Defines database models using Sequelize. Each model represents a database table and its relationships. This folder represents the data layer.

## routes
Defines all API endpoints. Each route file maps HTTP requests to the corresponding controller functions.

## services
Contains service-level logic for complex operations and external integrations. It is mainly used to handle features like the AI chatbot and keep controllers clean and focused.

## utils
Contains reusable helper functions used across the system, such as email sending, environment data handling, and other shared utilities. This folder helps avoid code duplication and improves maintainability.

## app.js
The main entry point of the application. It initializes the Express server, applies middlewares, registers routes, enables Swagger, and starts the server.

## swagger.js
Configures and initializes Swagger API documentation, which is available through /api-docs.

## .env
Stores sensitive environment variables such as database credentials and API keys.

## .gitignore
Specifies files and folders that should not be pushed to the repository, such as node_modules and environment files.

## package.json
Contains project metadata, dependencies, and scripts used to run the application.

## package-lock.json
Locks dependency versions to ensure consistent installations across environments.

## README.md
Provides a brief description of the project and basic instructions on how to run it.
