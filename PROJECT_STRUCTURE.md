# AiWave Backend - Project Structure

## Overview
This Django project follows a structured architecture with clear separation of concerns using BAL (Business Access Layer) and DAL (Data Access Layer) patterns alongside standard Django conventions.

## Complete Folder Structure

```
aiwave-backend/
│
├── config/                          # Django configuration
│   ├── __init__.py
│   ├── settings.py                 # Project settings (INSTALLED_APPS, DATABASES, etc.)
│   ├── urls.py                     # Main URL routing
│   ├── asgi.py                     # ASGI configuration
│   ├── wsgi.py                     # WSGI configuration
│   └── settings/
|
├── apps/                            # Django applications (reusablemodules)
│   ├── __init__.py
│   │
│   ├── wowdash/                    # Dashboard application
│   │   ├── __init__.py
│   │   ├── apps.py                 # App configuration
│   │   ├── models.py               # Database models
│   │   ├── admin.py                # Django admin configuration
│   │   ├── urls.py                 # App-specific URL routing
│   │   ├── forms.py                # Django forms
│   │   ├── signals.py              # Django signals
│   │   ├── middleware.py           # Custom middleware
│   │   ├── context_processors.py   # Template context processors
│   │   │
│   │   ├── views/                  # View layer (uses BAL only)
│   │   │   ├── __init__.py
│   │   │   ├── dashboard.py
│   │   │   ├── user.py
│   │   │   ├── environmentSettings.py
│   │   │   ├── siteMetaSettings.py
│   │   │   └── wowdash.py
│   │   │
│   │   ├── templates/              # HTML templates
│   │   │   └── wowdash/
│   │   │       ├── base.html
│   │   │       ├── dashboard.html
│   │   │       └── ...
│   │   │
│   │   ├── static/                 # Static files (CSS, JS, images)
│   │   │   ├── css/
│   │   │   ├── js/
│   │   │   ├── images/
│   │   │   └── ...
│   │   │
│   │   ├── migrations/             # Database migrations
│   │   │   ├── __init__.py
│   │   │   └── ...
│   │   │
│   │   ├── management/             # Custom management commands
│   │   │   └── commands/
│   │   │       └── ...
│   │   │
│   │   ├── tests/                  # Unit and integration tests
│   │   │   ├── __init__.py
│   │   │   ├── test_models.py
│   │   │   ├── test_views.py
│   │   │   └── test_forms.py
│   │   │
│   │   └── templatetags/           # Custom template tags
│   │       ├── __init__.py
│   │       └── custom_tags.py
│   │
│   └── aiwave/                     # Aiwave application (AI/Blog features)
│       ├── __init__.py
│       ├── apps.py
│       ├── models.py
│       ├── admin.py
│       ├── urls.py
│       ├── forms.py
│       │
│       ├── views/                  # View layer
│       │   ├── __init__.py
│       │   ├── authentication.py
│       │   ├── pages.py
│       │   ├── tools.py
│       │   └── views.py
│       │
│       ├── templates/              # HTML templates
│       │   ├── base.html
│       │   ├── pages/
│       │   ├── tools/
│       │   ├── emails/
│       │   ├── partials/
│       │   └── popUpModel/
│       │
│       ├── static/                 # Static files
│       │   ├── css/
│       │   ├── js/
│       │   ├── images/
│       │   ├── fonts/
│       │   ├── maps/
│       │   └── scss/
│       │
│       ├── migrations/
│       │   ├── __init__.py
│       │   └── ...
│       │
│       └── tests/
│           ├── __init__.py
│           └── ...
│
├── Bal/                             # Business Access Layer
│   ├── __init__.py
│   │
│   ├── aiwave/                     # Aiwave app business logic
│   │   ├── __init__.py
│   │   ├── authentication.py       # Authentication business logic
│   │   ├── pages.py                # Pages business logic
│   │   ├── tools.py                # Tools business logic
│   │   └── __pycache__/
│   │
│   └── wowdash_app/                # Wowdash app business logic
│       ├── __init__.py
│       ├── dashboard.py
│       ├── user.py
│       ├── environmentSettings.py
│       ├── siteMetaSettings.py
│       ├── wowdash.py
│       └── __pycache__/
│
├── Dal/                             # Data Access Layer
│   ├── __init__.py
│   │
│   ├── aiwave/                     # Aiwave database operations
│   │   ├── __init__.py
│   │   ├── authentication.py       # Auth database queries
│   │   ├── pages.py                # Pages database queries
│   │   ├── tools.py                # Tools database queries
│   │   └── __pycache__/
│   │
│   └── wowdash_app/                # Wowdash database operations
│       ├── __init__.py
│       ├── dashboard.py
│       ├── user.py
│       ├── environmentSettings.py
│       ├── siteMetaSettings.py
│       ├── wowdash.py
│       └── __pycache__/
│
├── static/                          # Project-wide static files
│   └── assets/
│       ├── css/
│       ├── js/
│       ├── images/
│       └── fonts/
│
├── media/                           # User uploaded files
│   ├── blog/
│   │   └── images/
│   ├── chat_bot_images/
│   ├── profile_pics/
│   ├── site_settings/
│   │   ├── favicon/
│   │   ├── site_images/
│   │   └── small_logos/
│   └── team_photos/
│
├── templates/                       # Project-wide templates
│   ├── base.html
│   ├── 404.html
│   ├── 500.html
│   ├── includes/
│   ├── layouts/
│   └── emails/
│
├── logs/                            # Application logs
│   ├── accounts_log.txt
│   ├── errors.log
│   ├── access.log
│   └── debug.log
|
├── manage.py                        # Django management script
├── requirements.txt                 # Python dependencies
├── .env                             # Environment variables (local)
├── .env.example                     # Environment variables template
├── .gitignore                       # Git ignore rules
├── README.md                        # Project README
├── db.sqlite3                       # SQLite database (development)
├── package.json                     # Node.js dependencies
├── package-lock.json                # Node.js lock file
└── auto blog generator.json         # Configuration file
```

## Architecture Layers Explanation

### 1. **Views Layer** (`apps/*/views/`)
- **Responsibility**: Handle HTTP requests/responses and template rendering
- **Imports**: Only imports from BAL layer
- **Does NOT**: Perform database queries directly (uses BAL)
- **Example**:
  ```python
  from Bal.wowdash_app import dashboard as bal_dashboard
  
  def dashboard_view(request):
      data = bal_dashboard.get_dashboard_data(request.user)
      return render(request, 'dashboard.html', data)
  ```

### 2. **BAL Layer** (`Bal/*/`)
- **Responsibility**: All business logic and data manipulation
- **Imports**: Only imports from DAL layer and models
- **Does NOT**: Handle HTTP requests, templates, or Django views
- **Example**:
  ```python
  from Dal.wowdash_app import dashboard as dal_dashboard
  
  def get_dashboard_data(user):
      raw_data = dal_dashboard.get_user_stats(user)
      processed_data = {
          'stats': raw_data,
          'formatted': format_stats(raw_data)
      }
      return processed_data
  ```

### 3. **DAL Layer** (`Dal/*/`)
- **Responsibility**: Database operations only (CRUD)
- **Imports**: Only imports from models
- **Does NOT**: Perform business logic or data transformation
- **Example**:
  ```python
  from apps.wowdash.models import UserStats
  
  def get_user_stats(user):
      return UserStats.objects.filter(user=user).values()
  ```

## Folder Descriptions

| Folder | Purpose |
|--------|---------|
| **config/** | Django project configuration (settings, URLs, WSGI) |
| **apps/** | Django applications (modular features) |
| **Bal/** | Business logic layer (data processing) |
| **Dal/** | Data access layer (database queries) |
| **core/** | Shared utilities, permissions, mixins |
| **services/** | External service integrations |
| **utils/** | Helper functions and utilities |
| **static/** | Project-wide CSS, JS, images |
| **media/** | User-uploaded files |
| **templates/** | Project-wide HTML templates |
| **logs/** | Application log files |
| **fixtures/** | Test data |
| **tests/** | Project-wide tests |
| **docs/** | Project documentation |

## File Naming Conventions

- **Models**: `models.py` (plural entities)
- **Views**: `views.py` or `views/module_name.py`
- **Forms**: `forms.py`
- **URLs**: `urls.py`
- **Admin**: `admin.py`
- **Tests**: `test_*.py`
- **Migrations**: `0001_initial.py` (auto-generated)

## Import Hierarchy

```
Views → BAL → DAL → Models
  ↓
Core (shared across all)
  ↓
Services (external integrations)
  ↓
Utils (utilities)
```

## Best Practices

1. **Never import Views into BAL or DAL**
2. **DAL should never call BAL**
3. **Views should never query database directly**
4. **BAL should not handle HTTP requests**
5. **Keep models focused on data structure**
6. **Use management commands for administrative tasks**
7. **Organize templates by app, not by type**
8. **Keep static files with their respective apps**

## Environment Setup

### Development
```bash
python manage.py runserver
```

### Testing
```bash
pytest
```

### Production
```bash
gunicorn config.wsgi:application
```

## Database Migrations

When creating models:
```bash
python manage.py makemigrations
python manage.py migrate
```

---

**Last Updated**: November 15, 2025
**Project**: AiWave Backend
