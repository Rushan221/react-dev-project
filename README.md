# React Dev Project - Job Network

A small React + Vite single-page application for browsing and managing job listings. This project is a study/exercise app that demonstrates React fundamentals, client-side routing, simple CRUD operations against a local JSON-backed API, and a clean component/layout structure.

## Features

- List jobs and view individual job details
- Add and edit jobs (client + json-server mock API)
- Responsive layout with a main layout, navbar, and cards
- Small component set: cards, listings, spinner, and pages for add/edit/view

## Tech stack

- React
- Vite
- json-server (for local mock REST API)
- React Router (implied by multiple pages)
- react-toastify (for toasts)

## Getting started

Requirements:

- Node.js (16+ recommended)
- npm or yarn

1. Install dependencies

```bash
npm install
# or
yarn
```

2. Run the mock API (json-server)

This project includes `jobs.json` at the project root under `src/` which is used as the database for `json-server` during development. Start json-server on port 5000 (or adjust as needed):

```bash
# install json-server globally or as dev dependency
npx json-server --watch src/jobs.json --port 5000
```

3. Start the dev server

```bash
npm run dev
# or
yarn dev
```

Open the app at the URL printed by Vite (usually http://localhost:5173).

## Available scripts

These are typical scripts found in a Vite + React project. Check `package.json` for the exact names and adjust if needed.

- `dev` - Start the Vite development server
- `build` - Build the app for production
- `preview` - Serve the production build locally

Example:

```bash
npm run dev
npm run build
npm run preview
```

## Project structure (important files)

- `index.html` - App entry
- `src/main.jsx` - React entry point
- `src/App.jsx` - Top-level component
- `src/pages/` - Page components (Home, Jobs, AddJobPage, EditJobPage, JobPage, NotFound)
- `src/components/` - Reusable components (Card, JobListing, Navbar, Spinner, etc.)
- `src/layouts/MainLayout.jsx` - Application layout wrapper
- `src/jobs.json` - Mock database used by `json-server`

## Notes for development

- The app expects a REST API shape matching the `jobs.json` file. If you change the structure, update components that access job fields accordingly.
- `react-toastify` is used for user notifications. Ensure it is imported/initialized where needed.
- Add tests and type-checking as next steps if you want stronger guarantees.

## Troubleshooting

- If Vite fails to start, confirm your Node version and installed dependencies.
- If the mock API returns 404s, confirm `json-server` is running against `src/jobs.json` and the port matches the API base URL used in the code.
