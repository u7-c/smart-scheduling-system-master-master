# Smart Scheduling System (JUIT)

Smart Scheduling System is a Flask + Vanilla JavaScript project for timetable management, class rescheduling, and student shift requests.

This project is purely JUIT-oriented (Jaypee University of Information Technology) and was built for college-focused academic scheduling workflows.

## Authors

- Aryan Suneja
- Pushkar Mehra

## Key Features

- Role-based login for admin, teacher, and student
- Live timetable view with filtering and role-based dashboards
- Conflict-aware class updates and drag-and-drop rescheduling
- Auto validation for room/faculty/batch clashes
- Student shift request workflow with teacher approval/rejection
- Reschedule notification draft generation
- JSON-based storage (no external database required)

## Login Credentials and Access Rules

This build does not use password authentication.

Use these login rules:

| Role | What to enter | Password |
|---|---|---|
| Admin | Name must be exactly `admin` | Not required |
| Teacher | Name must match a teacher already present in timetable data (examples: `SMA`, `MGN`, `RVS`, `PKG`) | Not required |
| Student | Any student name + a valid batch from the dropdown (examples: `24A17`, `24J11`, `24W11`, `B21[24A14]`) | Not required |

Important:
- For students, batch must match exactly a batch present in the timetable dataset.
- For teachers, use the exact teacher code/name as shown by the system.
- This login flow is for project/demo usage and is not production-grade security.

## Tech Stack

- Backend: Python, Flask, Flask-CORS, PyJWT
- Frontend: HTML, CSS, Vanilla JavaScript
- Data storage: JSON files

## Project Structure

- `backend/app.py`: Flask APIs, auth logic, scheduling rules, JSON persistence
- `backend/timetable_cleaned.json`: source timetable dataset
- `backend/shift_requests.json`: shift request records
- `frontend/index.html`: main UI
- `frontend/script.js`: frontend app logic and API integration
- `frontend/style.css`: UI styling
- `frontend/timetable-generator.html`: timetable generator page
- `frontend/timetable-generator.js`: generator flow logic

## API Snapshot

- `GET /api/timetable`: fetch timetable
- `GET /api/meta`: fetch days, slots, batches, rooms, teachers
- `POST /api/auth/login`: role-based login
- `PUT /api/timetable/update`: update class details
- `POST /api/timetable/move`: move class with conflict checks
- `POST /api/reschedule/suggest`: suggest valid alternatives
- `POST /api/reschedule/confirm`: apply selected reschedule
- `POST /api/notifications/reschedule`: generate notification draft
- `GET /api/teacher/classes`: teacher-specific classes
- `POST /api/requests`: create student shift request
- `GET /api/requests/teacher`: list pending teacher requests
- `POST /api/requests/<request_id>/decision`: approve/reject request

## Run Locally (Windows)

1. Open terminal in project root.
2. Move to backend:

```bash
cd backend
```

3. Install dependencies:

```bash
pip install flask flask-cors pyjwt
```

4. Run server:

```bash
python app.py
```

5. Open in browser:

```text
http://127.0.0.1:5000
```

## Notes

- Timetable changes are persisted directly in JSON files.
- `/api/timetable/generate` random generation is disabled by design.
- JWT secret defaults to a development value and should be replaced for secure deployments.
