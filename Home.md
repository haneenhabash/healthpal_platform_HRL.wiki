
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/5476c38d-d235-443c-8aec-f83bb8b9aa71" />


HealthPal is a backend RESTful API platform developed as part of the **Advanced Software Engineering – RESTful APIs (Fall 2025)** course.  
The project is designed to manage **healthcare, humanitarian, and community-based services** through a modular, secure, and scalable backend architecture.

The system exposes all functionalities as RESTful APIs, documented and tested using **Swagger** and **Postman**, and can be consumed by any frontend or external system.

HealthPal focuses on providing medical support in challenging environments by connecting **patients, doctors, donors, NGOs, and volunteers** through a unified digital platform.

---

## Project Vision & Alignment with Course Requirements

HealthPal fully satisfies the course requirements by:
- Implementing a complete **RESTful API backend**
- Using **Node.js with Express.js** for scalability and non-blocking request handling
- Using **MySQL** as the mandatory relational database
- Applying **secure authentication, authorization, and validation**
- Providing **full API documentation via Swagger**
- Following a modular and maintainable backend architecture
- Integrating external APIs to enhance data accuracy and real-world relevance

In addition to the mandatory requirements, HealthPal extends the project scope with advanced healthcare, humanitarian, and AI-powered features.

---

##  Core Healthcare & Humanitarian Features

The platform covers the following core domains:

- **Medical Consultations**
  - Remote consultations between patients and doctors
  - Support for messaging, appointments, and follow-ups
  - Low-bandwidth and asynchronous communication support

- **Treatment Cases & Medical Sponsorship**
  - Verified medical cases with detailed profiles
  - Donation-based sponsorship for treatments such as surgeries and chronic care
  - Transparent tracking of medical progress and funding

- **Donations & Payments**
  - Monetary donations and item-based contributions
  - Support for medicines, medical equipment, and supplies
  - Secure payment handling and donation transparency

- **NGOs & Community Support**
  - NGO management and activity coordination
  - Medical missions and humanitarian campaigns
  - Community workshops and awareness programs

- **Volunteers & Social Impact**
  - Volunteer registration and skill management
  - Matching volunteers with NGOs and medical needs
  - Tracking volunteer participation and impact

---

##  Public Health & Environmental Awareness

- Environmental health alerts (air quality, weather-related risks)
- Public health warnings and outbreak notifications
- Educational health guides and preventive care content
- Community workshops and training sessions

---

##  Mental Health & Trauma Support

- Trauma and mental health support services
- AI-powered mental health and therapy chatbot
- Anonymous chat for sensitive psychological support
- Support for PTSD, stress, and crisis situations

---

##  System Users

The platform supports multiple user roles with role-based access control:

- Patients  
- Doctors  
- Admins  
- Donors  
- NGOs  

Each role interacts with the system through secured and well-defined APIs.

### NGO Management Design Decision

In HealthPal, NGOs are modeled as independent organizational entities rather than user roles.

NGOs do not authenticate directly into the system. Instead:
- NGOs are registered and managed through verified Donor accounts.
- Each NGO profile is linked to a single donor.
- NGO verification and approval are handled exclusively by Admin users.

This design ensures:
- Clear separation between individuals (Users) and organizations (NGOs)
- Better security and access control
- Simplified role management
- Compliance with real-world NGO verification workflows


---

##  Main System Modules

- Authentication & Authorization  
- User & Profile Management  
- Doctors & Patients  
- Consultations & Appointments  
- Treatment Cases  
- Donations & Payments  
- Donors  
- Medicines & Medical Equipment  
- NGOs & NGO Activities  
- Workshops & Registrations  
- Volunteers  
- Environment & Public Health Alerts  
- Trauma & Mental Health Chatbot  
- Messaging & Chat  
- Transparency, Reports & Requests  
- Dashboard & Admin Management  


