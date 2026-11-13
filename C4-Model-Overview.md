# C4 Architectural Model

The **C4 Model** (created by Simon Brown) is a standard architectural visualization framework that provides a hierarchical set of software architecture diagrams. It decomposes systems into four intuitive levels of abstraction:

```mermaid
graph TD
    L1["Level 1: System Context\n(Big picture: users & system boundaries)"] --> L2["Level 2: Container\n(Deployable units: SPA, Nginx, API, DB)"]
    L2 --> L3["Level 3: Component\n(Modular building blocks within containers)"]
    L3 --> L4["Level 4: Code & Data Model\n(Classes, interfaces, entities, records)"]
```

---

## 📑 C4 Model Diagram Catalogue

| Level | Document | Scope & Focus | Target Audience |
| :---: | :--- | :--- | :--- |
| **Level 1** | **[01. System Context Diagram](C4-01-System-Context)** | Shows the Task Management System in the context of its human users and external world boundaries. | All stakeholders, product managers, developers |
| **Level 2** | **[02. Container Diagram](C4-02-Container-View)** | Decomposes the system into high-level deployable units (Single Page App, Reverse Proxy, REST API, Database) and network protocols. | Software architects, DevOps, developers |
| **Level 3** | **[03. Component Diagrams](C4-03-Component-View)** | Zooms into individual containers to illustrate internal components (Controllers, Services, Mappers, Repositories, Providers, Dialogs). | Software engineers, code reviewers |
| **Level 4** | **[04. Code & Data Model](C4-04-Code-and-Data-Model)** | Details class structures, DTO contracts, entity relationships, and database schema mappings. | Developers implementing or refactoring code |
