# Townhall Online System

A small web application for submitting requests to a town hall and managing resident accounts. It has a static HTML, CSS, and JavaScript frontend and a Node.js/Express API backed by Microsoft SQL Server.

**Deployed application:** [Open the Townhall Online System](https://andbtownhall.github.io/sprint/)

## Features

- Submit a service request as a guest or logged-in user.
- Register an account, including upgrading an existing guest record.
- Log in with an email address and password.
- Request a password reset and set a new password with a verification code that expires after 15 minutes.
- Validate form fields in the browser, including Polish PESEL and phone number formats.

## Project structure

```text
.
├── backend/
│   ├── package.json
│   ├── server.js          # Express API and SQL Server access
│   └── tmp.js             # Auxiliary script
└── frontend/
    ├── index.html         # Public landing page
    ├── index_loggedin.html
    ├── request_form.html
    ├── request_form_loggedin.html
    ├── signup.html
    ├── login.html
    ├── forgot_password.html
    ├── reset_password.html
    ├── email_confirmation.html
    ├── script.js          # Frontend validation and API requests
    └── styles.css
```

## Requirements

- Node.js and npm
- Access to a Microsoft SQL Server database with the tables and columns used by `backend/server.js`

## Run locally

1. Install the backend dependencies:

   ```sh
   cd backend
   npm install
   ```

2. Configure the SQL Server connection in `backend/server.js` for your environment. The current source keeps connection settings in that file; move credentials to environment variables before sharing or deploying the project, and do not commit secrets.

3. Start the API from the `backend/` directory:

   ```sh
   node server.js
   ```

   The API listens on port `3000`.

4. In `frontend/script.js`, change each API URL from the deployed backend to `http://localhost:3000` for local development. Serve the `frontend/` directory with a static web server and open `index.html`; opening the file directly may prevent API requests from working.

## API routes

All routes accept JSON request bodies.

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/register` | Create an account or upgrade a guest record |
| `POST` | `/submit-request` | Save a request and associate it with a user record |
| `POST` | `/login` | Verify an email and password and return basic user details |
| `POST` | `/forgot-password` | Generate a password reset code |
| `POST` | `/reset-password` | Validate a reset code and update the password |

Passwords are hashed with bcrypt before storage. The login request uses the `userId` field for the email address.

## Notes

- The backend enables CORS for all origins with `cors()`; restrict this to trusted origins before deploying to production.
- The password reset endpoint returns the verification code to the frontend as a debug value to simulate email delivery. Replace this with a real email delivery flow before production use.
- `backend/package.json` does not define a start script or automated tests.
