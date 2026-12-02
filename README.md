# Student Details App

A full-stack learning project for managing student records through a React interface and a Spring Boot REST API.

## Technology stack

React 18, Material UI; Java 17, Spring Boot 3.1.2, Spring Data JPA and MySQL.

## Architecture

```text
student-system-frontend → REST controller → service → repository → MySQL
```

- [Backend](Student-System): controller, service and persistence layers.
- [Frontend](student-system-frontend): React application.

## REST API

- POST /student/add — save a student
- GET /student/getAll — list students

## Local setup

Prerequisites: Java 17, Node.js/npm and a running MySQL instance. Create the database `Full Stack` or override the datasource URL. Set your own database credentials using Spring Boot environment variables; do not reuse or commit passwords.

From the repository root, in separate terminals:

```bash
cd Student-System
bash mvnw spring-boot:run
```

```bash
cd student-system-frontend
npm ci
npm start
```

The frontend normally runs on port 3000 and Spring Boot on port 8080. Check local configuration if these differ.

## Screenshots

![Application screenshot](Sample-UI-1.PNG)

## Verification and limitations

Backend test command: `bash mvnw test` from the backend directory. Frontend build: `npm run build` from the frontend directory. These commands have not been executed as part of this documentation update. Review database credential handling, validation and error handling before deployment.

## License

See [LICENSE](LICENSE).
