# MarketPulse — Complete System Architecture & Technical Specification

**Project Name:** MarketPulse — AI-Powered B2B Sales & Marketing Intelligence Platform  
**Tagline:** *Build. Analyze. Prioritize. Convert.*  
**Domain Context:** B2B SaaS platform tailored for a company selling ERP software to jewellery manufacturers, wholesalers, and retailers  
**Technology Stack:** MERN (MongoDB, Express.js, React.js, Node.js), Mongoose, JWT, bcrypt, Socket.IO, Recharts/Chart.js  
**Real-World Inspiration:** Demandbase (Account-Based Marketing & Go-to-Market Platform — educational implementation)

---

## 1. Executive Summary

MarketPulse solves the core B2B go-to-market challenge of identifying which prospective customer companies are actively interested in a product and prioritizing sales and marketing actions accordingly. Rather than treating all prospects equally, MarketPulse centralizes company and contact records, captures visitor behavior from a demonstration Jewellery ERP website, computes a normalized **Buying Intent Score (`0–100`)**, automates alerts via **Socket.IO**, enables targeted marketing campaigns, and surfaces real-time business intelligence through MongoDB aggregation pipelines.

---

## 2. Clean Three-Tier System Architecture

MarketPulse follows a strict **three-tier layered architecture** paired with a **Demonstration Jewellery ERP Website** for visitor activity simulation and **Socket.IO** for real-time event delivery.

### Architecture Diagram

```mermaid
flowchart TB
  subgraph L1["1. Presentation & Tracking Layer"]
    React["React SPA (frontend/)<br/>Auth & RBAC Routes • Companies, Contacts, Leads, Tasks • Campaigns & 6 Charts • Live Alerts"]
    Demo["Demo Jewellery ERP Site (demo-erp-site/)<br/>Home, Product, Pricing, About, Contact, Brochure • tracker.js Event Emitter"]
  end

  subgraph L2["2. Business Logic & API Layer — Express Server (app.js + server.js)"]
    MW["Middleware Pipeline: authMiddleware • roleMiddleware • validateObjectId • errorMiddleware"]
    RC["Routes & Thin Controllers: auth • users • companies • contacts • leads • activities • campaigns • tasks • notifications • analytics"]
    SV["Core Services: intentService • campaignService • notificationService • analyticsService • aiService"]
  end

  subgraph L3["3. Persistence Layer — MongoDB (Atlas / Local)"]
    DB["9 Collections (Mongoose ODM): Users • Companies • Contacts • Leads • Activities • Campaigns • CampaignAccounts • Tasks • Notifications"]
  end

  React -- "HTTPS / REST + JWT & WebSockets (Socket.IO)" --> MW
  Demo -- "POST /api/activities" --> MW
  MW --> RC --> SV
  SV -- "Mongoose Queries & Aggregations" --> DB
```

### Layer Responsibilities

1. **Presentation & Tracking Layer**
   - **React SPA (`frontend/`):** Renders role-guarded pages, debounced search inputs, server-side paginated tables, interactive Recharts/Chart.js analytics, and real-time Socket.IO notification badges.
   - **Demo Jewellery ERP Site (`demo-erp-site/`):** Simulates a real vendor website (Homepage, Product, Pricing, About, Contact, Brochure download) and emits structured visitor events via `tracker.js` using simulated company or session identifiers.
2. **Business Logic & API Layer (`backend/`)**
   - **Middleware Pipeline:** Authenticates JWT tokens (`authMiddleware`), enforces role permissions (`roleMiddleware`), validates MongoDB `ObjectId` parameters (`validateObjectId`), and catches errors centrally (`errorMiddleware`).
   - **Routes & Controllers:** Parse HTTP requests, call the appropriate service, and return consistent JSON envelopes and HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `500`).
   - **Services (`services/`):** Isolate all domain rules from HTTP handling—intent calculation and deduplication, campaign audience matching, persistent + real-time notifications, MongoDB aggregation pipelines, and optional LLM extensions.
3. **Persistence Layer (MongoDB + Mongoose)**
   - Stores all 9 collections with schema-level validation, `timestamps`, `ObjectId` references, and indexes optimized for filtering, sorting, deduplication, and analytics.

---

## 3. Repository & Folder Structure

```text
marketpulse/
├── .env.example
├── .gitignore
├── README.md
├── docs/
│   ├── architecture.md            # This document
│   ├── er-diagram.png             # Visual database ER diagram
│   └── api-docs.md                # Detailed request/response API reference
├── postman/
│   └── MarketPulse.postman_collection.json
├── demo-erp-site/                 # Fictional Jewellery ERP website (Module 4)
│   ├── index.html
│   ├── pages/                     # home, product, pricing, about, contact, brochure
│   └── tracker.js                 # Sends visitor events to POST /api/activities
├── backend/
│   ├── config/
│   │   ├── db.js                  # MongoDB connection setup
│   │   └── socket.js              # Socket.IO initialization & user room mapping
│   ├── models/
│   │   ├── User.js
│   │   ├── Company.js
│   │   ├── Contact.js
│   │   ├── Lead.js
│   │   ├── Activity.js
│   │   ├── Campaign.js
│   │   ├── CampaignAccount.js
│   │   ├── Task.js
│   │   └── Notification.js
│   ├── middleware/
│   │   ├── authMiddleware.js      # Verifies Bearer JWT and populates req.user
│   │   ├── roleMiddleware.js      # Enforces RBAC permissions per route
│   │   ├── validateObjectId.js    # Rejects malformed MongoDB ObjectIds with 400
│   │   └── errorMiddleware.js     # Centralized error formatter & HTTP status handler
│   ├── services/
│   │   ├── intentService.js       # Event deduplication, 0-100 score calc, tier classification
│   │   ├── campaignService.js     # Audience filter matching & campaign conversion metrics
│   │   ├── notificationService.js # Persists Notification doc & emits Socket.IO event
│   │   ├── analyticsService.js    # MongoDB aggregation pipelines for KPIs & 6 charts
│   │   └── aiService.js           # Optional Section 12 LLM helpers (decoupled)
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── companyController.js
│   │   ├── contactController.js
│   │   ├── leadController.js
│   │   ├── activityController.js
│   │   ├── campaignController.js
│   │   ├── taskController.js
│   │   ├── notificationController.js
│   │   └── analyticsController.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   ├── companyRoutes.js
│   │   ├── contactRoutes.js
│   │   ├── leadRoutes.js
│   │   ├── activityRoutes.js
│   │   ├── campaignRoutes.js
│   │   ├── taskRoutes.js
│   │   ├── notificationRoutes.js
│   │   └── analyticsRoutes.js
│   ├── utils/
│   │   └── apiResponse.js         # Standard response & pagination/sort query builders
│   ├── app.js                     # Express middleware, routes & error handler
│   └── server.js                  # HTTP server, Socket.IO attach & DB connection
└── frontend/
    ├── src/
    │   ├── api/
    │   │   └── axiosClient.js     # Axios instance with JWT interceptor & error handling
    │   ├── context/
    │   │   ├── AuthContext.jsx    # User state, login/logout, role check helpers
    │   │   └── SocketContext.jsx  # Socket.IO client connection & live toast/badge state
    │   ├── components/
    │   │   ├── ProtectedRoute.jsx # Redirects unauthenticated or unauthorized roles
    │   │   ├── Navbar.jsx
    │   │   ├── Sidebar.jsx
    │   │   ├── DataTable.jsx      # Reusable table with server-side pagination & sorting
    │   │   ├── SearchBar.jsx      # Debounced search input component
    │   │   └── charts/            # 6 required Recharts/Chart.js dashboard charts
    │   ├── pages/
    │   │   ├── LoginPage.jsx
    │   │   ├── RegisterPage.jsx
    │   │   ├── DashboardPage.jsx
    │   │   ├── CompaniesPage.jsx
    │   │   ├── CompanyDetailsPage.jsx
    │   │   ├── ContactsPage.jsx
    │   │   ├── LeadsPage.jsx
    │   │   ├── CampaignsPage.jsx
    │   │   ├── CampaignDetailsPage.jsx
    │   │   ├── TasksPage.jsx
    │   │   ├── NotificationsPage.jsx
    │   │   ├── UserManagementPage.jsx
    │   │   └── ProfilePage.jsx
    │   ├── App.jsx
    │   └── main.jsx
    └── package.json
```

---

## 4. Core End-to-End Workflows

### 4.1 Visitor Tracking & Buying Intent Scoring Engine (Modules 4 & 5)

1. A visitor interacts with `demo-erp-site/` (selecting or submitting a simulated company identity/session).
2. `tracker.js` sends a `POST /api/activities` request containing `companyId`, `visitorId`, `sessionId`, `eventType`, `visitedPage`, `timestamp`, and `metadata`.
3. `intentService.js` executes on the backend:
   - **Duplicate Event Prevention:** Checks whether the exact `(sessionId, companyId, eventType, visitedPage)` was already recorded within the deduplication window (or matches an idempotency key) to prevent accidental double scoring.
   - **Activity Persistence:** Saves the activity record in the `Activities` collection so it appears immediately on the company's activity timeline.
   - **Score Computation:** Applies point values:
     - Homepage Visit: `+5`
     - Product Page Visit: `+10`
     - Pricing Page Visit: `+20`
     - Brochure Download: `+15`
     - Contact Form Submission: `+30`
     - Repeated Website Visit: `+10`
   - **Normalization & Classification:** Clamps the cumulative score to `Math.min(100, rawScore)` and classifies the account:
     - `0–39`: **Low Intent**
     - `40–69`: **Medium Intent**
     - `70–100`: **High Intent**
   - **Automated Side Effects:** If `Contact Form Submission` occurs, optionally creates a `New` lead; if the company reaches **High Intent (`>= 70`)**, `notificationService.js` saves a notification and broadcasts a Socket.IO alert.

### 4.2 Marketing Campaign Targeting & Conversion Tracking (Module 6)

1. A Marketing Manager creates a campaign specifying `targetIndustry` (e.g., `Jewellery`), `targetLocation` (e.g., `India`), `companySize` (`Medium`, `Large`), and `minIntentScore` (e.g., `60`).
2. `campaignService.js` queries `Companies` matching the criteria and links them via `CampaignAccounts`.
3. Campaign analytics compute total targeted companies, total associated contacts, enquiries generated, converted leads, and conversion rate (`convertedLeads / targetedCompanies * 100`).

### 4.3 Task Follow-Ups & Real-Time Notifications (Module 8)

1. Sales Representatives create follow-up tasks linked to a `Company` or `Lead` with statuses (`Pending`, `In Progress`, `Completed`, `Overdue`).
2. `notificationService.js` persists records in `Notifications` and emits Socket.IO events to targeted user rooms when:
   - A high-intent company is identified.
   - A new lead is assigned to a representative.
   - A follow-up task approaches its due date.
   - A lead changes pipeline stage (`New` → `Contacted` → `Qualified` → `Proposal` → `Negotiation` → `Converted` / `Lost`).
   - A campaign reaches its target metric.

---

## 5. Database Schema & Indexing Design (Section 8)

All collections enforce `timestamps: true` (`createdAt`, `updatedAt`), strict field validation, and references via `mongoose.Schema.Types.ObjectId`.

| Collection | Key Fields & Types | References (`ref`) | Required Indexes |
| :--- | :--- | :--- | :--- |
| **`Users`** | `name`, `email`, `passwordHash`, `role`, `isActive` | — | `email` (unique), `role` |
| **`Companies`** | `name`, `website`, `industry`, `location`, `employeeCount`, `annualRevenue`, `companySize` (`Small`/`Medium`/`Large`), `status` (`Prospect`/`Customer`/`Inactive`), `intentScore` (`0–100`), `intentLevel` (`Low`/`Medium`/`High`) | `assignedTo -> Users` (optional) | `name`, `industry`, `location`, `companySize`, `status`, `intentScore`, `annualRevenue` |
| **`Contacts`** | `firstName`, `lastName`, `email`, `phone`, `designation`, `companyId` | `companyId -> Companies` | `companyId`, `email`, `lastName` |
| **`Leads`** | `title`, `companyId`, `contactId`, `assignedTo`, `status` (`New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, `Lost`), `estimatedValue`, `notes[]`, `nextFollowUp` | `companyId -> Companies`, `contactId -> Contacts`, `assignedTo -> Users` | `status`, `assignedTo`, `companyId`, `createdAt` |
| **`Activities`** | `companyId`, `visitorId`, `sessionId`, `eventType`, `visitedPage`, `pointsAwarded`, `metadata`, `timestamp` | `companyId -> Companies` | `companyId`, `(sessionId, eventType, visitedPage)`, `timestamp` |
| **`Campaigns`** | `name`, `description`, `targetIndustry`, `targetLocation`, `targetCompanySizes[]`, `minIntentScore`, `startDate`, `endDate`, `status` (`Draft`/`Active`/`Completed`), `createdBy` | `createdBy -> Users` | `status`, `targetIndustry`, `targetLocation` |
| **`CampaignAccounts`** | `campaignId`, `companyId`, `enquiriesCount`, `converted`, `engagedAt` | `campaignId -> Campaigns`, `companyId -> Companies` | Compound unique `(campaignId, companyId)` |
| **`Tasks`** | `title`, `description`, `assignedTo`, `companyId`, `leadId`, `dueDate`, `status` (`Pending`/`In Progress`/`Completed`/`Overdue`) | `assignedTo -> Users`, `companyId -> Companies`, `leadId -> Leads` | `assignedTo`, `status`, `dueDate` |
| **`Notifications`** | `recipientId`, `type`, `message`, `companyId`, `leadId`, `campaignId`, `isRead` | `recipientId -> Users`, `companyId -> Companies`, `leadId -> Leads`, `campaignId -> Campaigns` | `(recipientId, isRead, createdAt)` |

---

## 6. Role-Based Access Control (RBAC) Matrix (Section 5)

Authorization is enforced both on React routes (`ProtectedRoute.jsx`) and on Express endpoints (`roleMiddleware.js`).

| Module / Capability | Admin | Sales Manager | Sales Representative | Marketing Manager |
| :--- | :---: | :---: | :---: | :---: |
| **User & Role Management** | Full CRUD & role assignment | View team reps | Own profile & password | Own profile & password |
| **Companies** | Full CRUD & archive | View & assign accounts | View assigned companies | View & filter for campaigns |
| **Contacts** | Full CRUD | View & manage | CRUD on assigned accounts | Read-only for targeting |
| **Leads** | Full CRUD & reassignment | View all & assign to reps | View assigned, update stage, add notes | Read-only campaign context |
| **Activities & Intent** | Full view & tracking | Full view | View assigned account timelines | View intent signals |
| **Marketing Campaigns** | Full CRUD & analytics | View campaigns | View campaigns | Full CRUD, target & analytics |
| **Tasks & Notifications** | All tasks & alerts | Team tasks & alerts | Own tasks & alerts | Campaign alerts |
| **Analytics Dashboard** | Organization-wide | Team & sales pipeline | Personal pipeline & tasks | Campaign & intent analytics |

---

## 7. REST API Contract & Aggregation Design (Sections 7 & 9)

### Core Endpoints

| Method | Endpoint | Access Roles | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public / Admin | Register user with `bcrypt` password hashing |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and return signed JWT |
| `GET` | `/api/users` | Admin, Sales Manager | List users / sales representatives |
| `GET` | `/api/companies` | Authenticated | Search, filter (`industry`, `location`, `size`, `status`), sort (`intentScore`, `revenue`), paginate |
| `POST` | `/api/companies` | Admin, Sales Manager | Create a new target company |
| `GET` / `PUT` / `DELETE` | `/api/companies/:id` | Authenticated (RBAC) | View details + intent breakdown, update, or archive/delete |
| `GET` / `POST` | `/api/contacts` | Authenticated (RBAC) | List/search contacts or create contact linked to `companyId` |
| `GET` / `POST` / `PUT` | `/api/leads` & `/api/leads/:id` | Admin, Sales Mgr, Sales Rep | Manage leads, assignments, pipeline stages, notes, and follow-ups |
| `GET` / `POST` | `/api/activities` | Public (POST tracker) / Auth (GET) | Record visitor events, trigger `intentService`, or view timeline |
| `GET` / `POST` | `/api/campaigns` | Auth (GET) / Admin, Mktg Mgr (POST) | List campaigns or create campaign with auto-matched `CampaignAccounts` |
| `GET` / `POST` / `PUT` | `/api/tasks` & `/api/tasks/:id` | Admin, Sales Mgr, Sales Rep | Create, assign, and update follow-up task statuses |
| `GET` / `PATCH` | `/api/notifications` | Authenticated | Fetch user notifications and mark as read |
| `GET` | `/api/analytics/dashboard` | Authenticated (Role-scoped) | Return KPI totals and the 6 required dashboard charts |

### Dashboard Analytics Aggregation Pipelines (Module 7)

`analyticsService.js` computes KPIs (`Total Companies`, `Total Contacts`, `Total Leads`, `High Intent Accounts`, `Active Campaigns`, `Converted Leads`, `Conversion Rate`, `Revenue Pipeline`) and powers all 6 required charts via MongoDB aggregation:
1. **Leads by Status:** `$group` on `Leads.status` with `$count` and `$sum` of `estimatedValue`.
2. **Companies by Industry:** `$group` on `Companies.industry` with count and average `intentScore`.
3. **Monthly Lead Generation:** `$group` by `{ year: { $year: "$createdAt" }, month: { $month: "$createdAt" } }`.
4. **Campaign Performance:** `$lookup` from `Campaigns` to `CampaignAccounts` summarizing targeted accounts, enquiries, and conversions.
5. **High-Intent Companies:** `$match` `{ intentScore: { $gte: 70 } }`, `$sort` `{ intentScore: -1 }`, `$limit: 10`.
6. **Sales Representative Performance:** `$group` on `Leads.assignedTo` with `$lookup` to `Users`, counting total assigned vs. `Converted` leads.

---

## 8. Non-Functional Requirements & Optional AI Extensions (Sections 11 & 12)

### Non-Functional Safeguards
- **Performance:** Server-side pagination (`page`, `limit`), debounced frontend search inputs (`300ms`), compound MongoDB indexes, and memoized React chart/table components.
- **Security:** `bcrypt` salt rounds (`>= 10`), strict JWT verification, backend-enforced RBAC, sanitized responses (never returning `passwordHash`), and environment variables (`.env` excluded via `.gitignore`; `.env.example` committed).
- **Reliability:** `validateObjectId` middleware on `:id` routes, duplicate activity suppression, centralized `errorMiddleware`, and frontend loading/empty/error states.

### Optional AI Extensions (`backend/services/aiService.js`)
To keep core CRUD, intent scoring, and analytics deterministic and fast, optional Section 12 LLM features are isolated behind dedicated endpoints:
1. **AI Account Summary (`POST /api/ai/companies/:id/summary`):** Summarizes recent `Activities`, `Contacts`, and `Leads` into a concise sales brief.
2. **AI Sales Assistant (`POST /api/ai/assistant`):** Answers rep questions (e.g., *"Which companies should I contact today?"*) using top high-intent accounts and overdue tasks as context.
3. **Natural Language Search (`POST /api/ai/companies/nl-search`):** Translates queries like *"jewellery companies in Mumbai with high buying intent"* into structured MongoDB filter parameters (`{ industry: "Jewellery", location: "Mumbai", intentScore: { $gte: 70 } }`).
4. **AI Campaign Generator (`POST /api/ai/campaigns/generate`):** Drafts campaign descriptions and outreach messaging from target industry, location, and intent criteria.