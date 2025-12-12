
## 1. Node.js and Express.js

Node.js and Express.js were used as the core backend technologies.  
They provide high performance, non-blocking request handling, and are well suited for API-based healthcare systems.  
This allows HealthPal to handle many concurrent requests, external APIs, and real-time features efficiently.

---

## 2. MySQL and Sequelize ORM

MySQL was chosen as a relational database to store structured healthcare and humanitarian data.  
Sequelize ORM simplifies database interactions using models, manages relationships, and improves code maintainability while protecting against SQL injection.

---

## 3. Security Tools

Security is a key requirement in HealthPal due to sensitive medical data.

- JWT is used for authentication and secure access to APIs.
- bcrypt is used to hash and protect user passwords.
- Joi is used to validate incoming data.
- Authorization and token verification are handled using middleware.

These tools together form a complete security layer.

---

## 4. Helmet

Helmet adds security-related HTTP headers to protect the API from common web vulnerabilities such as XSS and clickjacking.

---

## 5. express-rate-limit

express-rate-limit protects the API from abuse by limiting the number of requests per user within a specific time window.

---

## 6. Morgan

Morgan logs incoming HTTP requests and helps with debugging and monitoring during development.

---

## 7. Swagger

Swagger provides interactive API documentation.  
It allows developers and the instructor to easily understand, test, and explore all API endpoints.
