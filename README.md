# Fieldnotes

A responsive blog platform with account registration and login, author-owned post management, comments, search, category filters, and a REST API backed by SQLite.

## Requirements

- Node.js 22.13 or newer (uses the built-in `node:sqlite` module; Node 22 may print an experimental warning).

## Run locally

```sh
npm start
```

Open the URL printed in the terminal (normally [http://localhost:3000](http://localhost:3000)). If that port is already in use, the server tries the next available port and prints its URL. The app creates `data/fieldnotes.db` on first launch and seeds six sample stories. Set `PORT` to choose a starting port, or `DATA_DIR` to change where the SQLite database is stored. `npm run dev` restarts the server when files change.

Create an account from **Get started** to publish stories and leave comments. Passwords are salted and hashed with Node's `scrypt`; login sessions are stored in SQLite and last 30 days. Each request that needs a signed-in user should send `Authorization: Bearer <token>`. The sample author is for displaying the seeded posts and does not have a usable login.

## REST API

All request and response bodies use JSON. Errors use `{ "error": "..." }`.

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Service and database status |
| POST | `/api/auth/register` | Public | Register with `name`, `email`, `password` |
| POST | `/api/auth/login` | Public | Log in with `email`, `password`; returns user and bearer token |
| GET | `/api/auth/me` | Signed in | Get the current user |
| POST | `/api/auth/logout` | Signed in | Revoke the current bearer token |
| GET | `/api/profile/library` | Signed in | Get your stories, favorites, and read-later list |
| GET | `/api/posts?q=...&category=...` | Public | List and search posts; returns categories |
| POST | `/api/posts` | Signed in | Publish using `title`, `content`, and optional `excerpt`, `category`, `cover` |
| GET | `/api/posts/:id` | Public | Read a post and its comments |
| PUT / PATCH | `/api/posts/:id` | Author | Update the post |
| DELETE | `/api/posts/:id` | Author | Delete the post and its comments |
| POST | `/api/posts/:id/comments` | Signed in | Add a comment using `content` |
| POST / DELETE | `/api/posts/:id/favorite` | Signed in | Add or remove a story from Favorites |
| POST / DELETE | `/api/posts/:id/read-later` | Signed in | Add or remove a story from Read later |

Post records include `author`, `comments`, `comment_count`, and a viewer-specific `can_edit` flag. Comment records include their author and creation time. Posts are returned newest first, with a maximum of 100 results.

## Project files

- `server.js` — HTTP server, API routes, authentication, schema, and sample data.
- `index.html`, `styles.css`, `app.js` — responsive browser application.
- `data/fieldnotes.db` — created at runtime; excluded from version control.
