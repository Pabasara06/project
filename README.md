# Module C - Maintenance & Incident Ticketing

This workspace contains a complete implementation for **Module C**:
- Spring Boot backend (REST APIs, validation, workflow control, role-based access checks)
- React frontend (Create Ticket, Ticket List, Ticket Details, Admin Panel)
- Image upload support (max 3 per ticket)
- Comment ownership rules (owner/admin)

## Project Structure

- `backend/` - Spring Boot API
- `frontend/` - React + Vite app

## Backend Setup

1. Open terminal in `backend/`.
2. Run:
   - `mvn spring-boot:run`
3. Backend runs at `http://localhost:8080`.

Notes:
- H2 in-memory DB is enabled.
- Demo users are seeded from `src/main/resources/data.sql`.
- Uploaded files are saved in `uploads/` and served from `/uploads/**`.

## Frontend Setup

1. Open terminal in `frontend/`.
2. Run:
   - `npm install`
   - `npm run dev`
3. Frontend runs at `http://localhost:5173`.

## Demo Users (Seeded)

- `Alice User` (`id=1`, `role=USER`)
- `Bob Admin` (`id=2`, `role=ADMIN`)
- `Charlie Tech` (`id=3`, `role=TECHNICIAN`)

Frontend has a user switcher, and backend expects these request headers for role checks:
- `X-User-Id`
- `X-User-Role`

## Required API Endpoints

### Tickets
- `POST /api/tickets` - Create ticket
- `GET /api/tickets` - Get tickets by role scope
- `GET /api/tickets/{id}` - Get ticket details
- `PUT /api/tickets/{id}/status` - Update workflow status
- `PUT /api/tickets/{id}/assign` - Assign technician (admin)
- `POST /api/tickets/{id}/comments` - Add comment
- `POST /api/tickets/{id}/upload` - Upload images (max 3)

### Comments
- `PUT /api/comments/{id}` - Edit own comment or admin
- `DELETE /api/comments/{id}` - Delete own comment or admin

### Users
- `GET /api/users` - List users (for UI selector)

## Workflow Rules

Valid transitions:
- `OPEN -> IN_PROGRESS -> RESOLVED -> CLOSED`

Admin-only action:
- Set status to `REJECTED` with required reject reason

Invalid jumps are blocked, for example:
- `OPEN -> CLOSED` (not allowed)

## Postman Testing Checklist

1. Create ticket as USER (`POST /api/tickets`).
2. Upload 1-3 images (`POST /api/tickets/{id}/upload`).
3. Try uploading more than 3 images total (expect rejection).
4. Assign technician as ADMIN (`PUT /api/tickets/{id}/assign`).
5. Update status as assigned TECHNICIAN (follow sequence).
6. Try invalid transition (expect validation error).
7. Add comment and edit/delete own comment.
8. Try deleting another user's comment as non-admin (expect forbidden).

## Bonus Implemented

- Priority color indicators in the frontend.
- Mobile-friendly responsive UI.
