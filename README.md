# CampusPulse

**A Role-Based Campus Event Management Platform**

CampusPulse is an open-source campus event management platform built with **Python, Flask and PostgreSQL**. It provides a centralized environment where students can discover and register for campus events, organizers can create and manage events, and administrators can oversee platform activities.

The goal of CampusPulse is to simplify campus event management through an organized, accessible and role-based web application.

---

## Key Features

### Student Portal
- Secure student registration and authentication.
- Browse and discover published campus events.
- Register for available events.
- Cancel existing event registrations.
- View personal event registrations.
- Access a dedicated student dashboard.

### Organizer Portal
- Create and manage campus events.
- Save events as drafts before publication.
- Edit and publish owned events.
- Configure event schedules, venues and categories.
- Set registration deadlines and participant capacity.
- View registered participants and event registrations.
- Manage events through a dedicated organizer dashboard.

### Administrator Portal
- Access platform statistics and administrative information.
- Browse and filter student and organizer accounts.
- Monitor platform events and update event statuses.
- View and manage event registrations.
- Access a dedicated administration dashboard.

---

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python 3, Flask |
| Database | PostgreSQL |
| ORM | Flask-SQLAlchemy, SQLAlchemy |
| Authentication | Flask sessions, Werkzeug password hashing |
| Forms and Validation | Flask-WTF, WTForms |
| Frontend | HTML5, CSS3, JavaScript |
| Application Server | Gunicorn |
| Configuration | Python dotenv |

---

## Project Architecture

```text
CampusPulse/
│
├── campuspulse/
│   ├── __init__.py
│   ├── models.py
│   ├── routes.py
│   │
│   ├── static/
│   │   ├── css/
│   │   └── js/
│   │
│   └── templates/
│
├── create_admin.py
├── run.py
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

**Core application modules:**

- `__init__.py` — Flask application factory and page routes.
- `models.py` — Database models for users, events and registrations.
- `routes.py` — Authentication, event management and administrative APIs.
- `static/` — Frontend stylesheets and JavaScript assets.
- `templates/` — HTML templates for application pages.
- `create_admin.py` — Interactive administrator account creation utility.
- `run.py` — Application entry point.

---

## Getting Started

Follow these instructions to set up CampusPulse locally.

### Prerequisites

Make sure you have the following installed:

- Python 3.10 or newer
- PostgreSQL
- pip (Python package manager)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/SayanPal-Adi/CampusPulse.git
cd CampusPulse
```

### 2. Create a virtual environment

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows**

```powershell
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```dotenv
SECRET_KEY=your-secure-secret-key
DATABASE_URL=postgresql://username:password@localhost:5432/campuspulse
```

Replace the example database credentials with your actual PostgreSQL configuration.

**Important:** Never commit your `.env` file, database credentials or secret keys to GitHub.

### 5. Configure the database

1. Create a PostgreSQL database named `campuspulse`.
2. Configure the database connection in `.env`.
3. Ensure the PostgreSQL UUID functionality required by the application is available.
4. Prepare the database schema according to the models defined in `campuspulse/models.py`.

For production deployments and future schema changes, a database migration workflow is recommended.

### 6. Run the application

Start the Flask application:

```bash
python run.py
```

Open the following URL in your browser:

```text
http://127.0.0.1:2807
```

---

## Database Health Check

CampusPulse provides a database connectivity endpoint.

Visit:

```text
http://127.0.0.1:2807/health/db
```

A successful database connection returns:

```json
{
  "database": "connected"
}
```

---

## Account Management

CampusPulse includes an administrator account creation utility.

Run:

```bash
python create_admin.py
```

Follow the interactive instructions to create an administrator account.

Additional account utilities are available for local development and testing. Test credentials should never be exposed or reused in production.

---

## Application Routes

| Route | Description |
|---|---|
| `/` | Home page and published events |
| `/login` | User login |
| `/register` | Student and organizer registration |
| `/student-dashboard` | Student dashboard |
| `/organizer-dashboard` | Organizer dashboard |
| `/admin-dashboard` | Administrator dashboard |
| `/health/db` | Database connectivity check |

---

## Security and Development Notes

CampusPulse incorporates several security-conscious development practices:

- Passwords are stored using Werkzeug password hashing.
- Application secrets and database credentials are managed through environment variables.
- Session cookies are configured with HTTP-only and SameSite protections.
- Event creation validates schedules, deadlines, capacities and required fields.
- Role-based permissions distinguish student, organizer and administrator functionality.

**Production considerations:**

- Deploy behind an HTTPS-enabled reverse proxy.
- Use a strong, randomly generated application secret.
- Enable secure session cookies when deployed over HTTPS.
- Keep dependencies updated.
- Configure database backups and a proper migration workflow.
- Never expose development credentials or debugging information.

---

## Contributing

Contributions, suggestions and improvements are welcome!

If you would like to contribute:

1. Fork this repository.
2. Create a new branch for your changes.
3. Implement and test your improvements.
4. Ensure that sensitive configuration and credentials are not committed.
5. Submit a pull request with a clear description of your changes.

For significant changes, consider opening an issue first to discuss the proposed implementation.

---

## Future Improvements

Potential areas for further development include:

- Email notifications and event reminders.
- Event search and advanced filtering.
- Event analytics and reporting.
- Automated database migrations.
- Improved accessibility and responsive design.
- Automated testing and continuous integration.

---

## License

CampusPulse is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for complete licensing information.

Copyright (c) 2026 Sayan Pal.

---

## Author

**Sayan Pal**

Computer Science and Engineering Student  
Open-Source Developer

- GitHub: [@SayanPal-Adi](https://github.com/SayanPal-Adi)
- Project: [CampusPulse](https://github.com/SayanPal-Adi/CampusPulse)

---

*CampusPulse — Bringing Campus Events Together.*