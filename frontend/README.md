# TalentBridge frontend

This folder contains the React and Vite client for [TalentBridge](../README.md), with separate candidate and recruiter experiences. `AuthContext` manages the signed-in user, while `JobContext` loads and updates job listings through the Axios API client.

## Run the client

```bash
npm install
npm run dev
```

In development, the client expects the API at `http://localhost:3000/api`. See the [root README](../README.md) for the role-based system design, API routes, environment configuration, and full setup.

## Scripts

```bash
npm run build
npm run lint
npm run preview
```