# PEND Backend - Django Application

## 📋 Overview

The backend is built with Django `>=6.1.4,<6.2` and provides a robust, scalable foundation for the PEND boilerplate. It implements a multi-tenant, headless architecture with support for REST, GraphQL, and FastAPI edge services.

## 🏗️ Architecture

### Core Technologies

- **Django `>=6.1.4,<6.2`** - Main Application Framework
- **Django REST Framework `>=3.18.3,<4.0`** - RESTful API
- **Graphene-Django `3.2.3`** - GraphQL API
- **FastAPI `>=0.168.4,<1.0`** - Edge Services for High-Performance Endpoints
- **PostgreSQL 15** - Primary Database
- **Redis `>=8.2.1,<9.0`** - Caching & Task Queue
- **Celery `>=5.7.0,<6.0`** - Asynchronous Task Processing
- **JWT (`RSA256`)** - Secure Authentication

### Design Patterns

- **Multi-Tenant** - Tenant Isolation at Application Level
- **Headless CMS** - APIs consumed by Web, Mobile, and 3rd Party Clients
- **Event-Driven** - Asynchronous Operations via Celery
- **Micro-Services** - FastAPI Edge Services for specialized use cases
- **Issue-Driven Development (IDD)** - Strict Issue-to-Branch-to-PR workflow ensuring all changes map back to tracked GitHub issues.
- **Artificial Intelligence Test-Driven Development Life Cycle (AITDDLC)** - Enforced Red-Green-Refactor Development Cycle leveraging local AI agent execution harnesses (`.mcp/harness/`).

## 📁 Directory Structure

```
backend/
│   ├── apps/
│   │   ├── authentication/
│   │   │   ├── migrations/
│   │   │   │   └── __init__.py
│   │   │   ├── __init__.py
│   │   │   ├── admin.py
│   │   │   ├── apps.py
│   │   │   ├── models.py
│   │   │   ├── tests.py
│   │   │   └── views.py
│   │   ├── tenants/
│   │   │   ├── migrations/
│   │   │   │   └── __init__.py
│   │   │   ├── __init__.py
│   │   │   ├── admin.py
│   │   │   ├── apps.py
│   │   │   ├── models.py
│   │   │   ├── tests.py
│   │   │   └── views.py
│   │   ├── users/
│   │   │   ├── migrations/
│   │   │   │   └── __init__.py
│   │   │   ├── __init__.py
│   │   │   ├── admin.py
│   │   │   ├── apps.py
│   │   │   ├── models.py
│   │   │   ├── tests.py
│   │   │   └── views.py
│   │   └── __init__.py
│   ├── core/
│   │   ├── settings/
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── development.py
│   │   │   ├── production.py
│   │   │   └── staging.py
│   │   ├── __init__.py
│   │   ├── asgi.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── logs/
│   │   └── .gitkeep
│   ├── mcp_server/
│   │   ├── routes/
│   │   │   ├── agent.py
│   │   │   ├── filesystem.py
│   │   │   ├── llm.py
│   │   │   ├── terminal.py
│   │   │   ├── ws_filesystem.py
│   │   │   └── ws_terminal.py
│   │   ├── services/
│   │   │   ├── agent_router.py
│   │   │   ├── codebase_watcher.py
│   │   │   ├── document_indexer.py
│   │   │   ├── gemini_agent_runner.py
│   │   │   ├── hybrid_engine.py
│   │   │   ├── quota_manager.py
│   │   │   ├── vector_store.py
│   │   │   └── websocket_manager.py
│   │   ├── tools/
│   │   │   ├── __init__.py
│   │   │   ├── file_system_io.py
│   │   │   ├── mcp_token_reader.py
│   │   │   ├── pgvector_rag.py
│   │   │   ├── searxng_search.py
│   │   │   └── terminal_exec.py
│   │   ├── config.py
│   │   └── main.py
│   ├── shared/
│   │   ├── exceptions/
│   │   │   └── __init__.py
│   │   ├── middleware/
│   │   │   └── __init__.py
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   └── inspectors.py
│   │   └── __init__.py
│   ├── .dockerignore
│   ├── .env.example
│   ├── .flake8
│   ├── .gitignore
│   ├── Dockerfile
│   ├── manage.py
│   ├── pyproject.toml
│   ├── pytest.ini
│   ├── README.md
│   ├── requirements-dev.txt
│   └── requirements.txt
```

## 🚀 Getting Started

### Prerequisites

- Python 3.13+
- PostgreSQL 15+
- Redis >=8.2.1,<9.0
- Docker & Docker Compose (**Recommended**)

### Initial Setup

#### Option 1 : Using Setup Script (Recommended)

```bash
# From Project Root
./scripts/setup.sh
```

#### Option 2 : Manual Setup

```bash
# 1. Create Virtual Environment
cd backend
python3 -m venv venv

# 2. Activate Virtual Environment
source venv/bin/activate  # Linux / MacOS
# or
venv\Scripts\activate     # Windows

# 3. Install Dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# 4. Copy Environment File
cp .env.example .env

# 5. Generate SECRET_KEY
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# 6. Update .env with your SECRET_KEY & Database Credentials

# 7. Start Docker Services (From Project Root)
docker-compose up -d postgres redis

# 8. Run Migrations
python manage.py migrate

# 9. Create SuperUser (Optional)
python manage.py createsuperuser
```

### Configuration

#### Environment Variables (.env)

```bash
# Database
DATABASE_URL=postgresql://pend_app_user:your_password@localhost:5432/pend

# Django
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DJANGO_SETTINGS_MODULE=core.settings.development

# JWT
JWT_SECRET_KEY=your-jwt-secret-key-here
JWT_ALGORITHM=RS256
JWT_ACCESS_TOKEN_LIFETIME=15  # Minutes
JWT_REFRESH_TOKEN_LIFETIME=7  # Days

# Redis
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/1

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000

# Email (Optional)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
```

#### Settings Structure

The Project uses Environment-Specific Settings :

**`core/settings/base.py`** : Shared Configuration for All Environments
**`core/settings/development.py`** : Local Development Settings
**`core/settings/staging.py`** : Staging Environment Settings
**`core/settings/production.py`** : Production Environment Settings

Set the Environment using :

```bash
export DJANGO_SETTINGS_MODULE=core.settings.development
```

## 🔧 Development

### Running the Development Server

```bash
# Activate Virtual Environment
source venv/bin/activate

# Run Django Development Server
python manage.py runserver

# Or Use the Development Script (From Project Root)
./scripts/dev-start.sh
```

The server will be available at :

- API : http://localhost:8000
- Admin : http://localhost:8000/admin/
- Swagger Documentation : http://localhost:8000/swagger/
- Redoc : http://localhost:8000/redoc/

### Running Celery Worker

```bash
# In A Separate Terminal
source venv/bin/activate
celery -A core worker -l info
```

### Running Celery Beat (Scheduled Tasks)

```bash
# In A Separate Terminal
source venv/bin/activate
celery -A core beat -l info
```

## 🧪 Testing

### Running Tests

```bash
# Activate Virtual Environment
source venv/bin/activate

# Run All tTests
pytest

# Run with Coverage
pytest --cov

# Run Specific Test File
pytest apps/users/tests.py

# Run Specific Test
pytest apps/users/tests.py::TestUserModel::test_create_user

# Run with Verbose Output
pytest -v

# Run & Stop at First Failure
pytest -x
```

### AITDDLC (AI Test-Driven Development Life-Cycle) Flow

When developing using local AI Agents (Cursor / MCP):

1. **Red Phase** : Write or generate failing Unit/Integration Tests (`pytest apps/<app_name>/tests.py`).
2. **Green Phase** : Implement minimal Business Logic until `pytest` passes.
3. **Refactor Phase** : Run Quality Checks (`black . && isort . && flake8 .`) & optimize while keeping `pytest` passing.

### Test Coverage Report

```bash
pytest --cov --cov-report=html
# Open htmlcov/index.html in browser
```

## 🏗️ Development Workflow

### Creating A New Application

```bash
# Create the Application
python manage.py startapp app_name apps/app_name

# Update "apps/app_name/apps.py"
class AppNameConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'apps.app_name'

# Add to INSTALLED_APPS in "core/settings/base.py"
INSTALLED_APPS = [
    # ...
    'apps.app_name',
]
```

### Creating Migrations

```bash
# Create Migrations for All Applications
python manage.py makemigrations

# Create Migration for Specific Application
python manage.py makemigrations app_name

# Apply Migrations
python manage.py migrate

# Show Migration Status
python manage.py showmigrations
```

### Database Management

```bash
# Access Django Shell
python manage.py shell

# Access Database Shell
python manage.py dbshell

# Create SuperUser
python manage.py createsuperuser

# Collect Static Files
python manage.py collectstatic

# Clear Cache
python manage.py clear_cache  # If Custom Command Exists
```

### Code Quality

```bash
# Format Code with Black
black .

# Sort Imports with isort
isort .

# Lint with Flake8
flake8 .

# Run All Quality Checks
black . && isort . && flake8 .
```

## 📦 Dependencies

### Production Dependencies (requirements.txt)

- Django `>=6.1.4,<6.2` (LTS)
- djangorestframework `>=3.18.3,<4.0`
- django-cors-headers `4.9+`
- psycopg2-binary `>=2.9.13,<3.0`
- django-environ `>=0.14.0,<1.0`
- drf-yasg `>=1.21.18,<2.0` (API Documentation)
- djangorestframework-simplejwt `5.5.1+` (JWT Auth)
- django-filter `>=26.2,<27.0`
- graphene-django `3.2.3+`
- fastapi `>=0.168.4,<1.0`
- uvicorn `>=0.58.0,<1.0`
- pydantic `>=2.14.4,<3.0`
- celery `>=5.7.0,<6.0`
- redis `>=8.2.1,<9.0`
- gunicorn `>=27.0.1,<28.0`
- whitenoise `>=6.12.0,<7.0`

### Development Dependencies (requirements-dev.txt)

- pytest `>=9.2.0,<10.0`
- pytest-django `>=4.14.0,<5.0`
- pytest-cov `>=7.1.0,<8.0`
- black `>=26.12.0,<27.0`
- flake8 `>=7.5.0,<8.0`
- isort `>=9.0.2,<10.0`
- ipython `>=9.19.1,<10.0`
- django-debug-toolbar `>=9.0.0,<10.0`
- django-extensions `4.1+`
- factory-boy `3.3.3+` (Test Factories)
- faker `>=40.83.0,<41.0` (Fake Data Generation)

## 🔒 Security

### Authentication

- JWT Tokens with RSA256 Algorithm
- Access Tokens : 15 Minutes Lifetime
- Refresh Tokens : 7 Days Lifetime
- Token Blacklisting Supported

### Best Practices

1. **Never Commit `.env` Files** : Use `.env.example` as Template
2. **Use Strong `SECRET_KEY`** - Generate with Django's Utility
3. **Change Default Passwords** - Especially for Database Users
4. **Enable HTTPS in Production** - Use SSL/TLS Certificates
5. **Use Environment Variables** - For All Sensitive Configuration
6. **Keep Dependencies Updated** - Run `pip list --outdated` Regularly
7. **Run Security Checks** - Use `python manage.py check --deploy`

### Database Security

- Separate User Roles (Application User Vs. Read-Only)
- Audit Logging Enabled for All Changes
- Prepared Statements prevent SQL Injection
- Row-Level Security for Multi-Tenant Data

## 🐳 Docker

### Building the Image

```bash
# From Project Root
docker-compose build backend
```

### Running with Docker Compose

```bash
# Start All Services
docker-compose up -d

# View Logs
docker-compose logs -f backend

# Run Migrations
docker-compose exec backend python manage.py migrate

# Create SuperUser
docker-compose exec backend python manage.py createsuperuser

# Access Shell
docker-compose exec backend python manage.py shell
```

### Dockerfile

The Dockerfile uses Python 3.13 Slim Image & includes:

- System Dependencies
- Python Dependencies
- Static Files Collection
- Gunicorn WSGI Server

## 📚 API Documentation

### Swagger User Interface (UI)

Interactive API Documentation available at :

- Development : http://localhost:8000/swagger/
- Staging : https://staging-api.example.com/swagger/
- Production : https://api.example.com/swagger/

#### ⚠️ Note on API Filtering & Swagger

With the upgrade to `django-filter` >=26.2,<27.0, Automatic Schema Generation for `drf-yasg` has been removed by the Package Maintainers.

**Impact** : Filter Fields (Query Parameters) may not automatically appear in the Swagger UI.

**Workaround** : To display Filters in Swagger, you must manually define them using the `@swagger_auto_schema` Decorator on your ViewSets :

```python
@swagger_auto_schema(
    manual_parameters=[
        openapi.Parameter('your_field', openapi.IN_QUERY, type=openapi.TYPE_STRING)
    ]
)
def list(self, request, *args, **kwargs):
    ...
```

### ReDoc

Alternative API Documentation at :

- Development : http://localhost:8000/redoc/

### GraphQL Playground

GraphQL Interface available at :

- Development : http://localhost:8000/graphql/

## 🔍 Debugging

### Django Debug Toolbar

Available in Development Mode at : http://localhost:8000/**debug**/

### Logging

Logs are stored in the `logs/` Directory:

- `django.log` : Main Application Log
- `celery.log` - Celery Task Log
- `error.log` - Error Log

View Logs :

```bash
# Watch Django Logs
tail -f logs/django.log

# Watch Celery Logs
tail -f logs/celery.log

# Watch Errors
tail -f logs/error.log
```

### IPython Shell

Enhanced Django Shell with IPython :

```bash
python manage.py shell
```

## 🚀 Production Deployment

### Pre-Deployment Checklist

- [ ] Set `DEBUG=False`
- [ ] Configure `ALLOWED_HOSTS`
- [ ] Set Strong `SECRET_KEY`
- [ ] Configure Production Database
- [ ] Setup Redis for Production
- [ ] Configure Email Backend
- [ ] Enable HTTPS/SSL
- [ ] Setup Static Files Serving
- [ ] Configure Logging
- [ ] Run Security Check : `python manage.py check --deploy`
- [ ] Run Migrations : `python manage.py migrate`
- [ ] Collect Static Files : `python manage.py collectstatic`
- [ ] Create SuperUser : `python manage.py createsuperuser`

### Production Server

```bash
# Using Gunicorn
gunicorn core.wsgi:application --bind 0.0.0.0:8000 --workers 4

# With Environment Variables
DJANGO_SETTINGS_MODULE=core.settings.production gunicorn core.wsgi:application
```

### Environment Variables (Production)

```bash
DJANGO_SETTINGS_MODULE=core.settings.production
SECRET_KEY=your-production-secret-key
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
DATABASE_URL=postgresql://user:password@host:5432/dbname
REDIS_URL=redis://redis-host:6379/0
CORS_ALLOWED_ORIGINS=https://yourdomain.com
```

## 📝 Common Tasks

### Reset Database

```bash
# Drop & Recreate Database
python manage.py flush

# Or Using Docker
docker-compose down -v
docker-compose up -d postgres
python manage.py migrate
```

### Backup Database

```bash
# Using Django
python manage.py dumpdata > backup.json

# Using PostgreSQL
docker-compose exec postgres pg_dump -U postgres pend > backup.sql
```

### Restore Database

```bash
# Using Django
python manage.py loaddata backup.json

# Using PostgreSQL
docker-compose exec -T postgres psql -U postgres pend < backup.sql
```

## 🐛 Troubleshooting

### Common Issues

**❌ Issue : "ModuleNotFoundError: No module named `apps`"**

```bash
# ✅ Solution : Make sure you're in the "backend" Directory and "venv" is Activated
cd backend
source venv/bin/activate
```

**❌ Issue : "`django.db.utils.OperationalError`: could not connect to server"**

```bash
# ✅ Solution : Make sure PostgreSQL is running
docker-compose up -d postgres
```

**❌ Issue : "FATAL: password authentication failed"**

```bash
# ✅ Solution : Update "DATABASE_URL" in ".env" with correct credentials
# Default : postgresql://pend_app_user:your_password@localhost:5432/pend
```

**❌ Issue : "CommandError: You must set `settings.ALLOWED_HOSTS`"**

```bash
# ✅ Solution : Add your hostname to "ALLOWED_HOSTS" in settings
ALLOWED_HOSTS=localhost,127.0.0.1,yourdomain.com
```

## 📖 Additional Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [Graphene-Django](https://docs.graphene-python.org/projects/django/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Celery Documentation](https://docs.celeryproject.org/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## 🤝 Contributing

1. Pick or create a GitHub Issue (`#123`).
2. Create an IDD Branch : `[tag]/username/issue-123` (_Example_ : `feature/jzhk/issue-123`).
3. Follow AITDDLC : Write Tests first (Red), Implement Minimum Code (Green) & Refactor.
4. Run Tests : `pytest`
5. Run Code Quality Checks : `black . && isort . && flake8 .`
6. Commit using Conventional Commits linked to the Issue : `feature (#123) : Created a New Feature`
7. Push & Create A Pull Request (PR) linking back to Issue `#123`.

### Commit Label Tags Convention

- `feature` : Indication of New Feature or Functionality or a significant enhancement into the system
- `fix` : Signifies Bug or Error Fixes in the system
- `documentation` : Changes to the Documentation File(s)
- `style` : Addition / Changes to Design Styles of the Application User Interface (UI) / User Experience (UX)
- `refactor` : Code Refactoring (Variable Renaming / Code Restructuring or Formatting) that doesn't affect Functionality
- `data` : Used for Database, Information & Data Manipulation
- `test` : Adding, Fixing or Modifying Tests; No Production Code Change
- `chore` : Updating Build Scripts / Upgrading Dependencies, Maintenance & Changes in Tools; No Production Code Change
- `cicd` : Changes to CI/CD Configuration or Scripts
- `performance` : Performance Improvements / Optimization Changes
- `devEx` : Developers' Experience : Use for Improvement of Developers' Experience. Mostly Used in Issue Creation that might help Developers during Design & Development.
- `revert` : Undoing the Changes made by a Previous Commit
- `miscellaneous` : Use for anything that does not clearly fall into any of the previous categories

## 📄 License

PEND is licensed under the MIT License. See the [LICENSE](LICENSE) File for more details.

**Last Updated** : December 26, 2026
