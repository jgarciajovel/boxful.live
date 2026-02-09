# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Structure

This project is a monorepo-style setup containing a Node.js backend and a React frontend.

- **`backend/`**: Node.js + Express API.
- **`frontend/`**: React application built with Vite.
- **`SUPABASE.md`**: Instructions and schema definitions for the Supabase database.

## Development Commands

### Backend (`/backend`)

The backend is a simple Express server.

- **Install dependencies**: `npm install`
- **Start server**: `node index.js`
- **Environment**: Ensure `.env` is configured with `SUPABASE_URL` and `SUPABASE_KEY` as described in `SUPABASE.md`.

### Frontend (`/frontend`)

The frontend is a standard Vite + React application.

- **Install dependencies**: `npm install`
- **Start development server**: `npm run dev`
- **Build for production**: `npm run build`
- **Lint code**: `npm run lint`
- **Preview build**: `npm run preview`

## Architecture

### Backend
- **Entry Point**: `backend/index.js` initializes the Express app, middleware (CORS, JSON parsing), and routes.
- **Database Connection**: Uses Supabase. Connection details should be managed via environment variables.

### Frontend
- **Framework**: React 19.
- **Build Tool**: Vite.
- **Linting**: ESLint with React-specific plugins.

### Database
- **Provider**: Supabase.
- **Schema Management**: See `SUPABASE.md` for SQL definitions and setup instructions.
