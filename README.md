# Multi-Tenant SaaS Notes Application

## Overview
This is a multi-tenant SaaS Notes Application built with Next.js, Prisma, PostgreSQL, and JWT authentication. It supports tenant isolation, role-based access, subscription limits, CRUD operations for notes, and a minimal frontend UI.

## Features
- Multi-tenancy with strict data isolation
- JWT-based authentication
- Role-based access control (Admin and Member)
- Subscription plans (Free and Pro)
- Notes CRUD operations
- Upgrade endpoint for subscription
- Health check endpoint
- Minimal frontend for login and notes management

## Multi-Tenancy Strategy
We use a shared schema with a `tenantId` column to isolate data between tenants.

## Predefined Test Accounts
All accounts use password: `password`
- admin@acme.test (Admin, tenant: Acme)
- user@acme.test (Member, tenant: Acme)
- admin@globex.test (Admin, tenant: Globex)
- user@globex.test (Member, tenant: Globex)

## API Endpoints
- `GET /api/health` – Health check
- `POST /api/login` – Login and receive JWT
- `POST /api/notes` – Create a note
- `GET /api/notes` – List all notes for the current tenant
- `GET /api/notes/:id` – Retrieve a specific note
- `PUT /api/notes/:id` – Update a note
- `DELETE /api/notes/:id` – Delete a note
- `POST /api/tenants/:slug/upgrade` – Upgrade tenant to Pro plan

## Deployment
The application is designed to be deployed on Vercel. Ensure environment variables are set:
- `DATABASE_URL`
- `JWT_SECRET`

## Frontend
- Login page
- Notes dashboard
- Upgrade prompt for Free plan tenants

## License
MIT
