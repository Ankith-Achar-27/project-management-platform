# Project Management Platform

A full-stack project management platform designed to help teams organize projects, manage tasks, track progress, and collaborate in real time.

Built using **HTML, CSS, JavaScript, Node.js, Express.js, PostgreSQL, and Socket.IO**.

> **Status:** Under Development 🚧

## Overview

The Project Management Platform aims to simplify team collaboration and project tracking through an interactive Kanban board and centralized project dashboard.

Users will be able to create projects, manage tasks, assign responsibilities, track progress, and receive real-time updates when team members make changes.

## Planned Features

- **User Authentication:** Secure registration and login.
- **Project Management:** Create, update, and manage projects.
- **Task Management:** Create, assign, update, and delete tasks.
- **Kanban Board:** Organize tasks into customizable workflow stages.
- **Drag and Drop:** Move tasks between different Kanban columns.
- **Team Collaboration:** Add members and manage project roles.
- **Real-Time Updates:** Synchronize task changes using Socket.IO.
- **Dashboard:** Track project progress and task statistics.
- **Task Comments:** Communicate and collaborate on individual tasks.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API development |
| PostgreSQL | Relational database |
| Socket.IO | Real-time communication |
| Git & GitHub | Version control |

## Project Structure

```text
project-management-platform/
│
├── frontend/
├── backend/
├── database/
├── docs/
├── tests/
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/Ankith-Achar-27/project-management-platform.git
```

2. Navigate to the project directory:

```bash
cd project-management-platform
```

3. Install backend dependencies:

```bash
cd backend
npm install
```

4. Configure your environment variables using the `.env.example` file.

5. Configure your PostgreSQL database.

6. Start the development server once the backend setup is complete.

## Development Roadmap

- [ ] Initialize project structure.
- [ ] Design frontend dashboard.
- [ ] Develop Kanban board interface.
- [ ] Implement JavaScript interactions.
- [ ] Set up Express.js backend.
- [ ] Design PostgreSQL database schema.
- [ ] Implement user authentication.
- [ ] Develop project and task management APIs.
- [ ] Integrate frontend with backend.
- [ ] Implement drag-and-drop functionality.
- [ ] Integrate Socket.IO for real-time collaboration.
- [ ] Write tests and fix bugs.
- [ ] Deploy the application.

## Future Improvements

- Real-time notifications.
- Activity tracking and audit logs.
- Advanced task filtering and search.
- Role-based access control.
- Project analytics and reporting.

## Author

**Ankith H S**

[GitHub](https://github.com/Ankith-Achar-27)

---

*This project is being developed as a hands-on full-stack development project to explore frontend development, backend engineering, relational database design, and real-time web applications.*