# 9. Architectural Decisions

This section provides an index and summary of the formal **Architecture Decision Records (ADRs)** documented for the Task Management Application. Detailed ADR files are maintained in the [`docs/adr/`](ADR-Overview) directory following the Michael Nygard format.

---

## 9.1 Architecture Decision Records (ADR) Summary

| ADR ID | Title | Status | Date | Summary of Decision |
| :--- | :--- | :---: | :---: | :--- |
| **[ADR-0001](ADR-0001-Record-Architecture-Decisions)** | Record Architecture Decisions | Accepted | 2026-11 | Adopt Michael Nygard's Architecture Decision Record (ADR) format to systematically document significant architectural choices. |
| **[ADR-0002](ADR-0002-Decoupled-SPA-and-REST-API)** | Decoupled SPA Frontend and REST API | Accepted | 2026-11 | Separate frontend (React SPA) and backend (Spring Boot REST API) into independent runtime units communicating over HTTP/JSON. |
| **[ADR-0003](ADR-0003-Spring-Boot-Layered-Backend)** | Layered Backend Architecture | Accepted | 2026-11 | Structure backend into Presentation (Controller), Business Logic (Service), and Data Access (Repository) layers. |
| **[ADR-0004](ADR-0004-In-Memory-H2-Database)** | In-Memory H2 Database for Development | Accepted | 2026-11 | Utilize embedded in-memory H2 database to enable frictionless local development and automated testing without external infrastructure. |
| **[ADR-0005](ADR-0005-Nginx-Reverse-Proxy-Container)** | Nginx Reverse Proxy Container | Accepted | 2026-11 | Package frontend into an Nginx Alpine container acting as both static web server and reverse proxy for backend API calls. |
| **[ADR-0006](ADR-0006-React-Context-State-Management)** | React Context API for Client-Side State | Accepted | 2026-11 | Use React Context API (`TodoListProvider` / `useTasks`) for state management instead of heavyweight external state libraries (Redux). |
| **[ADR-0007](ADR-0007-DTO-and-Domain-Entity-Separation)** | Separation of DTOs and Domain Entities | Accepted | 2026-11 | Maintain strict boundary between REST request/response DTOs and JPA database entities, mediated by `TaskMapper`. |
