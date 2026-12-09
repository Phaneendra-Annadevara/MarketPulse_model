# MarketPulse --- Implementation Guide

> **Source:** `architecture.md`\
> **Project:** MarketPulse --- AI-Powered B2B Sales & Marketing
> Intelligence Platform\
> **Stack:** MongoDB, Express.js, React.js, Node.js, Mongoose,
> Socket.IO\
> **Architecture:** Modular monolith with REST APIs and real-time
> notifications\
> **Document purpose:** Convert the proposed architecture into an
> actionable development plan.

------------------------------------------------------------------------

## 1. How to use this document

Implement MarketPulse in the order described here. Complete and test one
phase before moving to the next.

This guide translates the architecture into: - repository and module
setup; - implementation tasks for frontend, backend and demo website; -
database model responsibilities; - API implementation checklist; -
business workflow implementation; - security, reliability and
performance requirements; - phase-wise acceptance criteria; - final
integration and deployment checklist.

### Scope boundaries

The initial implementation includes company/contact/lead management,
website activity tracking, intent scoring, campaign targeting, tasks,
persistent notifications, Socket.IO delivery and database-backed
analytics.

The following are not required for the first version: - microservices; -
commercial anonymous-company identification; - third-party email or
advertising delivery; - mandatory LLM integration.

Visitor-to-company association can use simulated company identities or
an explicit demonstration association flow. AI is an extension to add
after the core workflow is reliable.

------------------------------------------------------------------------

## 2. Target repository structure

Create the repository with the following structure. Add files as each
phase is implemented.

``` text
marketpulse/
├── frontend/
│   ├── public/
│   └── src/
│       ├── app/
│       │   ├── App.jsx
│       │   ├── router.jsx
│       │   └── providers/
│       ├── components/
│       │   ├── common/
│       │   ├── layout/
│       │   ├── forms/
│       │   ├── tables/
│       │   └── charts/
│       ├── features/
│       │   ├── auth/
│       │   ├── dashboard/
│       │   ├── companies/
│       │   ├── contacts/
│       │   ├── leads/
│       │   ├── activities/
│       │   ├── campaigns/
│       │   ├── tasks/
│       │   ├── notifications/
│       │   └── users/
│       ├── services/
│       │   ├── apiClient.js
│       │   └── socketClient.js
│       ├── hooks/
│       ├── utils/
│       └── styles/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   └── env.js
│   │   ├── models/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── middleware/
│   │   │   ├── authenticate.js
│   │   │   ├── authorize.js
│   │   │   ├── validateRequest.js
│   │   │   └── errorHandler.js
│   │   ├── validators/
│   │   ├── sockets/
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   ├── tests/
│   └── .env.example
│
├── demo-website/
│   ├── src/
│   └── public/
├── docs/
│   ├── architecture.md
│   ├── implementation.md
│   └── api.md
├── README.md
└── .gitignore
```

### Backend responsibility rules

  -----------------------------------------------------------------------
  Layer                   What belongs here       Avoid putting here
  ----------------------- ----------------------- -----------------------
  Routes                  URL definitions and     Business rules and
                          middleware/controller   database workflows
                          wiring                  

  Controllers             Read request data, call Complex scoring or
                          services, return HTTP   campaign logic
                          responses               

  Services                Business rules and      Express-specific
                          coordination between    response handling
                          models                  

  Models                  Mongoose schemas,       HTTP request handling
                          validation, references  
                          and indexes             

  Middleware              Authentication,         Feature-specific
                          authorization,          business workflows
                          validation and error    
                          handling                

  Validators              Request shape and       Database business
                          allowed-value           processes
                          validation              

  Sockets                 Authenticated socket    Unrestricted global
                          connections, rooms and  broadcasts
                          event delivery          
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Phase 0 --- Repository and development environment

### Tasks

1.  Create the `marketpulse` repository.
2.  Create `frontend`, `backend`, `demo-website` and `docs` directories.
3.  Initialize the React application in `frontend`.
4.  Initialize the Node.js application in `backend`.
5.  Install and configure Express and Mongoose in the backend.
6.  Configure the MongoDB connection.
7.  Create `backend/.env.example`.
8.  Add `.gitignore` rules for dependencies, build output, local
    environment files and secrets.
9.  Add a basic backend health endpoint.
10. Confirm that frontend, backend and MongoDB can run together locally.

### Environment template

``` dotenv
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/marketpulse
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173
```

Use real local values in an untracked `.env` file. Never commit real
secrets. Configure production secrets through the hosting provider's
environment settings or secret manager.

### Acceptance criteria

-   [ ] Frontend starts successfully.
-   [ ] Backend starts successfully.
-   [ ] Backend connects to MongoDB.
-   [ ] Health endpoint returns a successful response.
-   [ ] Environment values are read from configuration.
-   [ ] `.env` is excluded from version control.
-   [ ] The repository follows the agreed folder structure.

------------------------------------------------------------------------

## 4. Phase 1 --- Database models and relationships

Create Mongoose models before building feature APIs. Use timestamps,
schema validation, valid ObjectId checks and references between
independently managed entities.

### 4.1 Users

Suggested fields: - `name` - `email` --- unique - `passwordHash` -
`role` - `isActive` - timestamps

Roles: - `Admin` - `Sales Manager` - `Sales Representative` -
`Marketing Manager`

Implementation checklist: - \[ \] Define allowed roles. - \[ \] Enforce
unique email. - \[ \] Hash passwords before storage. - \[ \] Never
return `passwordHash` in API responses. - \[ \] Add active/inactive
state.

### 4.2 Companies

Suggested fields: - `name` - `website` - `industry` - `location` -
`employeeCount` - `annualRevenue` - `companySize` - `status` -
`intentScore` - `intentClassification` - `ownerId` - timestamps

Implementation checklist: - \[ \] Define schema and validation. - \[ \]
Reference the owning user. - \[ \] Ensure intent score is stored within
0--100. - \[ \] Store intent classification as Low, Medium or High. - \[
\] Add indexes based on company list filters and sorts.

### 4.3 Contacts

Suggested fields: - `firstName` - `lastName` - `email` - `phone` -
`designation` - `companyId` - timestamps

Implementation checklist: - \[ \] Reference `Companies` through
`companyId`. - \[ \] Validate required contact fields. - \[ \] Add
indexes for company lookup and email lookup.

### 4.4 Leads

Suggested fields: - `companyId` - `contactId` - `assignedTo` -
`status` - `notes` - `estimatedValue` - `convertedAt` - timestamps

Implementation checklist: - \[ \] Reference company and contact. - \[ \]
Reference the assigned user. - \[ \] Define and validate allowed lead
statuses. - \[ \] Implement assignment and status-change rules. - \[ \]
Record conversion time when a lead is converted.

### 4.5 Activities

Suggested fields: - `eventId` --- unique - `companyId` - `visitorId` -
`eventType` - `page` - `sessionId` - `metadata` - `occurredAt` -
timestamps

Implementation checklist: - \[ \] Enforce uniqueness of `eventId`. - \[
\] Validate event types and payloads on the backend. - \[ \] Associate
the activity with a company when the demo identity is known. - \[ \] Add
an index for company activity timelines. - \[ \] Do not accept a score
from the tracking client.

### 4.6 Campaigns

Suggested fields: - `name` - `description` - `targetIndustry` -
`targetLocation` - `minimumIntentScore` - `targetCompanySize` -
`startDate` - `endDate` - `status` - `createdBy` - timestamps

Implementation checklist: - \[ \] Store targeting criteria. - \[ \]
Reference the creating user. - \[ \] Validate dates, status and intent
threshold. - \[ \] Support campaign lifecycle operations.

### 4.7 CampaignAccounts

Suggested fields: - `campaignId` - `companyId` - `addedAt` -
`engagementStatus`

Implementation checklist: - \[ \] Reference campaign and company. - \[
\] Add a unique compound index on `campaignId + companyId`. - \[ \]
Prevent the same company from being added twice to one campaign.

### 4.8 Tasks

Suggested fields: - `title` - `description` - `assignedTo` -
`createdBy` - `companyId` - `leadId` - `dueDate` - `status` - timestamps

Implementation checklist: - \[ \] Reference assigned and creating
users. - \[ \] Optionally reference company and lead. - \[ \] Validate
due date and task status. - \[ \] Add an index for assigned user, status
and due date.

### 4.9 Notifications

Suggested fields: - `userId` - `type` - `message` -
`relatedEntityType` - `relatedEntityId` - `readAt` - timestamps

Implementation checklist: - \[ \] Reference the notification
recipient. - \[ \] Store related entity information where applicable. -
\[ \] Support unread/read state. - \[ \] Add an index on
`userId + createdAt`.

### 4.10 Relationship summary

``` text
Company
 ├── Contacts
 ├── Leads
 │    └── Tasks
 ├── Activities
 ├── CampaignAccounts ─── Campaign
 └── Tasks

User
 ├── Leads (assignedTo)
 ├── Tasks (assignedTo / createdBy)
 ├── Notifications
 └── Campaigns (createdBy)
```

### Database acceptance criteria

-   [ ] All nine collections have Mongoose models.
-   [ ] References use valid ObjectIds.
-   [ ] Required fields and allowed values are validated.
-   [ ] Unique indexes are present for user email and activity event ID.
-   [ ] Campaign-account uniqueness is enforced by a compound index.
-   [ ] Common query indexes are added and reviewed against actual
    queries.
-   [ ] Duplicate company/contact data is not copied into leads without
    a deliberate historical snapshot requirement.

------------------------------------------------------------------------

## 5. Phase 2 --- Backend foundation and common API behaviour

### Tasks

1.  Configure Express in `app.js`.
2.  Configure server startup and Socket.IO attachment in `server.js`.
3.  Configure MongoDB connection in `config/database.js`.
4.  Load and validate environment configuration in `config/env.js`.
5.  Add JSON request parsing and trusted-origin CORS configuration.
6.  Add centralized error handling.
7.  Add request validation middleware.
8.  Add a consistent response format.
9.  Mount feature routes under `/api`.
10. Validate route ObjectIds before querying records.

### Standard success response

``` json
{
  "success": true,
  "data": {},
  "message": "Company created successfully"
}
```

### Standard error response

``` json
{
  "success": false,
  "message": "Validation failed",
  "errors": []
}
```

Use appropriate HTTP status codes: - `200` --- successful request; -
`201` --- resource created; - `400` --- invalid request; - `401` ---
unauthenticated; - `403` --- authenticated but not permitted; - `404`
--- resource not found; - `409` --- conflict, such as a duplicate; -
`422` --- semantically invalid input, where applicable; - `500` ---
unexpected server error.

Never return production stack traces or internal details to clients.

### Acceptance criteria

-   [ ] API routes share the `/api` base path.
-   [ ] Success and error responses follow a consistent shape.
-   [ ] Invalid ObjectIds and missing records are handled.
-   [ ] Errors are processed centrally.
-   [ ] Client-supplied raw MongoDB operators or query objects are not
    passed directly into Mongoose.

------------------------------------------------------------------------

## 6. Phase 3 --- Authentication, users and authorization

Implement authentication before exposing private business records.

### Backend tasks

1.  Implement registration and login.
2.  Hash passwords with bcrypt.
3.  Verify submitted passwords against stored hashes.
4.  Issue and verify JWTs on the backend.
5.  Configure token expiry and secret through environment variables.
6.  Implement authentication middleware that attaches the authenticated
    user to the request.
7.  Implement role authorization middleware.
8.  Implement record ownership/team-scope checks.
9.  Implement logout and password-change invalidation strategy.
10. Ensure password hashes are never returned.

### Browser session guidance

The architecture prefers secure, `httpOnly`, `sameSite` cookies for
browser sessions. If cookies are used, configure appropriate CSRF
protections. If using an Authorization header, avoid unsafe persistent
browser storage where possible.

### Role permissions to implement

  -----------------------------------------------------------------------
  Role                                Required access
  ----------------------------------- -----------------------------------
  Admin                               User administration; all companies,
                                      leads and campaigns; system-wide
                                      analytics

  Sales Manager                       Team accounts, representative
                                      assignments, team leads and sales
                                      analytics

  Sales Representative                Assigned companies/leads, activity
                                      timelines, notes and follow-up
                                      tasks

  Marketing Manager                   Campaign creation, audience
                                      selection and marketing analytics
  -----------------------------------------------------------------------

The backend is authoritative. Hiding navigation links in React is only a
user-interface convenience.

### Authentication API checklist

-   [ ] `POST /api/auth/register`
-   [ ] `POST /api/auth/login`
-   [ ] `POST /api/auth/logout`
-   [ ] `GET /api/auth/me`
-   [ ] `PUT /api/auth/password`

### User API checklist

-   [ ] `GET /api/users`
-   [ ] `POST /api/users`
-   [ ] `GET /api/users/:id`
-   [ ] `PUT /api/users/:id`
-   [ ] `DELETE /api/users/:id`

### Acceptance criteria

-   [ ] Correct credentials authenticate successfully.
-   [ ] Incorrect credentials are rejected.
-   [ ] Passwords are stored only as hashes.
-   [ ] Protected APIs reject missing or invalid authentication.
-   [ ] Role permissions are checked on the backend.
-   [ ] Record ownership/team scope is checked for protected reads and
    writes.
-   [ ] A representative cannot access another representative's
    restricted records.
-   [ ] User API responses do not expose password hashes.

------------------------------------------------------------------------

## 7. Phase 4 --- Company and contact management

Build company and contact CRUD after authentication and authorization
are working.

### Companies API

-   [ ] `GET /api/companies`
-   [ ] `POST /api/companies`
-   [ ] `GET /api/companies/:id`
-   [ ] `PUT /api/companies/:id`
-   [ ] `DELETE /api/companies/:id`

List API requirements: - server-side pagination; - validated filters; -
validated sort fields and direction; - role and record-scope
filtering; - selection of only required response fields.

Example:

``` http
GET /api/companies?page=1&limit=20&industry=Jewellery&sortBy=intentScore&order=desc
```

Do not pass arbitrary query objects or MongoDB operators from the client
to Mongoose.

### Contacts API

-   [ ] `GET /api/contacts`
-   [ ] `POST /api/contacts`
-   [ ] `GET /api/contacts/:id`
-   [ ] `PUT /api/contacts/:id`
-   [ ] `DELETE /api/contacts/:id`

Contact requirements: - associate each contact with a company; -
validate company references; - apply role and record-level access
checks; - support filtering and pagination for list screens.

### Frontend tasks

-   [ ] Build company list and company details pages.
-   [ ] Build create/edit company forms.
-   [ ] Build contact management pages and forms.
-   [ ] Add search and filter controls.
-   [ ] Add pagination.
-   [ ] Show loading, empty, success and error states.
-   [ ] Use shared table, form and status components.

### Acceptance criteria

-   [ ] Authorized users can create, view and update permitted companies
    and contacts.
-   [ ] Invalid company references are rejected.
-   [ ] Lists paginate on the backend.
-   [ ] Filters and sort fields are validated.
-   [ ] Users cannot read or modify records outside their allowed scope.

------------------------------------------------------------------------

## 8. Phase 5 --- Lead management

### Backend tasks

1.  Implement lead creation and retrieval.
2.  Associate a lead with a company and contact.
3.  Assign leads to users.
4.  Implement lead status changes.
5.  Store notes and estimated value.
6.  Record `convertedAt` when a lead is converted.
7.  Enforce role and record-level permissions.
8.  Add indexes for assigned user, company and status.

### Leads API

-   [ ] `GET /api/leads`
-   [ ] `POST /api/leads`
-   [ ] `GET /api/leads/:id`
-   [ ] `PUT /api/leads/:id`
-   [ ] `PATCH /api/leads/:id/status`

### Frontend tasks

-   [ ] Build lead list and detail views.
-   [ ] Build lead creation/edit forms.
-   [ ] Display assigned representative and status.
-   [ ] Support status updates.
-   [ ] Display notes and related company/contact details.
-   [ ] Apply pagination and filters.

### Acceptance criteria

-   [ ] A lead references a valid company and, where supplied, a valid
    contact.
-   [ ] Lead assignment is persisted.
-   [ ] Status changes are validated.
-   [ ] Record permissions are enforced.
-   [ ] Conversion timestamp is recorded when conversion occurs.

------------------------------------------------------------------------

## 9. Phase 6 --- Demonstration ERP website and activity tracking

The demo website is the source of visitor activity events. It should
include the relevant pages and actions described by the project:
homepage, product, pricing, about, contact and brochure access.

### Demo website tasks

-   [ ] Create the homepage.
-   [ ] Create the product page.
-   [ ] Create the pricing page.
-   [ ] Create the about page.
-   [ ] Create the contact page/form.
-   [ ] Add brochure download behaviour.
-   [ ] Add the website tracking script.
-   [ ] Generate a unique `eventId` for each event.
-   [ ] Include visitor/session identity needed by the demo association
    flow.
-   [ ] Send activity events to `POST /api/activities`.

### Activity event payload

The architecture defines fields such as `eventId`, `companyId`,
`visitorId`, `eventType`, `page`, `sessionId`, `metadata` and
`occurredAt`.

Illustrative request shape:

``` json
{
  "eventId": "unique-event-identifier",
  "companyId": "associated-company-id",
  "visitorId": "demo-visitor-id",
  "eventType": "pricing_page_visit",
  "page": "/pricing",
  "sessionId": "demo-session-id",
  "metadata": {},
  "occurredAt": "2026-01-01T10:00:00.000Z"
}
```

The identifiers and timestamp above are illustrative. The backend must
validate the payload and resolve the company/visitor association
according to the demo flow. The client must not submit an authoritative
intent score.

### Activity API

-   [ ] `POST /api/activities`
-   [ ] `GET /api/activities`
-   [ ] `GET /api/companies/:id/activities`

### Activity processing rules

1.  Validate event type and payload on the backend.
2.  Check the unique `eventId`.
3.  If already processed, return a duplicate/previous result without
    awarding points again.
4.  If new, store the activity.
5.  Resolve the affected company.
6.  Recalculate the company's intent score from eligible stored
    activities, or use a carefully controlled incremental update.
7.  Persist score and classification.
8.  If the company meets the high-intent rule, trigger notification
    creation with deduplication/transition logic.
9.  Acknowledge the event to the demo website.

### Important scope rule

Do not claim that the project automatically identifies anonymous
companies commercially. Use simulated company identities or an explicit
demonstration association flow.

### Acceptance criteria

-   [ ] Required demo pages and actions exist.
-   [ ] Each tracked action submits a unique event ID.
-   [ ] Invalid event types or payloads are rejected.
-   [ ] New activities are persisted.
-   [ ] Duplicate event retries do not add points twice.
-   [ ] Activities can be retrieved in a company's timeline.
-   [ ] Client-supplied scores are ignored or rejected.

------------------------------------------------------------------------

## 10. Phase 7 --- Intent scoring service

Keep intent calculation in a dedicated backend service. The activity
service should call it after storing a new eligible event.

### Scoring rules

  Activity                              Points
  ----------------------------------- --------
  Homepage visit                            +5
  Product page visit                       +10
  Pricing page visit                       +20
  Brochure download                        +15
  Contact form submission                  +30
  Qualifying repeated website visit        +10

### Classification

      Score Classification
  --------- ----------------
      0--39 Low
     40--69 Medium
    70--100 High

The stored score must be capped at 100.

### Service contract

``` js
calculateIntentScore(activities) -> {
  score: number,          // integer from 0 to 100
  classification: string, // Low, Medium, High
  breakdown: object
}
```

### Implementation tasks

-   [ ] Define supported activity types and their weights.
-   [ ] Define precisely what qualifies as a repeated visit.
-   [ ] Ensure the repeated-visit bonus is applied once per defined
    condition, not on every page event.
-   [ ] Calculate from eligible stored activities.
-   [ ] Cap the result at 100.
-   [ ] Derive Low, Medium or High classification.
-   [ ] Persist score and classification on the company.
-   [ ] Return or expose a score breakdown for explainability.
-   [ ] Trigger a high-intent notification only according to a
    transition or deduplication rule.

### Scoring test cases

-   [ ] Score 0 is Low.
-   [ ] Score 39 is Low.
-   [ ] Score 40 is Medium.
-   [ ] Score 69 is Medium.
-   [ ] Score 70 is High.
-   [ ] Score 100 is High.
-   [ ] A result above 100 is capped at 100.
-   [ ] A duplicate event does not change the score.
-   [ ] A repeated-visit bonus is applied only according to the
    documented repeat condition.

------------------------------------------------------------------------

## 11. Phase 8 --- Campaigns and audience targeting

### Backend tasks

1.  Implement campaign creation and retrieval.
2.  Store targeting criteria.
3.  Query companies by industry, location, company size and minimum
    intent score.
4.  Store matching company IDs in `CampaignAccounts`.
5.  Enforce unique campaign/company membership.
6.  Calculate campaign performance from related contacts, enquiries and
    lead conversions.
7.  Enforce marketing/admin permissions.

### Campaign API

-   [ ] `GET /api/campaigns`
-   [ ] `POST /api/campaigns`
-   [ ] `GET /api/campaigns/:id`
-   [ ] `PUT /api/campaigns/:id`
-   [ ] `DELETE /api/campaigns/:id`
-   [ ] `POST /api/campaigns/:id/refresh-audience`

### Frontend tasks

-   [ ] Build campaign list and details pages.
-   [ ] Build campaign creation/edit form.
-   [ ] Add industry, location, company size and minimum intent filters.
-   [ ] Display selected target companies.
-   [ ] Display campaign metrics supported by stored records.

### Scope note

Campaign creation, targeting and performance tracking are in scope.
Audience engagement may be simulated or recorded through the demo
website. Third-party email and advertising delivery are not required for
the first implementation.

### Acceptance criteria

-   [ ] Authorized marketing users can create campaigns.
-   [ ] Audience selection applies all configured filters.
-   [ ] Matching companies are associated through CampaignAccounts.
-   [ ] Duplicate campaign/company associations are prevented.
-   [ ] Campaign metrics are based on stored data, not hardcoded values.

------------------------------------------------------------------------

## 12. Phase 9 --- Tasks and follow-ups

### Backend tasks

-   [ ] Create tasks.
-   [ ] Assign tasks to users.
-   [ ] Optionally associate tasks with a company and/or lead.
-   [ ] Store due date and status.
-   [ ] Support task updates and status changes.
-   [ ] Apply role and record-level permissions.
-   [ ] Add the `assignedTo + status + dueDate` index.

### Tasks API

-   [ ] `GET /api/tasks`
-   [ ] `POST /api/tasks`
-   [ ] `PUT /api/tasks/:id`
-   [ ] `PATCH /api/tasks/:id/status`

### Frontend tasks

-   [ ] Build task list.
-   [ ] Build task create/edit form.
-   [ ] Show assigned user, due date and status.
-   [ ] Provide scoped task views for authenticated users.

### Acceptance criteria

-   [ ] Tasks can be created and assigned.
-   [ ] Optional company/lead references are validated.
-   [ ] Task status updates are validated.
-   [ ] Users see only tasks permitted by their scope.

------------------------------------------------------------------------

## 13. Phase 10 --- Persistent notifications and Socket.IO

### Notification service tasks

1.  Create notification records in MongoDB.
2.  Associate each notification with its recipient.
3.  Store related entity type and ID where applicable.
4.  Support listing notifications.
5.  Support marking a notification as read.
6.  Apply deduplication or transition rules for recurring conditions.

### Socket.IO tasks

-   [ ] Attach Socket.IO to the backend server.
-   [ ] Authenticate socket connections.
-   [ ] Join users only to authorized rooms, such as `user:<userId>`.
-   [ ] Emit events only to authorized recipients.
-   [ ] Never broadcast private notifications to all connected clients.
-   [ ] Persist the notification before or as part of emitting it.
-   [ ] Allow users to retrieve notifications after reconnecting.

### Event names

-   `notification:new`
-   `lead:assigned`
-   `lead:statusChanged`
-   `company:highIntent`
-   `task:dueSoon`
-   `campaign:targetReached`

### Notifications API

-   [ ] `GET /api/notifications`
-   [ ] `PATCH /api/notifications/:id/read`

### Frontend tasks

-   [ ] Connect using the authenticated socket session.
-   [ ] Listen for relevant events.
-   [ ] Update the notification UI when a new event arrives.
-   [ ] Fetch persisted notifications on page load/reconnect.
-   [ ] Support read/unread display.

### Acceptance criteria

-   [ ] A notification is saved in MongoDB.
-   [ ] The intended connected user receives the event.
-   [ ] Other users do not receive private notifications.
-   [ ] Offline users can retrieve notifications later.
-   [ ] Repeated high-intent conditions do not create repeated alerts
    without a new qualifying transition.

------------------------------------------------------------------------

## 14. Phase 11 --- Analytics and dashboard

Analytics must be generated from MongoDB records through backend
aggregation pipelines. Do not hardcode dashboard metrics or chart data
in React.

### Required metrics

-   Total companies.
-   Total contacts.
-   Total leads.
-   High-intent accounts.
-   Active campaigns.
-   Converted leads.
-   Conversion rate.
-   Revenue pipeline from open opportunities.

### Required chart datasets

-   Leads by status.
-   Companies by industry.
-   Monthly lead generation.
-   Campaign performance.
-   High-intent companies.
-   Sales representative performance.

### API endpoints

-   [ ] `GET /api/analytics/dashboard`
-   [ ] `GET /api/analytics/leads`
-   [ ] `GET /api/analytics/campaigns`
-   [ ] `GET /api/analytics/sales-representatives`

### Implementation tasks

1.  Identify the source collection and filter for each metric.
2.  Apply authenticated-user scope before aggregation.
3.  Use MongoDB aggregation to calculate counts, sums and grouped chart
    data.
4.  Define the conversion-rate denominator and document it.
5.  Return a consistent response shape for each chart.
6.  Build React metric cards and chart components.
7.  Include loading, empty and error states.

Example conversion-rate definition from the architecture:

``` text
conversion rate =
converted leads / all leads in the selected period
```

Keep the selected definition consistent across the application.

### Acceptance criteria

-   [ ] Dashboard metrics come from database records.
-   [ ] Chart series come from aggregation results.
-   [ ] Sales representatives do not receive organization-wide data if
    their scope is assigned records only.
-   [ ] Conversion-rate definition is documented and consistently
    applied.
-   [ ] Empty datasets are handled cleanly.

------------------------------------------------------------------------

## 15. Phase 12 --- Frontend pages and navigation

Use React Router and organize code by feature. Each feature should own
its page components, reusable feature components, hooks and API
functions.

### Routes

  -----------------------------------------------------------------------
  Route                   Page                    Access
  ----------------------- ----------------------- -----------------------
  `/login`, `/register`   Authentication          Public

  `/dashboard`            Business overview       Authenticated

  `/companies`,           Company list/details    Role/record scoped
  `/companies/:id`                                

  `/contacts`             Contact management      Role/record scoped

  `/leads`                Lead management         Role/record scoped

  `/campaigns`,           Campaigns/details       Marketing roles/Admin
  `/campaigns/:id`                                

  `/tasks`                Follow-up tasks         Authenticated, scoped

  `/notifications`        Notifications           Authenticated

  `/users`                User management         Admin

  `/profile`              User profile            Authenticated
  -----------------------------------------------------------------------

### Shared components

Build reusable components as needed: - `AppLayout` - `Sidebar` -
`Topbar` - `ProtectedRoute` - `RoleGuard` - `DataTable` - `Pagination` -
`SearchInput` - `FilterPanel` - `FormField` - `StatusBadge` -
`MetricCard` - `ChartCard` - `LoadingState` - `ErrorState`

### Frontend integration requirements

-   [ ] Configure one shared Axios or Fetch client.
-   [ ] Read API base URL from environment configuration.
-   [ ] Attach authentication according to the selected session
    strategy.
-   [ ] Handle common API errors centrally.
-   [ ] Debounce search input.
-   [ ] Use backend pagination, filtering and sorting.
-   [ ] Avoid duplicate frontend requests.
-   [ ] Avoid unnecessary React re-renders.
-   [ ] Show loading, empty, success and error states for data-driven
    screens.
-   [ ] Hide unavailable navigation items for usability, while retaining
    backend authorization.

------------------------------------------------------------------------

## 16. Phase 13 --- Security, reliability and performance hardening

### Security checklist

-   [ ] Use HTTPS in deployed environments.
-   [ ] Keep secrets in environment variables.
-   [ ] Commit only `.env.example`, never real credentials.
-   [ ] Hash passwords and never return `passwordHash`.
-   [ ] Validate and sanitize all backend inputs.
-   [ ] Apply authentication, role checks and record-level access
    checks.
-   [ ] Restrict CORS to trusted frontend origins.
-   [ ] Add rate limits to login and public activity-ingestion
    endpoints.
-   [ ] Set secure HTTP headers.
-   [ ] Limit request body sizes.
-   [ ] If Multer is used, restrict upload file types and sizes.
-   [ ] Avoid logging credentials, tokens or unnecessary personal data.
-   [ ] If cookie-based sessions are used, configure appropriate CSRF
    protection.

### Reliability checklist

-   [ ] Centralized error middleware.
-   [ ] Consistent error responses.
-   [ ] ObjectId validation and missing-record handling.
-   [ ] Unique event ID index.
-   [ ] Unique campaign-account compound index.
-   [ ] Idempotent activity ingestion.
-   [ ] Transaction use only where multi-document consistency requires
    it and the MongoDB deployment supports it.
-   [ ] Tests for scoring boundaries, duplicate events, permissions and
    lead status transitions.

### Performance checklist

-   [ ] Server-side pagination for large lists.
-   [ ] Indexes based on real query patterns.
-   [ ] Aggregation pipelines for dashboard summaries.
-   [ ] Debounced search.
-   [ ] Avoid duplicate frontend requests.
-   [ ] Select only fields needed by each response.
-   [ ] Paginate activity timelines.
-   [ ] Keep shared React components focused and avoid unnecessary
    re-renders.

------------------------------------------------------------------------

## 17. Phase 14 --- Testing plan

Test each feature when it is implemented, then test complete workflows
after integration.

### Model and service tests

-   [ ] Required fields and invalid values are rejected.
-   [ ] User email uniqueness works.
-   [ ] Activity event ID uniqueness works.
-   [ ] Campaign/company association uniqueness works.
-   [ ] Intent scoring returns the expected score and classification.
-   [ ] Score is capped at 100.
-   [ ] Repeated-visit bonus follows the documented condition.
-   [ ] Lead status transitions follow the implemented rules.

### API and authorization tests

-   [ ] Login success and failure.
-   [ ] Protected endpoint without authentication.
-   [ ] Invalid/expired token.
-   [ ] Role not permitted.
-   [ ] Record outside user's scope.
-   [ ] Invalid request body.
-   [ ] Invalid ObjectId.
-   [ ] Missing record.
-   [ ] Duplicate activity retry.
-   [ ] Pagination and filtering.
-   [ ] Consistent success/error responses.

### Integration tests

-   [ ] Create company and associate contacts.
-   [ ] Create lead and assign representative.
-   [ ] Record activity from demo website.
-   [ ] Verify activity persistence.
-   [ ] Verify intent score and classification update.
-   [ ] Verify high-intent notification persistence and delivery.
-   [ ] Create campaign and refresh audience.
-   [ ] Create and complete follow-up task.
-   [ ] Verify analytics reflect stored records.

### End-to-end test scenario

1.  Admin creates a user and a company.
2.  A contact is linked to the company.
3.  A sales representative creates or receives a lead.
4.  A visitor uses the demo website and performs tracked actions.
5.  The backend stores activities and calculates intent.
6.  The company becomes High intent when its score reaches the
    threshold.
7.  The relevant sales user receives a persisted notification and live
    event.
8.  A marketing manager creates a campaign using company filters and
    intent threshold.
9.  A sales representative manages a follow-up task.
10. Managers review updated analytics and conversions.

------------------------------------------------------------------------

## 18. Phase 15 --- Deployment

### Deployment arrangement

``` text
User Browser
    |
    +---- React frontend hosting
    |
    +---- HTTPS / WebSocket ---- Node.js + Express + Socket.IO backend
                                      |
                                      +---- Mongoose ---- MongoDB Atlas

Demo Website Hosting
    |
    +---- HTTPS activity events ---- Backend
```

### Deployment tasks

-   [ ] Configure production frontend environment.
-   [ ] Configure backend environment variables and secrets.
-   [ ] Configure production MongoDB connection.
-   [ ] Configure CORS for the trusted frontend origin.
-   [ ] Use HTTPS.
-   [ ] Confirm backend hosting supports persistent WebSocket
    connections for Socket.IO.
-   [ ] Confirm frontend API origin points to the deployed backend.
-   [ ] Confirm demo website can send activity events.
-   [ ] Confirm database indexes exist.
-   [ ] Confirm logs do not contain secrets or unnecessary personal
    data.
-   [ ] Test authentication, CRUD, tracking, scoring, notifications and
    analytics in the deployed environment.
-   [ ] Document setup and deployment steps in `README.md`.

------------------------------------------------------------------------

## 19. Final implementation order

Use this sequence as the project execution plan:

  ------------------------------------------------------------------------
                         Order Phase                 Deliverable
  ---------------------------- --------------------- ---------------------
                             1 Repository and        React, Express and
                               environment           MongoDB running

                             2 Database models       Nine collections,
                                                     references,
                                                     validation and
                                                     indexes

                             3 Backend foundation    Express app, config,
                                                     common responses and
                                                     error handling

                             4 Authentication and    Login, JWT
                               RBAC                  verification, roles
                                                     and record scope

                             5 Companies and         CRUD, search, filters
                               contacts              and pagination

                             6 Leads                 Creation, assignment,
                                                     status and notes

                             7 Demo website and      Demo pages and
                               tracking              activity ingestion

                             8 Intent scoring        Idempotent events,
                                                     score and
                                                     classification

                             9 Campaigns             Audience filters and
                                                     CampaignAccounts

                            10 Tasks and             Follow-ups,
                               notifications         persistence and
                                                     Socket.IO

                            11 Analytics             Aggregation endpoints
                                                     and dashboard charts

                            12 Frontend integration  Complete role-aware
                                                     screens and states

                            13 Testing and hardening Permissions, edge
                                                     cases, reliability
                                                     and performance

                            14 Deployment            Hosted application
                                                     and documented setup
  ------------------------------------------------------------------------

------------------------------------------------------------------------

## 20. Definition of done

The first implementation is ready for demonstration when:

-   [ ] All four roles can authenticate and are restricted to their
    permitted actions and records.
-   [ ] Admin can manage users and company records.
-   [ ] Companies can have contacts and leads.
-   [ ] Leads can be assigned and moved through supported statuses.
-   [ ] The demo website records the specified visitor actions.
-   [ ] The backend validates and stores activities idempotently.
-   [ ] Intent scores follow the specified weights, thresholds and cap.
-   [ ] High-intent notifications are persisted and delivered only to
    authorized users.
-   [ ] Marketing users can create campaigns and target matching
    companies.
-   [ ] Sales users can manage follow-up tasks.
-   [ ] Dashboard metrics and charts are backed by MongoDB data and
    respect user scope.
-   [ ] Search, filtering and pagination are handled by the backend.
-   [ ] Errors, validation, permissions and duplicate events are tested.
-   [ ] Environment setup and deployment instructions are documented.

------------------------------------------------------------------------

## 21. Optional future extension --- AI

Do not make AI a dependency of the initial core workflow. Once the
application is reliable, add an AI adapter behind backend services.

Potential extensions: - AI account summary using stored company
activities and lead history. - AI sales assistant answering questions
from authorized MarketPulse records. - Natural-language search converted
into validated company filters. - AI campaign description and content
generation.

Security requirements: - Apply the same user permissions to records
retrieved for AI prompts. - Do not expose records unavailable through
the regular API. - Treat model output as untrusted. - Validate generated
filters and actions before use.

------------------------------------------------------------------------

## 22. Implementation decisions to document

As implementation progresses, record the exact choices made for details
that the architecture intentionally leaves open:

-   Exact allowed lead statuses and transition rules.
-   Exact qualifying condition for a repeated website visit.
-   Visitor/session-to-company association method for the demo.
-   Authentication token transport and invalidation strategy.
-   Exact conversion-rate denominator.
-   Exact campaign engagement and performance event definitions.
-   Which roles can perform each create, update and delete operation.
-   Indexes justified by observed queries.
-   Any future background queue, cache or AI provider decision.

Do not silently change the architecture's core scope. If a decision
changes the behaviour or data model, update `architecture.md` and this
implementation guide together.

------------------------------------------------------------------------

**End of implementation guide.**
