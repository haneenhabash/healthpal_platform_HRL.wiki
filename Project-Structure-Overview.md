
<img width="531" height="655" alt="image" src="https://github.com/user-attachments/assets/6edcb13a-ec65-449d-b1dc-46f2ef3377f6" />

# project-root/
│
├── src/
│   └── Contains the main source code of the application where all core backend logic is organized.
│
├── src/certificates/
│   └── Stores automatically generated PDF attendance certificates for users who register and attend workshops. Each certificate serves as official proof of participation.
│
├── src/config/
│   └── Contains configuration files such as database configuration and environment-based settings.
│
├── src/controllers/
│   └── Contains the business logic of the application. Controllers handle incoming requests, process data, and return responses. Each controller is responsible for a specific feature.
│
├── src/cron/
│   └── Includes scheduled background jobs that run automatically at specific times, such as notifications and system maintenance tasks.
│
├── src/middlewares/
│   └── Contains middleware functions used for authentication, authorization, validation, and security checks before requests reach controllers.
│
├── src/models/
│   └── Defines database models using Sequelize. Each model represents a database table and its relationships, forming the data layer of the application.
│
├── src/routes/
│   └── Defines all API endpoints and maps HTTP requests to their corresponding controller functions.
│
├── src/services/
│   └── Contains service-level logic for complex operations and external integrations such as the AI chatbot, keeping controllers clean and focused.
│
├── src/utils/
│   └── Contains reusable helper functions shared across the system, such as email utilities and environment handling.
│
├── swagger.js
│   └── Configures and initializes Swagger API documentation, available through the /api-docs endpoint.
│
├── app.js
│   └── The main entry point of the application. It initializes the Express server, applies middlewares, registers routes, enables Swagger, and starts the server.
│
├── .env
│   └── Stores sensitive environment variables such as database credentials, API keys, and secret tokens.
│
├── .gitignore
│   └── Specifies files and folders that should not be pushed to the repository, such as node_modules and environment files.
│
├── package.json
│   └── Contains project metadata, dependencies, and scripts used to run the application.
│
├── package-lock.json
│   └── Locks dependency versions to ensure consistent installations across different environments.
│
└── README.md
    └── Provides a brief project overview and basic instructions on how to run the application.


