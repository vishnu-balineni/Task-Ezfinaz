# Ezfinanz — Loan Origination System (LOS)

A full-stack loan origination and servicing application with a Java Spring Boot backend and a React + Vite frontend. This repository contains the backend service (Maven/Spring Boot) and the frontend UI (React, TypeScript, Vite, Tailwind).

## Features
- Loan application intake and verification flows
- KYC document handling and selfie verification
- Admin portal for application review and disbursements

## Tech stack
- Backend: Java, Spring Boot, Maven
- Frontend: React, TypeScript, Vite, Tailwind CSS

## Development

Backend (from repository root):

```bash
cd Backend
mvn spring-boot:run
```

If you prefer to build a jar first:

```bash
cd Backend
mvn clean package
java -jar target/*.jar
```

Frontend:

```bash
cd Frontend
npm install
npm run dev
```

## Build & Deploy
- Build backend with Maven and containerize using the provided `Dockerfile` in `Backend/` if needed.
- Build frontend for production with `npm run build` inside `Frontend/`.

## Environment
- Configure any required environment variables in `Backend/src/main/resources/application.properties` or via your deployment environment.

## Notes
- The `Backend/target/` folder contains generated build artifacts and should not be committed. Use `.gitignore` to keep build outputs local.

## Contributing
- Open an issue or submit a PR for changes. Keep commits focused and include tests when applicable.

---
Updated to reflect project purpose and quickstart instructions.
