# Warehouse Management System

Requirements and software design for a web application that manages a warehouse: receiving goods from suppliers, storing and counting stock, and picking and delivering store orders.

> **Project stage:** design. This repository contains specifications, architecture and screen wireframes. The application code is not written yet.

## My role

This is a solo project that I completed on my own. I wrote the feature specifications and user stories and documented the software design, including the architecture decisions, C4 diagrams, quality requirements and screen wireframes.

## What the system does

| Area | Main tasks | Features |
|------|------------|----------|
| Master data | Companies, warehouses, items, suppliers, stores, employees, routes | 1-7 |
| Inbound | Order from suppliers, receive goods, put them away | 8, 10, 11 |
| Inventory | Track stock, find items and empty slots, move stock | 9, 13, 14, 16 |
| Outbound | Enter, pick, ship and receive store orders | 12, 15, 17, 18 |
| Stock control | Count inventory and remove expired goods | 19-22 |
| Reporting | View reports | 23 |

## Who uses it

| Role | Device |
|------|--------|
| Manager | Office computer |
| Inventory Clerk | Office computer |
| Shipping Clerk | Tablet |
| Warehouse Worker | Handheld |
| Driver | Phone |

## Planned architecture

- **Back end:** Java 21, Spring Boot, REST API
- **Database:** PostgreSQL
- **Front end:** React and TypeScript
- **Build:** Maven, Docker and a CI pipeline
- **Structure:** a modular monolith with role-based access control

![Container diagram](docs/Arch_Diagrams/c4-container.png)

## Quality targets

- Normal screens and searches respond in under 1 second for 95% of requests
- The user's role is checked on the server for every endpoint
- Changes are saved with an audit log entry
- At least 99% availability during warehouse hours

## Repository guide

| Folder | What is in it |
|--------|---------------|
| [features/](features/README.md) | 23 feature specifications with user stories and requirements |
| [docs/adr/](docs/adr/README.md) | 14 Architecture Decision Records |
| [docs/nfr/](docs/nfr/README.md) | Non-functional requirements |
| [docs/Arch_Diagrams/](docs/Arch_Diagrams/README.md) | C4 diagrams |
| [docs/UI/](docs/UI/README.md) | Screen wireframes |

**Good places to start:** [Pick Store Orders](features/feature-15-pick-store-orders.md) and [why I chose a modular monolith](docs/adr/0001-modular-monolith.md)
