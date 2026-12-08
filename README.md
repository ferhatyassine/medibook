# MediBook, medical appointment management

MediBook is a **Jakarta EE 10** web application that manages a clinic's appointments:

- **patients** book a time slot with a doctor and track their requests;
- **doctors** set their availability, confirm appointments and write consultation reports;
- the **administrator** manages doctors and specialties, and views statistics.

This educational project covers the main building blocks of Jakarta EE: JSF (with PrimeFaces), CDI, EJB, JPA, JAX-RS, Bean Validation and Servlet filters.

---

## Table of contents

1. [Features](#features)
2. [Technologies](#technologies)
3. [Quick start](#quick-start)
4. [Demo accounts](#demo-accounts)
5. [Project structure](#project-structure)
6. [Detailed documentation](#detailed-documentation)

---

## Features

| Role | Features |
|---|---|
| Visitor | Home page, patient account registration, login |
| Patient | 3-step booking (specialty → doctor → date and time slot), list of their appointments, cancellation, reading the consultation report |
| Doctor | Schedule, accepting or declining requests, entering the consultation (notes and prescription), managing weekly availability |
| Admin | Dashboard (statistics), doctor management, specialty management |
| REST API | Specialties, doctors, free time slots and statistics in JSON |

Business rules enforced on the server side:

- an appointment lasts **30 minutes** and must fall within one of the doctor's availability periods;
- a slot that is already booked (pending, confirmed or completed) is no longer offered;
- you cannot book in the past or have two appointments at the same time;
- two availability periods of the same doctor cannot overlap;
- the appointment lifecycle is controlled: `EN_ATTENTE → CONFIRME → TERMINE` (pending → confirmed → completed), or `REFUSE` / `ANNULE` (declined / cancelled).

## Technologies

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Platform | Jakarta EE 10 |
| User interface | Jakarta Faces (JSF) 4 and PrimeFaces 14 |
| Business logic | EJB `@Stateless` / `@Singleton` and CDI |
| Persistence | JPA 3.1 (EclipseLink, provided by Payara) |
| Database | Embedded H2, no installation needed (MySQL or PostgreSQL also supported) |
| API | JAX-RS and JSON-B |
| Security | Servlet filter and passwords hashed with PBKDF2 |
| Server | Payara Micro 6 (or Payara Server) |
| Build and tests | Maven, JUnit 5 |

## Quick start

**Prerequisites:** JDK 17 and Maven 3.8 or later. IntelliJ IDEA already ships with Maven.

```bash
# 1. Go to the project folder
cd medibook

# 2. Compile, test, then run the application on Payara Micro
mvn clean package payara-micro:start
```

On the first run, Maven downloads the dependencies and Payara Micro, which takes a few minutes. Then wait for the `Payara Micro ... ready` message in the console and open:

- the application: **http://localhost:8080/medibook/**
- the REST API: http://localhost:8080/medibook/api/specialites

To stop the server, press `Ctrl + C` in the terminal.

To run the application from an IDE, see [docs/IDE.md](docs/IDE.md). For other deployment options (Payara Server, MySQL), see [docs/INSTALLATION.md](docs/INSTALLATION.md).

## Demo accounts

These accounts are created automatically at startup by the `DonneesDemo` class:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@medibook.com` | `admin123` |
| Doctor (General medicine) | `medecin@medibook.com` | `medecin123` |
| Doctor (Cardiology) | `dr.mohamed@medibook.com` | `medecin123` |
| Doctor (Dermatology) | `dr.yacf@medibook.com` | `medecin123` |
| Doctor (Pediatrics) | `dr.med@medibook.com` | `medecin123` |
| Patient | `patient@medibook.com` | `patient123` |

> With the default configuration (`drop-and-create`), the database is reset on every restart.

## Project structure

```
medibook/
├── pom.xml                         Maven configuration (dependencies, plugins)
├── README.md                       This file
├── docs/                           Detailed documentation
└── src/
    ├── main/
    │   ├── java/com/medibook/
    │   │   ├── model/              JPA entities (Utilisateur, Patient, Medecin, RendezVous...)
    │   │   ├── metier/             Pure logic with no dependencies (time slot calculation)
    │   │   ├── service/            EJBs: business rules and transactions
    │   │   ├── securite/           Password hashing, session, access filter
    │   │   ├── web/                JSF beans (page controllers)
    │   │   ├── rest/               REST API (JAX-RS resources + DTOs)
    │   │   └── config/             Demo data
    │   ├── resources/META-INF/
    │   │   └── persistence.xml     JPA configuration
    │   └── webapp/
    │       ├── WEB-INF/            web.xml, beans.xml, faces-config.xml, page template
    │       ├── resources/css/      Stylesheet
    │       ├── patient/            Patient pages
    │       ├── medecin/            Doctor pages
    │       ├── admin/              Administrator pages
    │       └── *.xhtml             Public pages (home, login, registration)
    └── test/java/                  JUnit 5 unit tests
```

## Detailed documentation

The detailed documentation is written in French.

| Document | Content |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Layered architecture, data model, booking flow |
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Installation, running, Payara Server, MySQL and PostgreSQL, common issues |
| [docs/IDE.md](docs/IDE.md) | Choosing and configuring an IDE (IntelliJ IDEA, Eclipse, NetBeans) |
| [docs/API.md](docs/API.md) | REST API documentation with examples |
| [docs/GUIDE-UTILISATEUR.md](docs/GUIDE-UTILISATEUR.md) | User guide, role by role |
| [docs/TESTS.md](docs/TESTS.md) | Unit tests and manual test scenario |
| [docs/requetes-api.http](docs/requetes-api.http) | Ready-to-run requests for IntelliJ IDEA |

## Possible improvements

- Replace the custom filter with **Jakarta Security** (`@CustomFormAuthenticationMechanismDefinition`).
- Send a confirmation **email** with Jakarta Mail.
- Secure the REST API with **JWT** tokens (MicroProfile JWT is included in Payara).
- Add **integration tests** with Arquillian or Testcontainers.
- Manage database migrations with **Flyway**.
- Package the application as a **Docker** image (`payara/micro`).

## Author

Project by **Mohamed Yassine Ferhat**, released under the MIT license (see [LICENSE](LICENSE)).
