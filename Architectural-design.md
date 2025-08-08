# Architecture Design

## Table of Contents

1. [Scope](#scope)  
  1.1 [MVP Features](#mvp-features)  
  1.2 [Out-of-scope for MVP](#out-of-scope-for-mvp)

2. [System Dimensions and Non-Functional Requirements](#system-dimensions-and-non-functional-requirements)  
  2.1 [Expected Usage](#expected-usage)  
  2.2 [Performance & Availability](#performance--availability)  
  2.3 [Security Requirements](#security-requirements)  
  2.4 [Usability & Accessibility](#usability--accessibility)  
  2.5 [Maintainability & Scalability](#maintainability--scalability)

3. [Domain Modeling](#domain-modeling)  
  3.1 [Main Entities](#main-entities)  
  3.2 [Relationships](#relationships)  
  3.3 [Class Diagram](#class-diagram)  
  3.4 [Entity-Relationship Diagram](#entity-relationship-diagram)

4. [Component Description](#component-description)  
  4.1 [Frontend (Presentation Layer)](#frontend-client-web)  
  4.2 [Backend (Business Logic Layer)](#backend-api-server)  
  4.3 [Database Layer](#database)  
  4.4 [External Services](#external-services)

5. [System Architecture Diagram and Justification](#system-architecture-diagram-and-justification)  
  5.1 [Component Diagram](#component-diagram)  
  5.2 [Architecture Overview](#architecture-overview)  
  5.3 [Justification](#justification)
---

## Scope

### MVP Features

This MVP implements an internal LinkedIn-style platform for the professors in Universidad EAFIT, designed specifically for students and professors. It includes:

- **User Authentication (Students and Professors)**  
  The system provides a secure login and registration mechanism.  
  - **Professors** register using their "CC" and EAFIT id to validate their affiliation.  
  - **Students** register using their EPIK ID, selecting their career and current semester. (If the platform has access to the EAFIT DB, just with the EPIK ID), this ID alone would be sufficient to fetch and validate the student's name, career, and current semester automatically — eliminating the need for manual input.   
  Authentication ensures role-based access: professors can edit their profile; students can browse and search; admins can view analytics.

- **Creation and Visualization of Professor Profiles**  
  Professors can build detailed academic profiles including:  
  - Full name and photo  
  - Subjects taught (with type: NFI, elective, or program)  
  - Semester placement of each subject - If apply 
  - Professional and academic experience  
  - A self-description or bio  
  - Link to Microsoft Teams or email for direct contact  
  Students and professors can view these profiles via a user-friendly interface and explore them using various filters.

- **Filters and Semantic Search for Students**  
  Students can:  
  - Filter professors by subject, type (NFI/elective/program), career, semester, or experience.  
  - Use a natural language search bar (e.g., "professor with experience in software architecture teaching 4th semester electives").  
  The backend uses OpenAI embeddings to match search queries against the AI-generated summaries, delivering highly relevant results even for complex queries.

- **AI-Generated Summaries of Professor Profiles**  
  Instead of writing their own bios, professors can enter structured data (experience, studies, subjects) and the system automatically generates a readable, professional summary using GPT-4o.  
  This improves consistency across profiles and provides students with an easier way to understand a professor's background.

- **Admin Dashboard with Usage Metrics**  
  A dedicated admin-only interface displays key metrics using interactive charts:  
  - Most viewed professors  
  - Popular subjects and careers  
  - Most common search queries  
  - Underrepresented areas (e.g., subjects with no registered professors)  
  This data helps EAFIT administrators make informed academic decisions

### Out-of-scope for MVP

The MVP focuses on core academic exploration and professor discovery, excluding social features, comments, or real-time chat for now.

---

## System Dimensions and Non-Functional Requirements

### Expected Usage

- ~900 professors, ~8000–10000 students (No including graduated students who want to look for professors)
- Peak usage: start of each academic semester
- Estimated: 50–100 requests/min during peaks

### Performance & Availability

- REST API response time: les than 300ms

### Security Requirements

- Institucional use
- JWT-based authentication
- Role-based access control (Student, Professor, Admin)

### Usability & Accessibility

- Responsive design
- Simple and clean UI
- Accessible from desktop and mobile devices (web)

### Maintainability & Scalability

- Modular architecture
- PostgreSQL allows cloud scaling

---

## Domain Modeling

This section describes the main entities that define the business domain and support the proposed solution for the professor discovery platform.

### Main Entities

`Student`
Represents a university student using the platform to search and connect with professors. Students authenticate using their `epik_id`.

- **Attributes**:
  - `id`: Unique identifier.
  - `name`: Full name of the student.
  - `epik_id`: Academic identifier (EAFIT).
  - `program`: Academic program or major.
  - `semester`: Current academic semester.
- **Responsibilities**:
  - Search for professors using filters or keywords.
  - View professor profiles.
  - Automatically generate `SearchLog` entries upon viewing a profile.

---

`Professor`
Represents a professor who can offer classes or academic support. Professors can create and manage their profile and be associated with multiple subjects.

- **Attributes**:
  - `id`, `name`, `document_id`: Basic identity attributes.
  - `description`: Short bio or presentation.
  - `experience`: Academic or professional experience.
  - `schedule`: Available schedule in JSON format.
  - `photo_url`, `teams_link`: Profile photo and contact link.
- **Responsibilities**:
  - Manage their own profile (CRUD operations).
  - Link to one or more `Subject` entries.
  - Be searchable and viewable by students.

---

`Subject`
Represents an academic subject/course. A subject can be taught by one or multiple professors.

- **Attributes**:
  - `id`: Unique subject identifier.
  - `title`: Subject name.
  - `type`: Enum (`core`, `elective`, `NFI`).
  - `program`: Related academic program(s).
  - `semester`: Suggested academic level.
- **Responsibilities**:
  - Be linked to professors via `ProfessorSubject`.

---

`SearchLog`
Captures every interaction where a student views a professor profile. This is key for analytics and usage tracking.

- **Attributes**:
  - `id`: Unique log identifier.
  - `timestamp`: Date and time of the event.
  - `student_id`: Foreign key to the student.
  - `professor_id`: Foreign key to the viewed professor.
- **Responsibilities**:
  - Track platform usage.
  - Feed data to analytics tools and dashboards.
  - Determine the most viewed professors and associated subjects.

---

`ProfessorSubject`
Intermediate table for the many-to-many relationship between professors and subjects.

- **Attributes**:
  - `id`: Unique identifier.
  - `professor_id`: FK to the professor.
  - `subject_id`: FK to the subject.
- **Responsibilities**:
  - Enable multiple professors to be linked to the same subject.

---

`Admin`
Represents a system administrator who monitors platform usage and accesses detailed metrics via the dashboard.

- **Attributes**:
  - `id`: Unique identifier.
  - `email`: Admin email.
  - `role`: Role or permission level.
- **Responsibilities**:
  - View dashboard with key analytics.
  - Retrieve:
    - Most viewed professors.
    - Most viewed subjects.
    - Student distribution by program.
    - Student distribution by semester.

### Relationships

The entities are connected through the following relationships:
- Students can view multiple Professor profiles (one-to-many via SearchLog)
- Professors can teach multiple Subjects (many-to-many via ProfessorSubject)
- Each SearchLog entry connects one Student to one Professor
- Admins can access all analytics data across the system

### Class Diagram
![Class Diagram](https://github.com/user-attachments/assets/0a309ff6-6a5c-41ac-869d-af20d4110b7b)

### Entity-Relationship Diagram
![Entity-Relationship Diagram](https://github.com/user-attachments/assets/30b0573d-dd50-48b1-81e4-c107def457da)

## Component Description

## Stack
![stack](https://github.com/user-attachments/assets/0b0c7eb3-4c4b-436e-a3ac-3fd0cbe8a89b)

The system is structured into modular components that work together to deliver the platform's functionality. Each component is responsible for a specific role and communicates with others through well-defined interfaces. Below is a description of the main components and the technologies used to implement each one.

### Frontend (Client Web)

- **Technology Stack**: HTML, CSS, JavaScript, Bootstrap 5
- **Description**: This is the user interface that allows students, professors, and administrators to interact with the system. It provides:
  - Registration and login screens
  - Professor profile browsing and search
  - Access to the admin dashboard
- **Communication**: Connects to the backend through RESTful API calls.

### Backend (API Server)

- **Technology Stack**: Node.js with Express.js
- **Description**: The backend handles the application logic, data processing, and serves as an interface between the frontend and the database. It exposes RESTful APIs to:
  - Authenticate users (login/registration)
  - Create, read, update, and delete professor and subject profiles
  - Perform search queries and log search activity
  - Provide analytics data for the admin dashboard
  - Communicate with external AI services to generate profile summaries

### Database

- **Technology Stack**:
  - PostgreSQL for production
  - SQLite for local development and testing
- **Description**: Stores structured information about students, professors, subjects, search logs, and admin analytics. Ensures data integrity and supports relational queries.

### External Services

External AI services are integrated to enhance the platform's capabilities:
- OpenAI GPT-4o for generating professor profile summaries
- OpenAI Embeddings for semantic search functionality

### Layered Architecture
![Architecture](https://github.com/user-attachments/assets/ef11886d-3bde-4d0f-ae90-1c1fd6abca29)

## System Architecture Diagram and Justification

### Component Diagram
![Component Diagram](https://github.com/user-attachments/assets/b229194c-35a4-4bef-bc61-848bbc24addc)

### Architecture Overview

The proposed system architecture follows a classic layered MVC model with a modular structure composed of frontend, backend, database, and external AI services. The solution is implemented using a RESTful API that separates the client logic from the server-side logic, promoting scalability and maintainability.

### Justification

- **Modularity and Separation of Concerns**: Each component handles a specific responsibility: the frontend handles user interaction, the backend manages logic and data, and the database stores structured information. This separation improves code maintainability and testability.

- **RESTful Communication**: Using RESTful APIs ensures interoperability between modules and allows future integration with mobile apps or third-party services, aligned with long-term scalability goals.

- **Technology Stack Alignment**:
  - **Frontend**: Lightweight and responsive technologies (HTML, CSS, JS, Bootstrap 5) allow fast development and good UX across devices.
  - **Backend**: Express.js provides a fast, minimal, and flexible framework for building APIs and handling business logic.
  - **Database**: PostgreSQL ensures robust data integrity, ACID compliance, and flexibility for complex queries.

- **Performance and Analytics (NFR)**: By using a dedicated SearchLog entity and analytical endpoints, the system enables efficient tracking of user behavior (e.g., most-viewed professors, top subjects), fulfilling key non-functional requirements like observability and report generation.

This architecture ensures that the system is easy to scale, adaptable to changes, and maintainable by different development teams in the future.