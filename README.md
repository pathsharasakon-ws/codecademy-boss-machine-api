# Boss Machine API

A RESTful back-end API built with **Node.js** and **Express.js** to power the Boss Machine management application. This service handles CRUD operations, custom business-rule validation middleware, and nested resource routing for managing minions, million-dollar ideas, meetings, and minion work backlogs.

---

## Features & Architecture

* **Modular Express Routing:** Separated endpoints into dedicated routers (`minions`, `ideas`, and `meetings`) mounted under `/api` for clean maintainability.
* **Custom Validation Middleware (`checkMillionDollarIdea`):** Enforces business logic by ensuring any created or updated idea generates at least **$1,000,000** (`numWeeks * weeklyRevenue >= 1,000,000`) before persisting to the database.
* **Parameter Middleware (`router.param`):** Centralizes ID lookup and `404 Not Found` error handling across `:minionId`, `:ideaId`, and `:workId` routes.
* **Nested Resource Routing:** Supports managing work backlogs tied to specific minions (`/api/minions/:minionId/work`), including ownership validation (`400 Bad Request` on mismatched `minionId`).
* **Automated Test Coverage:** Verified with **61 passing unit and integration tests** using Mocha, Chai, and Supertest.

---

## Tech Stack

* **Runtime & Framework:** Node.js, Express.js
* **Middleware:** `body-parser`, `cors`
* **Testing:** Mocha, Chai, Supertest

---

## Project Structure

* `app.js` — Express app setup, global middleware, and `/api` mounting
* `main.js` — Server entry point listening on `PORT`
* `server/api.js` — Main API router aggregator
* `server/minions.js` — Routes for `/api/minions` and nested `/:minionId/work`
* `server/ideas.js` — Routes for `/api/ideas`
* `server/meetings.js` — Routes for `/api/meetings`
* `server/checkMillionDollarIdea.js` — Custom middleware validating `>= $1M` idea yield
* `server/db.js` — In-memory seeded database and helper methods
* `test/test.js` — Full test suite (61 test cases)

---

## API Endpoints

### Minions (`/api/minions`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/minions` | Retrieve all minions |
| `POST` | `/api/minions` | Create a new minion |
| `GET` | `/api/minions/:minionId` | Retrieve a single minion by ID |
| `PUT` | `/api/minions/:minionId` | Update an existing minion |
| `DELETE` | `/api/minions/:minionId` | Delete a minion by ID |

### Minion Work Backlog (`/api/minions/:minionId/work`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/minions/:minionId/work` | Retrieve all work items assigned to a minion |
| `POST` | `/api/minions/:minionId/work` | Assign a new work item to a minion |
| `PUT` | `/api/minions/:minionId/work/:workId` | Update a specific work item |
| `DELETE` | `/api/minions/:minionId/work/:workId` | Delete a specific work item |

### Ideas (`/api/ideas`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/ideas` | Retrieve all ideas |
| `POST` | `/api/ideas` | Create a new idea *(requires total value >= $1,000,000)* |
| `GET` | `/api/ideas/:ideaId` | Retrieve a single idea by ID |
| `PUT` | `/api/ideas/:ideaId` | Update an existing idea *(requires total value >= $1,000,000)* |
| `DELETE` | `/api/ideas/:ideaId` | Delete an idea by ID |

### Meetings (`/api/meetings`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/meetings` | Retrieve all scheduled meetings |
| `POST` | `/api/meetings` | Auto-generate and schedule a new meeting |
| `DELETE` | `/api/meetings` | Delete all meetings from the schedule |

---

## Getting Started

### Prerequisites
* Node.js (v14 or higher recommended)
* npm

### Installation & Running Locally
1. **Clone the repository:**
   `git clone https://github.com/pathsharasakon-ws/codecademy-boss-machine-api.git`
   `cd codecademy-boss-machine-api`
2. **Install dependencies:**
   `npm install`
3. **Start the server:**
   `npm run start`
   The server will start on `http://localhost:4001`. Open `index.html` in your browser to interact with the front-end application.

### Running the Test Suite
Run all 61 automated tests using `npm run test` (or `mocha` for a single execution pass).
