# TalentBridge

> A role-based job application platform that connects candidates with recruiters through job listings, applications, and recruiter review workflows.

**React · Vite · Node.js · Express · MongoDB · Mongoose · Cloudinary**

## Product overview

TalentBridge has two distinct user journeys:

- **Candidates** create an account, browse and filter jobs, apply, and review their own applications.
- **Recruiters** create job listings, manage their own listings, and review candidates who applied to those jobs.

The API uses role checks to protect recruiter and candidate actions. Authentication is handled with JWT cookies; Cloudinary stores uploaded CVs, and Arcjet protects API routes.

## System design

```mermaid
flowchart LR
  Candidate[Candidate UI]
  Recruiter[Recruiter UI]
  Auth[AuthContext + JobContext]
  API[Express REST API]
  Guard[JWT auth + role checks]
  DB[(MongoDB via Mongoose)]
  Media[Cloudinary]
  Shield[Arcjet]
  Candidate --> Auth
  Recruiter --> Auth
  Auth -->|Axios requests with cookies| Shield
  Shield --> API
  API --> Guard
  Guard --> DB
  API -->|CV upload| Media
```

### Candidate application flow

1. The candidate filters available jobs by title/company, location, and employment type.
2. The candidate applies to a selected job; the API checks the candidate role and prevents duplicate applications.
3. The application is stored with references to the candidate and job, then appears in the candidate's application history.

### Recruiter review flow

1. A recruiter creates a listing tied to their recruiter account and company.
2. The recruiter views applications associated with their own job listings.
3. Ownership and role checks guard listing management and recruiter-only review routes.

## Repository structure

```text
.
├── backend/
│   ├── src/
│   │   ├── controllers/     # Auth, job, and application logic
│   │   ├── lib/             # Database, Cloudinary, and Arcjet setup
│   │   ├── middlewares/     # Auth, upload, and request protection
│   │   ├── models/          # User, Job, and Application documents
│   │   ├── routes/          # /api/auth, /api/jobs, /api/applications
│   │   ├── utils/           # JWT token helpers
│   │   └── server.js        # Express API entry point
│   └── .env.exemple         # Environment variable template (current filename)
├── frontend/
│   └── src/
│       ├── components/      # Job browsing, forms, and application views
│       ├── contexts/        # AuthContext and JobContext state
│       ├── hooks/           # Context access hooks
│       ├── lib/             # Axios API client
│       ├── pages/           # Jobs, Applications, Login, Signup
│       ├── App.jsx          # Role-aware routes
│       └── main.jsx         # React entry point
└── README.md
```

## Main API routes

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | Public | Register candidate or recruiter; accepts a CV upload |
| `POST` | `/api/auth/login` | Public | Sign in |
| `POST` | `/api/auth/logout` | Signed in | Clear the session |
| `GET` | `/api/auth/check` | Signed in | Restore the current session |
| `POST` | `/api/jobs/create` | Recruiter | Create a job listing |
| `GET` | `/api/jobs/get` | Signed in | Browse jobs |
| `GET` | `/api/jobs/get/:id` | Signed in | Read one job |
| `DELETE` | `/api/jobs/delete/:id` | Listing owner | Delete one of the recruiter's jobs |
| `POST` | `/api/applications/apply/:id` | Candidate | Apply to a job |
| `GET` | `/api/applications/my` | Candidate | List the candidate's applications |
| `GET` | `/api/applications/` | Recruiter | Review applications for the recruiter's jobs |

## Data model

| Model | Relationship | Purpose |
| --- | --- | --- |
| `User` | Has a candidate or recruiter role | Account, company/profile details, and optional CV |
| `Job` | Belongs to a recruiter | Title, company, location, employment type, and description |
| `Application` | References a candidate and a job | Connects a candidate to a submitted application |

## Run locally

**Requirements:** Node.js, npm, MongoDB, and Cloudinary credentials for CV upload features.

Copy `backend/.env.exemple` to `backend/.env`. Set `PORT=3000` because the development client calls `http://localhost:3000/api`, and set `CLIENT_URL` to the Vite origin.

```env
PORT=3000
MONGO_URL=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
JWT_SECRET=choose_a_long_random_secret
CLIENT_URL=http://localhost:5173
ARCJET_KEY=your_arcjet_key
ARCJET_ENV=development
```

Keep real credentials out of Git.

Terminal 1 — backend:

```bash
cd backend
npm install
npm run dev
```

Terminal 2 — frontend:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite.

## Scripts

- Backend: `npm run dev`
- Frontend: `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`

The backend development script runs `src/server.js` through `nodemon`.