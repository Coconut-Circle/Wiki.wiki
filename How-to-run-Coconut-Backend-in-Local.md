
## Getting Started

### Prerequisites
- Poetry (Python package manager)
- PostgreSQL

### Environment Setup

1. Install dependencies and activate virtual environment:
    ```bash
    poetry install
    poetry shell
    pip install -r requirements.txt
    ```

2. Create an `.env` file in the root directory with the following variables:
    ```
    POSTGRES_USER=your_postgres_username
    POSTGRES_PASSWORD=your_postgres_password
    POSTGRES_SERVER=localhost
    POSTGRES_PORT=5432
    POSTGRES_DB=coconut_db
    POSTGRES_TEST_DB=coconut_test_db

    FRONTEND_URL=http://localhost:3000
    SECRET_KEY=your_jwt_secret_key
    CLIENT_ID=your_google_oauth_client_id
    CLIENT_SECRET=your_google_oauth_client_secret
    ```

3. Export environment variables:
    ```bash
    export $(grep -v '^#' .env | xargs)
    ```

## Database Migrations

Create a new migration after model changes:
```bash
alembic revision --autogenerate -m "description of changes"
```

Apply migrations to the database:
```bash
alembic upgrade head
```

## Development Server

Run the FastAPI development server:
```bash
poetry run uvicorn app.main:app --reload
```

Alternative using FastAPI CLI:
```bash
fastapi dev app/main.py
```

## Project Structure
```
/Coconut
├── app/
│   ├── alembic/                # Database migration files
│   ├── api/
│   │   ├── middlewares/        # Authentication and other middleware
│   │   └── routes/             # API endpoint definitions
│   ├── core/                   # Core configuration
│   ├── crud/                   # CRUD operations
│   ├── models/                 # SQLModel database models
│   └── schemas/                # Pydantic schemas
├── scripts/                    # Utility scripts
├── .env                        # Environment variables
├── alembic.ini                 # Alembic configuration
├── pyproject.toml              # Project dependencies
└── Dockerfile                  # Docker configuration
```

## Google OAuth Setup

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/)
2. Configure the OAuth consent screen
3. Create OAuth credentials (Client ID and Client Secret)
4. Add authorized redirect URIs (e.g., `http://localhost:8000/auth/callback`)
5. Update your `.env` file with the OAuth credentials:
    ```
    CLIENT_ID=your_client_id
    CLIENT_SECRET=your_client_secret
    ```

## Testing Authentication

### OAuth 2.0 Testing Guide for Beginners

Follow these simple steps to test the Google OAuth authentication:

1. Visit the [Google OAuth 2.0 Playground](https://developers.google.com/oauthplayground/)

2. Configure your test:
    - Click the settings icon (⚙️) in the top right corner
    - Select "Use your own OAuth credentials"
    - Enter your Client ID and Client Secret from your `.env` file
    - Click "Close"

3. Set up authorization:
    - In the left panel, find and select `https://www.googleapis.com/auth/userinfo.email`
    - Click "Authorize APIs"
    - Sign in with your Google account and approve permissions

4. Exchange codes for tokens:
    - The playground will show an authorization code
    - Click "Exchange authorization code for tokens"
    - You'll receive an Access Token, Refresh Token, and ID Token

5. Test the API:
    - For API requests requiring authentication, use the ID Token for `/auth`:
      ```
      {
          "id_token": ID Token from Google Auth
      }
      ```
      Use Access Token Returned from response of Auth to Authorize for other Api's

      ![image](https://github.com/user-attachments/assets/abda9d0c-125a-46c5-b5ab-e1541db216de)

      Paste Access Token to Authorize
      ![image](https://github.com/user-attachments/assets/e30a6e9c-77a3-430c-a61d-227a37f5343f)

    

> **Tip for beginners:** The ID Token contains user information and can be decoded at [jwt.io](https://jwt.io/) to see what data your application receives about the user.

## API Documentation

Visit `http://localhost:8000/docs` to explore the interactive API documentation.

## Core Features

- **User Management**: Registration, profiles, and friendship management
- **Trip Planning**: Create trips, set dates, locations, and status
- **Collaboration**: Invite friends to trips with role-based permissions
- **Expense Tracking**: Record and split expenses among trip members
- **Media Sharing**: Share photos and other media related to trips

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License.
