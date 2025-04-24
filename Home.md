# Requirements Specification and Project Definition

This page contains the project definition and the requirements specification for the development of the web application that connects sellers and buyers within the university community.

---

## 1. Introduction

### 1.1 Purpose

The purpose of this software is to provide a web platform that allows entrepreneurs and university sellers to publish their information and products, while buyers (students and the university community) can view these profiles and contact them either directly or via an integrated chat. The application aims to facilitate communication, expand the reach of sellers, and stimulate the internal economy of the university.

### 1.2 Scope

The system, provisionally named **JS EAFIT**, will be developed as a responsive web application. Its main functionalities include:
- Registration and login for two types of users: sellers and buyers.
- Management of seller profiles, where they can upload their personal information, products, and images.
- Integration of a chat system so that buyers can communicate instantly with sellers.
- Search and filtering functionalities to help buyers easily find the products and services offered on campus.

This software will be applied in the university environment and will be aligned with the communication and commerce needs of the student community, contributing to the stimulation of the local economy.

### 1.3 Product Overview

#### 1.3.1 Product Perspective

The product is an independent web application that integrates into the university's digital ecosystem. It is designed to operate on various devices (desktop and mobile). It includes communication with databases to store profiles, products, and messages, and uses secure protocols for data transmission.

#### 1.3.2 Product Functions

- User registration and authentication.
- Creation and editing of seller profiles.
- Publication and management of products.
- Viewing of seller profiles by buyers.
- Integrated real-time chat for direct communication.
- Advanced search and filtering of sellers and products.
- Real-time notifications (for messages and profile updates).

#### 1.3.3 User Characteristics

- **Sellers:** Entrepreneurs and students who wish to promote their products.
- **Buyers:** Students and members of the university community interested in acquiring products offered by sellers. They value ease of use and fast communication.

#### 1.3.4 Limitations

- **Regulatory:** The system must comply with the university's data protection regulations and policies.
- **Technical:** Performance will depend on the campus internet connectivity; compatibility with modern web browsers must be ensured.
- **Operational:** The initial scope is limited to the university environment, so expansion to other markets will require new validations and adjustments.

### 1.4 Definitions

- **FR (Functional Requirement):** Functional requirements that define the actions the system must perform.
- **UR (Usability Requirement):** Usability requirements related to the user experience.
- **PR (Performance Requirement):** Performance requirements that establish quantitative metrics for the system.
- **DBR (Database Requirement):** Logical requirements for managing and structuring the database.
- **Chat:** A real-time messaging system integrated into the platform.

---

## 2. References

- ISO/IEC/IEEE 29148:2011 – Requirements Specification Template.
- Product Vision Board Document (Version 01/2023) – [See attached document for content].
- Internal market studies and analyses of the university.

---

## 3. Specific Requirements

### 3.1 External Interfaces

Each interface will be defined as follows:

- **Login and Registration Interface:**
  - **Name:** Authentication Form.
  - **Purpose:** Allow users to register and log in.
  - **Source/Destination:** User and authentication system.
  - **Format:** Text fields for email, password, and action buttons.
  
- **Seller Profile Interface:**
  - **Name:** Profile Page.
  - **Purpose:** Display seller information, products, and contact options.
  - **Source/Destination:** Database and buyer.
  - **Format:** Responsive design with sections for personal data, images, and chat.

- **Chat Interface:**
  - **Name:** Real-Time Chat Window.
  - **Purpose:** Facilitate instant communication between buyers and sellers.
  - **Source/Destination:** Real-time messaging server.
  - **Format:** Text field, message history, and pop-up notifications.

*(Additional technical details can be added as development progresses.)*

### 3.2 Functions (Functional Requirements)

Below are at least 20 identified functional requirements:

- **FR01:** The system shall allow the registration of new users (sellers and buyers) via a registration form.
- **FR02:** The system shall authenticate registered users via secure login.
- **FR03:** Sellers shall be able to create, edit, and delete their profile.
- **FR04:** Sellers shall be able to publish, modify, and delete products with fields such as name, description, price, and image.
- **FR05:** Buyers shall be able to view seller profiles and their products.
- **FR06:** A real-time chat system shall be integrated for communication between buyers and sellers.
- **FR07:** The system shall include an advanced search function by name, category, and location.
- **FR08:** Notifications shall be sent to sellers when they receive new messages.
- **FR09:** The system shall allow password recovery via email.
- **FR10:** Users shall be able to update their contact information from their profile.
- **FR11:** The system shall log activities to monitor platform usage.
- **FR12:** An administration panel shall be implemented for content management and moderation.
- **FR13:** The system shall validate and sanitize all input data to prevent vulnerabilities.
- **FR14:** Sellers shall be able to receive comments or ratings from buyers.
- **FR15:** The option to filter products by category and relevance shall be included.
- **FR16:** The interface shall be responsive to mobile devices.
- **FR17:** The system shall perform periodic backups of the database.
- **FR18:** An email verification system shall be integrated to confirm registration.
- **FR19:** The system shall support the sending of instant messages without a page reload.
- **FR20:** The system shall allow administrators to generate usage reports and interaction statistics.

### 3.3 Usability Requirements

- **UR01:** The user interface shall be intuitive and easy to navigate for users with varying levels of technical experience.
- **UR02:** The design shall be responsive, ensuring proper display on both mobile and desktop devices.
- **UR03:** Critical actions (registration, login, chat) shall respond in under 2 seconds.
- **UR04:** Online documentation and tutorials shall be provided for the end user.
- **UR05:** The application shall include contextual help (tooltips) in key sections to enhance the user experience.

### 3.4 Performance Requirements

- **PR01:** The system shall support at least 500 simultaneous users without significant performance degradation.
- **PR02:** The response time for critical operations (login, sending messages) shall not exceed 3 seconds.
- **PR03:** Database queries shall be optimized to have a response time of less than 200 ms.
- **PR04:** The real-time chat shall process and deliver messages in under 1 second.
- **PR05:** System availability shall guarantee a minimum uptime of 99.5% during peak hours.

### 3.5 Logical Database Requirements

- **DBR01:** The database shall store user information (sellers and buyers) with integrity and security.
- **DBR02:** Products shall be registered with key attributes (name, description, price, images, etc.).
- **DBR03:** The chat conversation history shall be stored to ensure traceability.
- **DBR04:** There shall be a relationship between sellers and their products, maintaining referential integrity.
- **DBR05:** Backup and data retention mechanisms shall be implemented according to university policies.

### 3.6 Design Constraints

- Development shall be carried out using standard web technologies (HTML5, CSS3, Python, and modern frameworks).
- The application shall be compatible with the most widely used browsers by the university community.
- Data transmission security shall be ensured using SSL/TLS protocols.
- The design and architecture shall adhere to the budgetary and time constraints defined for the project.
- The system shall comply with the university's internal regulations and data protection policies.

---
## 4. Architecture & Data

### 4.1 Deployment Diagram
![Imagen de WhatsApp 2025-03-11 a las 18 04 35_63e28e19](https://github.com/user-attachments/assets/cdf8c455-a5f5-4b77-ab02-341da4db0dfc)

This deployment diagram represents the system's infrastructure and how its components interact within a cloud environment.

The diagram illustrates the client-server architecture, where:

The Client Device accesses the system via a web browser, running a React frontend styled with Bootstrap CSS over HTTPS.
The Web Server handles requests using Nginx (serving static files and acting as a proxy) and Django (managing views, templates, APIs, and business logic).
The Database Server runs PostgreSQL, communicating with the web server via TCP/IP.
A separate Storage System is used to store media and static files, accessed by the web server.

### 4.2 Component Diagram
![Imagen de WhatsApp 2025-03-11 a las 18 04 35_c55a77da](https://github.com/user-attachments/assets/1ae9fa84-66f6-41fe-96be-02f83f44fdb4)

This component diagram represents the architecture of a web system based on React (Frontend) and Django (Backend), highlighting the organization and communication between its different layers.

The diagram illustrates how the frontend components (user interface) interact with the backend, which manages business logic and data storage. Communication between both layers is handled through an API layer using Django REST Framework.

Additionally, the data layer represents the models that store information in a PostgreSQL database and a file storage system.

### 4.3 Data Model
![Imagen de WhatsApp 2025-03-11 a las 18 24 59_77251865](https://github.com/user-attachments/assets/f0fb5e3a-ed23-4d2f-828d-2959577871fa)

This data model represents a marketplace where users can list products and communicate via messages.

Key Entities & Relationships:
Users (user_id): Stores user info (username, email, etc.).
Products (product_id): Linked to a seller (seller_id → users), containing details like title, price, and timestamps.
Chat Messages (message_id): Stores messages with sender_id and receiver_id, both referencing users.
Users can sell products and exchange messages, enabling a functional marketplace.

---

## 5. Project Management

### 5.1 Current Sprint Activities:
User Profile Implementation:

Allow sellers and buyers to create and edit their profiles.
Include relevant fields such as name, profile picture, contact information, and specific details (e.g., field of study for students).
Product/Service Listing:

Develop functionality for sellers to publish their products or services with descriptions, images, and prices.
Create a category system to facilitate searching.
Search and Filtering System:

Implement a functional chat for an interaction between registered users/guests.

Implement a search bar to find products by keywords.
Add filters by category, price, and location (within the campus).

### 5.2 Challenges Encountered:
User Interface (UI) Design:

Difficulties in creating an intuitive and attractive interface for both types of users.
Issues with adapting the interface for different mobile devices.
Image Management:

Problems optimizing the loading and display of product images, affecting application performance.
Security:

Challenges in implementing robust security measures against potential attacks and fraud.
Issues with securing users' personal information.
Performance:

Problems with application loading speed and server responsiveness, especially as the number of users and products increases.

### 5.3 Upcoming Tasks (Next Sprint):
Implementation of Ratings and Reviews System:

Develop functionality for buyers to rate and leave reviews for sellers and their products.
Integration of Push Notifications:

Implement push notifications to alert users about new messages, offers, and updates.
Search and Filtering System Improvements:

Add more specific filters and enhance search accuracy.
Live Chat Implementation

## 5.4 Most Recent Meeting:

![image](https://github.com/user-attachments/assets/9f67671c-6baa-4ffb-a3ec-058f61ed6485)

---

## 6. Mockups

### 6.1 Login 
![image](https://github.com/user-attachments/assets/ca0356d2-3755-42ba-966d-e4ea5e138189)

### 6.2 Search
![image](https://github.com/user-attachments/assets/bd9b5f14-959f-4833-a9cb-1f93b9e490da)

### 6.3 Search Results 
![image](https://github.com/user-attachments/assets/51cc1409-a3b0-46ce-8957-028501e21bb4)

### 6.4 Post Card
![image](https://github.com/user-attachments/assets/e00fd3ed-2702-43c0-9451-f86ca0c6eabc)

### 6.5 Profile
![image](https://github.com/user-attachments/assets/efa797f7-9057-47ce-a62a-e09f574fa379)

### 6.6 Saved
![image](https://github.com/user-attachments/assets/a8bf95a8-9961-4afb-bc5d-71f2018c6b79)

### 6.7 Chat
![image](https://github.com/user-attachments/assets/7d6d11a9-3edd-4b7b-a20c-8b4830e1a1cd)

---

## 7. Video

Link: https://youtu.be/gY0QgJzMZSM

---

## 9. Corporate Image

Slogan "Hecho para estudiantes, pensado para ti, JSEAFIT"

Logo: 

![Captura de pantalla 2025-04-24 102341](https://github.com/user-attachments/assets/6e75d8ed-4343-448a-936f-f9bdef53defe)

Capturas de la integración

![Captura de pantalla 2025-04-24 103226](https://github.com/user-attachments/assets/fb0fb6d0-e2bc-48e0-b79f-3a28e202b563)
![Captura de pantalla 2025-04-24 103051](https://github.com/user-attachments/assets/f9c89f5a-33f3-4a58-a3e7-119ecb4f1fc3)
![Captura de pantalla 2025-04-24 102947](https://github.com/user-attachments/assets/a92c0542-5fe5-4a6c-8a15-8266610cba13)


## 10. Repository

Currently, all the branches uploaded by all of us are in this same GitHub organization, each person has their own branch.

![image](https://github.com/user-attachments/assets/872e27eb-096d-45b1-8eb3-5c3f71cf774c)


*This specification will be updated iteratively as the project progresses and new requirements or adjustments are identified based on emerging needs.*



