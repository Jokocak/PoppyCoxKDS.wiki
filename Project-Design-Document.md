# Project Design Document (PDD)

_This document outlines the goals, features, architecture, and planning for the development of a full stack application._

---

## 1. Project Overview

**Project Name:**  
_Your app’s name here_

**Purpose:**  
_What problem does the app solve? Why is it useful?_

**Target Audience:**  
_Who are the intended users of the application?_

**Objectives:**  
- Build a full stack application with working CRUD functionality
- Practice frontend–backend integration
- Deploy the app and make it accessible to users
- Iterate with potential improvements or new features

---

## 2. Functional Requirements

**Core Features:**
- [ ] Feature 1 — _e.g., Create and manage recipes_
- [ ] Feature 2 — _e.g., User authentication_
- [ ] Feature 3 — _e.g., Order tracking_

**User Stories:**
- _As a user, I want to create and edit items so I can manage my data._
- _As a user, I want to search/filter data so I can find things easily._
- _As an admin, I want to delete invalid entries so the database stays clean._

---

## 3. System Architecture

**Overview:**  
_Description of the overall system (frontend, backend, database)._

**Architecture Diagram:**  
_(Insert image or link to diagram here)_

**Component Overview:**

| Layer       | Technology         | Purpose                        |
|-------------|--------------------|---------------------------------|
| Frontend    | AngularJS          | Handles UI and user interaction |
| Backend     | Spring Boot        | Handles business logic and APIs |
| Database    | MySQL              | Stores persistent data          |
| Hosting     | Railway, Vercel    | Deployment and delivery         |

---

## 4. Technology Stack

**Primary Tools & Technologies:**

| Category        | Tool / Tech        | Notes                           |
|------------------|---------------------|----------------------------------|
| Frontend         | AngularJS           | Data binding, routing, components |
| Backend          | Spring Boot         | REST API, service layer          |
| Database         | MySQL               | Relational DB with ER schema     |
| Hosting          | Railway, Vercel     | Free and fast deployment         |
| Dev Tools        | Git, Postman        | Version control and API testing  |

---

## 5. UI/UX Design

**Wireframes:**  
_Link to mockups or Figma designs if available._

**Navigation Flow:**
- Home
- View Items (List)
- Add / Edit Item (Form)
- View Details (Optional)

**Design Guidelines:**
- Clean and minimal layout
- Mobile responsive
- Consistent form design and feedback

---

## 6. Development Plan

**Folder Structure:**

project-root/
├── frontend/
├── backend/
├── database/
├── docs/
└── README.md


**Git Strategy:**
- Use `main` and `dev` branches
- Feature branches for each task
- Pull requests before merging to `main`

**Milestones:**
1. Set up backend with database connection
2. Build REST endpoints
3. Set up frontend with routing
4. Connect frontend to backend via API
5. Style and polish UI
6. Deploy and test

---

## 7. Testing Strategy

**Manual Testing:**
- Navigate through forms and buttons
- Submit API requests with valid and invalid data
- Check error messages and feedback

**(Optional) Automated Testing:**
- Backend: JUnit, Mockito
- Frontend: Jasmine, Cypress

---

## 8. Deployment Plan

**Frontend Deployment:**
- Platform: _Vercel or Netlify_
- Custom Domain: _Optional_

**Backend Deployment:**
- Platform: _Railway, Render, Fly.io_
- Connected to hosted database

**Database Hosting:**
- MySQL on Railway or PlanetScale

**Environment Configuration:**
- Use `.env` files for secrets
```env
DB_URL=...
API_KEY=...
```

---

## 9. Limitations & Future Enhancements

**Known Limitations:**
- No user roles or permissions implemented
- No email/password login or authentication
- No advanced filtering, sorting, or pagination
- Mobile responsiveness may be incomplete

**Planned Enhancements:**
- Add authentication using JWT or OAuth
- Add user roles (admin, editor, viewer)
- Implement pagination and filtering
- Improve accessibility and mobile responsiveness
- Add automated unit and integration tests
- Add audit logging or version history for changes

---

## 10. Appendix

- **GitHub Repository:** [Insert link to GitHub repository]
- **Live Demo:** [Insert deployment link]
- **API Documentation:** _Link to Swagger, Postman Collection, or Markdown-based spec_
- **ER Diagram:** _Insert diagram image or link here_
- **Other References:** _Links to external libraries, design inspiration, or docs you used_
