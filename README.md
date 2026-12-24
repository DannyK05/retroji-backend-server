# Retroji Backend Server

The backend service powering **Retroji**, a retro-inspired social media platform. It provides the APIs and server-side functionality responsible for user authentication, content management, social interactions, user profiles, and search.

Built with Django and Django REST Framework, the application uses a modular structure to organize its different features and services.

**Frontend:** [Retroji Web App](https://github.com/DannyK05/retroji_web_app)

**Live Application:** [retroji.vercel.app](https://retroji.vercel.app)

---

## Features

- **Authentication and Authorization:** User authentication and protected API endpoints using JSON Web Tokens (JWT).
- **Token Management:** Access and refresh token handling, including token blacklisting.
- **Content Management:** API endpoints for creating and managing social content.
- **Threaded Conversations:** Support for replies and nested discussions.
- **User Profiles:** User profile information and related operations.
- **Search:** Backend search functionality for retrieving relevant content.
- **Media Management:** Image and media uploads through Cloudinary.
- **API Pagination:** Paginated API responses using Django REST Framework.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django 6.0 | Backend framework |
| Django REST Framework | REST API development |
| PostgreSQL | Production database |
| SQLite | Local development database |
| Simple JWT | Authentication and token management |
| Cloudinary | Media storage |
| Gunicorn | Production application server |
| WhiteNoise | Static file serving |
| django-cors-headers | Cross-origin resource sharing |

## Project Structure

The backend follows a modular Django architecture, with individual applications handling different areas of the platform.

```text
retroji-backend-server/
│
├── accounts/           # Authentication and account management
├── retroji_server/     # Main Django project configuration
├── scoops/             # Social interactions and conversations
├── search/             # Search functionality
├── snapz/              # Social content management
├── user_profile/       # User profile management
│
├── manage.py
├── requirements.txt
├── Pipfile
├── Procfile
└── build.sh
```

## Getting Started

### Prerequisites

Ensure you have the following installed:

- Python 3.12 or later
- pip
- Git
- A Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/DannyK05/retroji-backend-server.git

cd retroji-backend-server
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
SECRET_KEY=your_django_secret_key
DEBUG=True
PROD=False

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

For production, configure the database connection:

```env
PROD=True
DATABASE_URL=your_postgresql_database_url
```

Keep your environment variables and credentials private. Never commit your `.env` file to version control.

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Create a Superuser (Optional)

```bash
python manage.py createsuperuser
```

### 7. Start the Development Server

```bash
python manage.py runserver
```

The API server will be available at:

```text
http://127.0.0.1:8000/
```

## API Structure

The project organizes its API endpoints into separate application namespaces.

| Route prefix | Application |
|---|---|
| `/auth/` | Accounts and authentication |
| `/snapz/` | Social content |
| `/scoops/` | Conversations and interactions |
| `/profile/` | User profiles |
| `/search/` | Search functionality |
| `/admin/` | Django administration |

All API routes are registered through the main Django URL configuration.

## Authentication

Retroji uses JSON Web Token (JWT) authentication through Django REST Framework Simple JWT.

Protected endpoints require a valid access token, typically supplied through the HTTP Authorization header:

```http
Authorization: Bearer <access_token>
```

The application also supports refresh token management and token blacklisting.

## Database and Media Storage

### Database

The application uses different database configurations depending on the environment:

- **Development:** SQLite for local development.
- **Production:** PostgreSQL, configured through a database connection URL.

The database configuration is managed using `dj-database-url`.

### Media Storage

Cloudinary handles uploaded media files, allowing the application to store and retrieve user-uploaded content without relying on local server storage.

Cloudinary credentials are configured through environment variables.

## Deployment

The backend is configured for deployment using Gunicorn as its WSGI application server.

The repository includes a `Procfile` with the production startup command:

```bash
gunicorn retroji_server.wsgi:application
```

WhiteNoise is used to serve static files in production.

The application is deployed separately from the frontend, allowing both services to be maintained and deployed independently.

## Running Tests

Django's built-in testing framework can be used to execute the project's tests.

```bash
python manage.py test
```

The project uses Django REST Framework's testing utilities for testing API functionality.

## Related Repository

The Retroji frontend is maintained in a separate repository:

[**Retroji Web App**](https://github.com/DannyK05/retroji_web_app)
