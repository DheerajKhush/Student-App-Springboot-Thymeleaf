<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:6C5CE7&height=170&section=header&text=Student%20Dashboard&fontColor=ffffff&fontSize=44&desc=Spring%20Security%2C%20OAuth2%20and%20JPA%20in%20a%20Thymeleaf%20admin%20app&descAlignY=65" alt="Student Dashboard" />

**A server-rendered admin dashboard for students, teachers and courses, with Google OAuth2 and role-based access, built on Spring Boot and Thymeleaf.**

![Java](https://img.shields.io/badge/Java-6C5CE7?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6C5CE7?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security_OAuth2-6C5CE7?style=flat-square&logo=springsecurity&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-6C5CE7?style=flat-square&logo=thymeleaf&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-6C5CE7?style=flat-square&logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-6C5CE7?style=flat-square)

</div>

<!-- > Screenshot: _placeholder - add dashboard and course-list captures here (`docs/dashboard.png`)._ -->

## Why this project

A compact reference for the data modelling and security pieces most business apps need: every JPA relationship type in one domain, form login plus Google sign-in side by side, and admin-only management screens.

## Features

- **Domain modelling**: students, teachers, courses and users covering one-to-many, many-to-one and many-to-many mappings.
- **Authentication**: form login with BCrypt-hashed passwords, plus Google OAuth2 sign-in.
- **Authorization**: `ADMIN` can manage everything; `USER` gets read access and a profile page.
- **CRUD UI**: Thymeleaf pages with modal add, edit and delete dialogs.
- **REST endpoints** behind the same pages, with custom exceptions for duplicate roll numbers, teachers and emails.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Java, Spring Boot, Spring MVC, Spring Data JPA |
| Security | Spring Security, OAuth2 client (Google) |
| View | Thymeleaf, plain CSS and JavaScript |
| Database | PostgreSQL (`studentDB.sql` schema dump included) |
| Tooling | Maven wrapper, Docker, GitHub Actions |

## Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#6C5CE7','primaryTextColor':'#fff','lineColor':'#6C5CE7'}}}%%
flowchart LR
  B[Browser] --> SEC{Spring Security<br/>form login or Google OAuth2}
  SEC --> C[Controllers<br/>student, teachers, course, users]
  C --> S[Service layer<br/>interfaces and impl]
  S --> R[JPA repositories]
  R --> DB[(PostgreSQL)]
  C --> T[Thymeleaf templates]
  T --> B
```

```mermaid
erDiagram
  TEACHER ||--o{ COURSE : teaches
  STUDENT }o--o{ COURSE : enrolls
```

## Routes

| Base path | Purpose | Access |
|---|---|---|
| `/login`, `/` | Sign in, landing page | Public |
| `/student/**` | Student CRUD and details | `ADMIN` |
| `/teachers/**` | Teacher CRUD and details | `ADMIN` |
| `/course/**` | Course CRUD and details | `ADMIN` |
| `/users/**` | User management | `ADMIN` |
| `/users/profile` | Own profile | `ADMIN`, `USER` |

## Getting started

Prerequisites: JDK 11+, PostgreSQL (or Docker), and a Google OAuth client for Google sign-in.

```bash
cp .env.example .env        # fill in your own values; .env is git-ignored
docker compose up --build   # app on http://localhost:8080
```

Without Docker, start PostgreSQL, load `studentDB.sql` if you want sample data, set the variables from `.env.example` in your environment, then:

```bash
./mvnw spring-boot:run
```

**Creating the first admin:** accounts are stored in the `user` table with a BCrypt-hashed password. Create your own admin user locally and choose your own password. No shared demo credentials are published.

## Scripts

| Command | What it does |
|---|---|
| `./mvnw spring-boot:run` | Run the app |
| `./mvnw package -DskipTests` | Build the jar (what CI runs) |
| `docker compose up --build` | App plus PostgreSQL |

## Roadmap

- [ ] Make the integration tests self-contained (in-memory DB and seeded data) and run them in CI
- [ ] Flyway migrations instead of `ddl-auto=update`
- [ ] Bootstrap the first admin from an environment variable
- [ ] Pagination and search on list pages
- [ ] Upgrade to current Spring Boot and Java

## License

MIT, see [LICENSE](LICENSE).

---

<div align="center">

Built by **[Dheeraj Khushalani](https://github.com/DheerajKhush)** · [LinkedIn](https://www.linkedin.com/in/dheeraj-khushalani) · [Medium](https://medium.com/@dheerajkhushalani2000)

</div>
