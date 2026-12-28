# Studio 21

Studio 21 is a photography studio management system. Clients request photo and video projects. Managers assign photographers and editors, collect payment, and move each project through production. Staff upload media, complete tasks, and deliver finished work. The application includes role-based dashboards, messaging, meetings, invoices, and notifications.

The repository contains a Java Spring Boot API and a React single-page application.

## Features

### Accounts and access

- User registration and login with BCrypt password hashing
- Email-based two-factor authentication, with optional remembered devices
- Password reset by email code
- JWT authentication for API requests
- Role-based routing to client, manager, photographer, editor, admin, and support screens
- Admin user management: list users, change roles, delete users, and view system stats
- Profile updates for name, surname, and phone number

### Projects and production

- Clients submit project requests with title, description, requirements, type, and end date
- Managers review pending requests, assign photographers and editors, set a price, and send a payment request
- Stripe Checkout moves a paid project from pending to active and creates an invoice
- Active projects move through photographing and editing states
- Photographers and editors upload project media; final images can receive a Studio21 watermark
- Clients download finished media and browse a portfolio of completed projects
- Managers can finish a project or return it to the photographing stage

### Collaboration

- Tasks with assignment, status, priority, due date, and threaded replies
- Real-time chat over STOMP and SockJS, with message history stored in Firestore
- In-app notifications for project updates, payments, tasks, and meetings
- Client meeting requests with manager approval and a daily capacity check
- FullCalendar views of meetings, project dates, and task due dates
- Google Calendar OAuth connection and event listing
- Support users can send email through the backend mail service
- Client feedback with ratings, comments, and replies

### Billing

- Stripe Checkout payment links
- Invoice records for paid projects
- PDF financial reports generated from Stripe charges with iText

## Roles

| Code | Role | Typical access |
| --- | --- | --- |
| `c` | Client | Request projects, pay, view invoices, request meetings, download finished work |
| `m` | Manager | Review requests, assign teams, manage project state, handle meetings and reports |
| `p` | Photographer | Work assigned projects, upload media, manage tasks |
| `e` | Editor | Work assigned projects, upload final media, manage tasks |
| `a` | Admin | Manage users and roles, view system stats |
| `s` | Support | Client-style dashboard plus an email client |

New accounts default to the client role.

## Tech stack

### Backend

- Java 21
- Spring Boot 3.4.4
- Gradle 8.13 (wrapper included)
- Spring Web, Spring Security, Spring Mail, and Spring WebSocket
- Firebase Admin SDK 9.2.0 with Cloud Firestore
- JJWT 0.11.5
- Stripe Java SDK 24.6.0
- Google Calendar API and Google OAuth client libraries
- iText PDF 5.5.13.3

`spring-boot-starter-data-jpa` is declared in `backend/build.gradle`. JDBC auto-configuration is disabled in `application.properties`. Application data is stored in Firestore.

### Frontend

- React 18
- Vite 6
- React Router
- Material UI, Bootstrap, and MDB React UI Kit
- Axios
- STOMP.js and SockJS
- FullCalendar
- Stripe.js
- Firebase JavaScript SDK
- ESLint

### External services

- Google Cloud Firestore
- Gmail SMTP
- Stripe
- Google Calendar OAuth

## Architecture

The React app runs on Vite and talks to the Spring Boot API over HTTP. Some screens call `http://localhost:8080` directly. The Vite dev server also proxies `/api` to port 8080.

The API is organized as controllers, services, models, and DTOs. `FirestoreService` reads and writes Firestore collections. `JwtAuthenticationFilter` validates bearer tokens on protected routes. Chat uses a STOMP endpoint at `/ws`.

Project records live in three Firestore collections that match the production lifecycle:

1. `pending_projects` — client requests and unpaid assignments
2. `active_projects` — paid work in photographing or editing
3. `finished_projects` — completed work shown in the client portfolio

Other collections include `users`, `tasks`, `task_replies`, `invoices`, `messages`, `notifications`, `meetings`, `feedback`, `project_teams`, `portfolios`, `reset_codes`, `two_factor_codes`, and `remembered_devices`.

Uploaded project media is stored as Base64 content on the project document. A separate file upload API writes files to the local directory named by `file.upload-dir`.

Local development expects:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8080`

CORS and several redirect URLs in the source are set to those local origins.

## Getting started

### Prerequisites

- JDK 21
- Node.js and npm
- A Firebase project with Cloud Firestore enabled
- SMTP credentials for outbound mail
- Stripe and Google OAuth credentials for payment and calendar features

### Backend configuration

Place a Firebase service account file at:

```text
backend/src/main/resources/firebase-config.json
```

`FirebaseConfig` loads this file from the classpath. `Application` also looks for the same path relative to the process working directory.

Set mail and upload properties in `backend/src/main/resources/application.properties`:

- `spring.mail.host`
- `spring.mail.port`
- `spring.mail.username`
- `spring.mail.password`
- `spring.mail.properties.mail.smtp.auth`
- `spring.mail.properties.mail.smtp.starttls.enable`
- `spring.servlet.multipart.enabled`
- `spring.servlet.multipart.file-size-threshold`
- `spring.servlet.multipart.max-file-size`
- `spring.servlet.multipart.max-request-size`
- `file.upload-dir`

Stripe, Google OAuth, and the Firebase web client settings are defined in source files:

- `backend/src/main/java/main/service/StripeService.java`
- `backend/src/main/java/main/controller/PaymentController.java`
- `backend/src/main/java/main/config/GoogleOAuthConfig.java`
- `backend/src/main/java/main/service/GoogleCalendarService.java`
- `frontend/src/Firebase.js`

The backend does not read environment variables for these values.

### Run the backend

From the `backend` directory:

```bash
./gradlew bootRun
```

On Windows:

```bat
gradlew.bat bootRun
```

To compile and run tests:

```bash
./gradlew build
```

The API listens on port 8080.

### Run the frontend

From the `frontend` directory:

```bash
npm install
npm run dev
```

The Vite development server listens on port 5173.

Other frontend scripts:

```bash
npm run build
npm run preview
npm run lint
```

`frontend/firebase.json` configures Firebase Hosting to serve the `dist` build and rewrite routes to `index.html`.

## Project structure

```text
.
├── backend/
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradlew
│   ├── src/main/java/main/
│   │   ├── Application.java
│   │   ├── config/          # Security, JWT, CORS, Firebase, WebSocket, Google OAuth
│   │   ├── controller/      # REST and WebSocket endpoints
│   │   ├── dto/
│   │   ├── model/           # User, Project, Task, Invoice, Meeting, and related types
│   │   ├── service/         # Firestore, email, files, Stripe, Google Calendar
│   │   └── util/JwtUtil.java
│   ├── src/main/resources/
│   │   ├── application.properties
│   │   └── firebase-config.json
│   └── uploads/             # Local file storage
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── firebase.json
    └── src/
        ├── main.jsx
        ├── Login.jsx, Signup.jsx, dashboard screens
        ├── routes/AppRoutes.jsx
        └── components/      # Layout, projects, tasks, invoices, messages, and related UI
```

## Main API areas

| Path | Purpose |
| --- | --- |
| `/api/users` | Signup, login, 2FA, password reset, profile |
| `/api/admin` | User administration and stats |
| `/api/projects`, `/api/client-projects`, `/api/staff-projects` | Project lists by role |
| `/api/pending-projects`, `/api/active_projects`, `/api/finished_projects` | Project lifecycle |
| `/api/upload_media`, `/api/upload_final_media`, `/api/download_media` | Project media |
| `/api/payment` | Stripe Checkout and webhook |
| `/api/invoices` | Invoices and financial PDF reports |
| `/api/tasks` | Tasks and replies |
| `/api/messages`, `/ws` | Chat history and real-time messaging |
| `/api/meetings` | Meeting requests and availability |
| `/api/notifications` | In-app notifications |
| `/api/feedback` | Ratings and comments |
| `/api/portfolio` | Finished client work |
| `/api/email` | Outbound email |
| `/google`, `/api/google` | Google Calendar OAuth and events |
| `/api/files` | Local file upload and download |
