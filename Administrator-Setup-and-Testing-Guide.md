# Administrator Setup and Testing Guide

## Overview

Cork Bored supports administrator accounts that can delete outdated or inappropriate flyers, including flyers created by other users.

Administrators cannot edit flyers belonging to other users. Regular users can only edit or delete flyers they created.

Administrator access is controlled by the backend through an approved email allowlist.

## 1. Update Your Local Project

Open the BulletinBoard repository in VS Code.

Before updating, save or commit any local changes.

From the project root, run:

```bash
git switch main
git pull origin main
```

Make sure `origin` points to the team repository. If using a fork, update from the appropriate team remote instead.

## 2. Configure Administrator Access

Inside the `backend` folder, locate `.env.example`.

Copy this file and rename the copy to `.env`.

Add the approved administrator email addresses:

```dotenv
ADMIN_EMAILS=your-approved-admin-emails
```

Multiple email addresses must be separated by commas.

**Important:**
- Do not commit `.env` to GitHub.
- Administrator accounts must exist in the local SQLite database before privileges can be activated.
- Register administrator accounts before adding their addresses to the allowlist because reserved administrator emails cannot be used for new registrations.
- Administrator privileges apply only to the backend environment where the email allowlist is configured.

## 3. Start Cork Bored

The project uses Node.js, Express, React, and SQLite.

Open a terminal in the backend folder:

```bash
npm install
npm start
```

The backend should run at `http://localhost:3000`.

Open another terminal in the frontend folder:

```bash
npm install
npm run dev
```

Open the local URL displayed by Vite, normally `http://localhost:5173`.

If administrator emails are missing, the backend will display a setup warning but continue running.

## 4. Test Administrator Permissions

Log in using a registered administrator account.

Open a flyer created by another user.

Expected behavior:
- The **Delete Flyer** button is visible.
- The **Edit Flyer** button is not visible.
- The administrator can delete a disposable test flyer after confirmation.

## 5. Test Regular User Permissions

Log in using a regular user account.

Open a flyer created by another user.

Expected behavior:
- Neither Edit nor Delete is displayed.
- A direct unauthorized DELETE request to the backend returns HTTP 403.
- Unauthenticated protected requests return HTTP 401.

## 6. Verify Administrator Status

While logged in, open the browser Developer Tools Console and run:

```javascript
fetch("http://localhost:3000/me", {
  credentials: "include"
})
  .then(response => response.json())
  .then(data => console.log(data));
```

A configured administrator should receive `isAdmin: true`.

A regular authenticated user should receive `isAdmin: false`.

## Troubleshooting

**Administrator controls do not appear:** Verify that the registered email matches the allowlist, then restart the backend.

**Login fails:** Confirm that the account exists in the local database and that the backend is running.

**The backend displays a configuration warning:** Create `backend/.env` using `.env.example` and configure the approved addresses.

**Changes are not appearing:** Confirm that the latest code has been pulled and restart the application.

## Security Notes

Administrator authorization is enforced by the Express backend, not by frontend button visibility alone. The private `.env` configuration must not be committed to GitHub.

Use disposable flyers when testing deletion permissions.