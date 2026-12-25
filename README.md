# CampusPulse

CampusPulse is a role-based campus event platform built with Flask. It enables students to discover and register for events, organizers to create and manage events, and administrators to monitor users, events, and registrations.

## Key Features

### Students

- Create an account and log in securely
- Browse published campus events
- Register for events and cancel registrations
- View personal event registrations

### Organizers

- Create event drafts with schedules, venues, categories, deadlines, and capacity limits
- Edit and publish owned events
- View event registrations and participant details
- Manage events from a dedicated organizer dashboard

### Administrators

- View platform statistics
- Browse and filter student and organizer accounts
- Monitor events and update event status
- View and manage platform registrations

## Technology Stack

- **Backend:** Python 3 and Flask
- **Authentication:** Flask-Login patterns, Flask sessions, and Werkzeug password hashing
- **Database:** PostgreSQL
- **ORM:** Flask-SQLAlchemy and SQLAlchemy
- **Forms and validation:** Flask-WTF and WTForms
- **Frontend:** HTML, CSS, and JavaScript
- **Deployment:** Gunicorn

## Project Structure

```text
CampusPulse/
├── campuspulse/
│   ├── __init__.py          # Flask application factory and page routes
│   ├── models.py            # User, Event, and Registration models
│   ├── routes.py            # Authentication, event, and admin APIs
│   ├── static/              # CSS and JavaScript assets
│   └── templates/           # HTML templates
├── create_admin.py          # Administrator account setup utility
├── run.py                   # Application entry point
├── requirements.txt         # Python dependencies
└── README.md
```

## Prerequisites

- Python 3.10 or newer
- PostgreSQL
- A configured PostgreSQL database with the UUID functions used by the models

## Local Setup

### 1. Clone and enter the project

```bash
git clone <repository-url>
cd CampusPulse
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows, activate the environment with:

```powershell
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret
DATABASE_URL=postgresql://username:password@localhost:5432/campuspulse
```

Both variables are required. Do not commit `.env` or real credentials to source control.

### 5. Prepare the database

The application uses SQLAlchemy models with PostgreSQL UUID columns. Before starting it, create the PostgreSQL database and ensure the required tables and PostgreSQL functions are available.

The database schema is represented by `campuspulse/models.py`. Add a migration workflow before deploying or applying future schema changes.

### 6. Run the application

```bash
python run.py
```

The development server is available at:

```text
http://127.0.0.1:2807
```

## Database and Health Checks

Check database connectivity at:

```text
http://127.0.0.1:2807/health/db
```

A successful check returns:

```json
{"database": "connected"}
```

## Account and Data Utilities

Create an administrator account interactively:

```bash
python create_admin.py
```

Additional account utilities are included for local setup and testing. Do not use or expose test credentials in production.

## Main Application Areas

- `/` — Home page and published event list
- `/login` — Login page
- `/register` — Student or organizer registration
- `/student-dashboard` — Student workspace
- `/organizer-dashboard` — Organizer workspace
- `/admin-dashboard` — Administrator workspace
- `/health/db` — Database health check

## Development Notes

- Event creation validates time zones, future start times, deadlines, capacities, and required fields.
- The data model is defined in `campuspulse/models.py`.
- API routes are implemented in `campuspulse/routes.py`.
- The application is intended to use an HTTPS reverse proxy and a strong secret key in production.
- Session cookies are currently configured as HTTP-only and SameSite `Lax`; set secure-cookie settings appropriately when deployed over HTTPS.

## Contributing

Contributions are welcome. Before submitting a change:

1. Create a focused branch.
2. Keep configuration and secrets out of commits.
3. Test authentication, role permissions, event validation, and database access.
4. Document new environment variables or setup steps.

## License

This project is licensed under the [MIT License](LICENSE). Copyright (c) 2026 CampusPulse contributors.
