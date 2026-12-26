
# ClearPath — Student Clearance Management System

**A web-based student clearance interface designed to organise and simplify institutional clearance processes.**

ClearPath is a student clearance management system prototype developed to explore how academic institutions can organise student clearance activities through a centralised digital interface.

Traditional clearance processes can involve several offices, repeated paperwork, document submissions and manual follow-ups. ClearPath explores a more structured approach by organising clearance activities into distinct institutional categories and providing students with dedicated interfaces for submitting clearance information.

The project demonstrates the design of an academic administration workflow, responsive web interfaces, form handling and the organisation of student-facing clearance activities.

## Live Demo

**Application:** https://studentclearance.netlify.app/

**Source Code:** https://github.com/FaymusMike/studentClearance

## Project Objectives

ClearPath explores how a digital clearance interface can help institutions:

- Organise different categories of student clearance.
- Provide students with structured clearance forms.
- Reduce dependence on scattered paper-based submission processes.
- Present clearance information through a consistent interface.
- Create a foundation for future departmental review and approval workflows.

## Current Application Areas

### 1. Student Access Interface

Provides a login and registration interface intended to introduce students to the clearance application.

### 2. Clearance Categories

The application separates clearance activities into four institutional categories:

- **Academic Clearance:** An interface for submitting academic clearance information and supporting documents.
- **Departmental Clearance:** A dedicated departmental clearance form.
- **Faculty Clearance:** An interface for faculty-level clearance information.
- **Financial Clearance:** A dedicated financial clearance interface.

### 3. Document Selection

The clearance forms provide file-selection controls for supporting documents, including common image, Word document and PDF formats.

### 4. Clearance Status Interface

The application includes a status presentation area showing clearance status and submission-related information.

### 5. Navigation and User Interface

The application uses separate pages for the different clearance areas, with a consistent navigation structure and responsive Bootstrap components.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling |
| JavaScript | Client-side interactions and form handling |
| Bootstrap 5 | Responsive layout and interface components |
| MySQL2 | Database connectivity dependency present in the repository |
| Node.js | JavaScript runtime relevant to the database configuration |

**Implementation note:** The current repository snapshot does not establish a fully connected production backend. The MySQL configuration and client-side authentication interface should not be interpreted as proof of operational server-side authentication or database persistence.

## Application Structure

The repository includes:

- `index.html` — Login and registration interface.
- `academic-clearance.html` — Academic clearance interface.
- `departmental-clearance.html` — Departmental clearance interface.
- `faculty-clearance.html` — Faculty clearance interface.
- `financial-clearance.html` — Financial clearance interface.
- `clearance-section.html` — Overview of the clearance categories.
- `my-portal.html` — Student portal interface.
- `css/` — Application styling.
- `js/main.js` — Client-side login, registration and logout interactions.
- `database.js` — MySQL connection configuration.

## Running the Project Locally

### Prerequisites

- Git
- A modern web browser
- Visual Studio Code or another code editor
- A local development server

### Clone the repository

```bash
git clone https://github.com/FaymusMike/studentClearance.git
```

### Enter the project directory

```bash
cd studentClearance
```

### Start a local server

For example, with Python:

```bash
python -m http.server 8000
```

Open the application at:

```text
http://localhost:8000
```

The current frontend can be explored independently. A working backend and secure authentication service would need to be implemented before operational institutional use.

## Engineering Considerations

The project provides a foundation for further development in:

- Server-side authentication and authorisation.
- Student and administrative role management.
- Persistent clearance submissions.
- Departmental approval and rejection workflows.
- Secure document storage.
- Clearance history and audit trails.
- Institutional reporting and notifications.

## Security and Usage Notice

ClearPath is a development prototype and should not be used to process real student records or confidential institutional documents in its current state.

Production use would require secure authentication, server-side validation, protected document storage, database access controls and appropriate privacy safeguards.

## About the Developer

**Michael Adedeji Fayoyiwa**

Frontend Software Engineer

React.js | JavaScript | Business Workflow Applications | AI-Integrated Web Applications

- GitHub: https://github.com/FaymusMike
- LinkedIn: https://www.linkedin.com/in/michael-adedeji-fayoyiwa/

---

*ClearPath is an independently developed software project and is not presented as an officially adopted institutional system.*
