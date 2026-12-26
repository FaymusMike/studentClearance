
# ClearPath — Student Clearance Management System

<p align="center">
  <img src="https://img.shields.io/badge/PRODUCT-EDUCATION%20TECHNOLOGY-173B67?style=for-the-badge" alt="Education Technology" />
  <img src="https://img.shields.io/badge/INTERFACE-RESPONSIVE%20WEB-1677B8?style=for-the-badge" alt="Responsive Web" />
  <img src="https://img.shields.io/badge/STATUS-PROTOTYPE-D69E2E?style=for-the-badge" alt="Prototype" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/MySQL-SCHEMA%20DESIGN-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL schema" />
</p>

<p align="center">
  <strong>A digital approach to organising student clearance workflows and institutional administrative processes.</strong>
</p>

<p align="center">
  <a href="https://studentclearance.netlify.app/">Live Application</a> •
  <a href="https://github.com/FaymusMike/studentClearance">Source Repository</a> •
  <a href="https://www.linkedin.com/in/michael-adedeji-fayoyiwa/">Developer Profile</a>
</p>

---

## 01. Project Overview

**ClearPath** is a student clearance management system prototype developed to explore how educational institutions can organise student clearance activities through a centralised digital interface.

In many academic environments, clearance involves several administrative units. Students may need to obtain confirmation from academic departments, faculty offices, financial units and other institutional offices before completing a clearance process.

When these activities are handled through disconnected paper forms and manual follow-ups, students may find it difficult to understand what remains outstanding, where to submit information and which administrative unit is responsible for a particular stage.

ClearPath explores a more structured approach.

The application organises clearance activities into dedicated institutional categories, provides student-facing forms and presents a consistent navigation experience across the different clearance areas.

The project focuses on the design of the digital workflow, the organisation of institutional information and the user experience of a multi-stage administrative process.

> **Project classification:** ClearPath is an independently developed frontend prototype. The current repository does not establish a fully operational institutional clearance backend or persistent approval workflow.

## 02. The Problem & Product Opportunity

Student clearance is not a single action. It is a process involving multiple institutional responsibilities and information requirements.

A student may need to:

- Confirm academic obligations.
- Obtain departmental clearance.
- Complete faculty-level requirements.
- Resolve financial obligations.
- Provide supporting documents.
- Track the progress of clearance activities.

A well-designed digital clearance solution should make these requirements understandable and accessible without forcing students to navigate unrelated administrative processes.

ClearPath explores this opportunity through a modular interface.

### Product objectives

| Objective | Intended value |
|---|---|
| Centralised clearance access | Bring different clearance areas into one interface |
| Structured submission forms | Standardise information presented to students |
| Document selection | Allow supporting documents to be selected for submission workflows |
| Status visibility | Present clearance-related status information |
| Modular administration | Separate academic, departmental, faculty and financial processes |
| Extensibility | Provide a foundation for future backend integration |

## 03. Application Modules

### 3.1 Student Access & Account Interface

The application provides login and registration interfaces intended to introduce users to the clearance system.

The interface includes:

- Username and password fields.
- User-type selection.
- Login and signup tabs.
- User-facing dashboard navigation.
- Logout interaction.

The current authentication interaction is a frontend demonstration. It stores the entered username in browser local storage and uses it for interface navigation; it does not authenticate users against a secure server.

### 3.2 Academic Clearance

The academic clearance interface provides fields for:

- Student full name.
- Student identification number.
- Academic programme.
- Supporting document selection.

The form accepts image, Word document and PDF file selections and provides a document-type description field for each selected file.

The interface also presents a clearance status panel with submission-date and last-updated fields.

### 3.3 Departmental Clearance

A separate departmental clearance interface provides a dedicated space for department-level clearance information.

This separation makes it possible to model departmental requirements independently from other institutional clearance categories.

### 3.4 Faculty Clearance

The faculty module provides a separate interface for faculty-level clearance activities.

The modular approach allows each institutional unit to have its own form and information requirements.

### 3.5 Financial Clearance

The financial clearance area is presented as a distinct clearance category.

This allows financial obligations to be considered separately from academic, departmental and faculty processes.

### 3.6 Clearance Overview & Navigation

The application includes a clearance-section overview and dedicated pages for individual clearance categories.

The navigation structure helps users move between the different parts of the application.

### 3.7 Student Portal Interface

A student portal page is included as part of the application structure.

The current portal login interaction is a demonstration interface; the repository does not establish an operational connection to an external student information system.

## 04. User Experience & Workflow Design

The application is organised around a simple user journey: access the platform, identify the relevant clearance category, provide the required information and review the status presentation.

```mermaid
flowchart TD
    A([Open ClearPath]) --> B[Student Access Interface]
    B --> C[User Dashboard]
    C --> D[Clearance Overview]
    D --> E{Select Clearance Unit}
    E --> F[Academic Clearance]
    E --> G[Departmental Clearance]
    E --> H[Faculty Clearance]
    E --> I[Financial Clearance]
    F --> J[Enter Required Information]
    G --> J
    H --> J
    I --> J
    J --> K[Select Supporting Documents]
    K --> L[Review Form]
    L --> M[Demonstration Submission Response]
    M --> N[Display Status Information]
```

### UX considerations

The interface separates the clearance categories rather than placing every institutional requirement on one long form.

This approach supports:

- Clearer task boundaries.
- More understandable navigation.
- Reduced cognitive load.
- Better organisation of institutional requirements.
- A foundation for role-specific dashboards.

A production version should extend this approach with accessible form validation, clear progress indicators, error recovery and contextual instructions.

## 05. Application Architecture

The current repository is primarily a static, browser-based frontend.

```mermaid
flowchart TB
    U[Student / Administrator] --> UI[HTML Pages]
    UI --> BS[Bootstrap Components]
    UI --> JS[JavaScript Interactions]
    JS --> LS[Browser Local Storage]
    JS --> FORMS[Clearance Form Interfaces]
    FORMS --> STATUS[Client-Side Status Presentation]
    DB[(Proposed MySQL Database Schema)]
    DB -. Future Backend Integration .-> API[Server-Side Application]
    API -. Future Integration .-> FORMS
```

The diagram distinguishes the implemented browser-side experience from the proposed database architecture.

The repository contains a MySQL schema artefact describing users, clearance stages and documents. However, the existence of a schema and database connection configuration does not establish a complete working backend.

## 06. Technology Stack

| Technology | Role in the project |
|---|---|
| HTML5 | Structure of the application pages |
| CSS3 | Custom visual styling |
| JavaScript | Form interactions, navigation and browser-side behaviour |
| Bootstrap 5 | Responsive layouts, navigation and UI components |
| MySQL schema | Initial relational data model for users, clearance stages and documents |
| Node.js / MySQL2 dependency | Database connectivity components present in the repository |
| Netlify | Static frontend deployment |

## 07. Repository Structure

```text
studentClearance/
│
├── index.html
├── user-dashboard.html
├── admin-dashboard.html
├── my-portal.html
│
├── clearance-section.html
├── academic-clearance.html
├── departmental-clearance.html
├── faculty-clearance.html
├── financial-clearance.html
│
├── css/
│   └── styles.css
│
├── js/
│   └── main.js
│
├── image/
│   ├── school-logo.jpeg
│   ├── clearance-image.jpeg
│   ├── academic.jpeg
│   ├── departmental.jpeg
│   ├── faculty.jpg
│   ├── financial.png
│   └── ...
│
├── database.js
├── testConnection.js
├── student_clearance_system_schema.sql
└── student_clearance_system.mwb
```

## 08. Local Setup

### Prerequisites

- Git
- A modern web browser
- Visual Studio Code or another code editor
- Python or another local static web server

### Clone the repository

```bash
git clone https://github.com/FaymusMike/studentClearance.git
```

### Navigate to the project

```bash
cd studentClearance
```

### Start a local development server

```bash
python -m http.server 8000
```

Open the application:

```text
http://localhost:8000
```

The current frontend can be explored without connecting a database.

### Backend development note

The repository includes a MySQL schema and database configuration artefacts. A complete backend would still need to be designed and implemented, including secure authentication, API endpoints, data validation and document handling.

Do not use the existing database configuration as a production credential source.

## 09. Current Implementation Boundaries

ClearPath is a prototype, and its current implementation should be understood accurately.

| Area | Current implementation |
|---|---|
| Login | Client-side demonstration |
| Registration | Client-side success interaction |
| User roles | Interface-level selection and navigation |
| Clearance forms | Form interfaces and client-side interactions |
| Document selection | Browser file-selection controls |
| File persistence | Not established |
| Clearance submission | Demonstration response, not verified server persistence |
| Approval workflow | Not established |
| MySQL integration | Schema and connection artefacts present; complete backend not established |
| Student portal integration | Placeholder interaction |

### Production development requirements

A deployable institutional solution would require:

1. Secure server-side authentication.
2. Verified student identity and institutional records.
3. Role-based permissions for students, departments, faculties and administrators.
4. Persistent clearance submission records.
5. Document storage with controlled access.
6. Approval, rejection and resubmission workflows.
7. Clearance history and audit logging.
8. Notifications and reminders.
9. Administrative reporting.
10. Backup, recovery and privacy controls.

## 10. Security & Data Protection

The application should not be used to process real student records or confidential institutional documents in its current form.

The repository contains a database configuration file with a committed database credential. Treat that credential as exposed: rotate it if it is still active, remove it from the source and clean the Git history where appropriate.

A future backend should also enforce:

- Server-side input validation.
- Password hashing and secure session management.
- Institutional role permissions.
- Restricted database access.
- Secure document storage.
- File-type and file-size validation.
- Audit trails for administrative changes.
- Appropriate retention and deletion policies.

## 11. Future Development Roadmap

| Development area | Proposed improvement |
|---|---|
| Authentication | Secure student and staff account management |
| Student records | Integration with an institutional student database |
| Workflow engine | Multi-stage clearance approval |
| Staff dashboard | Departmental and faculty review queues |
| Document management | Secure upload, review and retrieval |
| Notifications | Email and in-app status notifications |
| Reporting | Clearance completion analytics |
| Auditability | Timestamped activity and approval history |
| UX | Guided progress, accessible forms and responsive dashboards |
| Integrations | Student information and financial management systems |

## 12. Project Ownership & Collaboration

ClearPath is an independently developed software project by **Michael Adedeji Fayoyiwa**.

The repository is publicly available for professional demonstration and technical review. Public visibility does not automatically grant permission to copy, redistribute, rebrand, modify for commercial deployment or otherwise reuse the project.

I welcome opportunities to contribute to further development, improve the architecture, extend the workflow, or adapt the platform to suitable educational and institutional requirements.

For permission to reuse or adapt this project, or to discuss collaboration, custom development and improvements, please contact the developer.

Where reuse is authorised, appropriate attribution to the original developer is appreciated.

## 13. About the Developer

**Michael Adedeji Fayoyiwa**

Frontend Software Engineer | React.js & JavaScript | AI-Integrated & Security-Focused Web Applications

- GitHub: https://github.com/FaymusMike
- LinkedIn: https://www.linkedin.com/in/michael-adedeji-fayoyiwa/
- Email: fayosmichael@gmail.com

---

<p align="center">
  <strong>Designing more organised digital workflows for education and institutional administration.</strong>
</p>
