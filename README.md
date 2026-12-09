# Campus Lost & Found

A web app for a university campus. Students and staff post items they lost or found, search and browse them, and claim a found item with proof. Staff and moderators review the claims and mark the item as returned. Moderators can also clean up other people's posts and reviews.

- **Frontend:** React 18 (Create React App, `react-scripts` 5), `react-router-dom` 6, plain CSS.
- **Backend:** Node.js 20+, Express 5, Mongoose 8, JWT login (`jsonwebtoken`), `bcryptjs`, `multer` for photo uploads.
- **Database:** MongoDB (Atlas or a local server). Photos are stored inside MongoDB as binary, 2 MB max each, JPG/PNG/WEBP/GIF only.
- **Deploy:** Vercel. The React app is built statically and the Express API runs as one serverless function (`api/index.js`).

```
src/            React app (pages, components, contexts)
server/         Express API, Mongoose models, routes, scripts
api/index.js    Vercel serverless entry that wraps server/app.js
vercel.json     Build settings and the /api rewrite
```

## Prerequisites

- Node.js 20 or newer and npm.
- A MongoDB connection string. A free MongoDB Atlas cluster works, and so does a local `mongod`.

## Local setup

### 1. Backend

```bash
cd server
npm install
```

Create `server/.env` by hand. **There is no `.env.example` in the repo any more** (it was removed in commit `b56f234`), so copy the block below:

```dotenv
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/?retryWrites=true&w=majority
JWT_SECRET=change-me-to-a-long-random-string
CLIENT_URL=http://localhost:3000
PORT=5000
```

Then start it:

```bash
npm start
```

The API answers on `http://localhost:5000`. `GET /api/health` should return `{"status":"ok"}`.

If `JWT_SECRET` is missing the server exits at startup with a message. If `MONGODB_URI` is missing the database connection throws.

### 2. Demo data (fresh or test database only)

```bash
npm run seed
```

This adds 4 users and 7 items. If the database already has users it adds nothing; use `npm run seed -- --reset` to wipe users, items, images, carts, claims, reviews and the sign-up code first.

**Never run the seed against the production database.** `--reset` deletes every user, post, claim and review.

### 3. Frontend

```bash
npm install
npm start
```

Open `http://localhost:3000`. `package.json` has `"proxy": "http://localhost:5000"`, so `/api/...` calls from the app reach the backend without extra config.

Production build:

```bash
npm run build
```

The output goes to `build/`.

**Use `npm install`, not `npm ci`.** The committed `package-lock.json` is out of sync with `package.json`, so `npm ci` fails; `npm install` refreshes the lock file.

## Environment variables

| Variable | Required | Meaning |
| --- | --- | --- |
| `MONGODB_URI` | yes | MongoDB connection string (`MONGO_URI` is also accepted as a fallback). |
| `JWT_SECRET` | yes | Signs the login tokens. The server refuses to start without it. |
| `MONGO_DB_NAME` | no | Database name. Defaults to `campus_lost_found`. |
| `CLIENT_URL` | no | Allowed origin for CORS. Defaults to `http://localhost:3000`. Comma-separated for several origins. |
| `PORT` | no | API port. Defaults to `5000`. |

`STAFF_SIGNUP_CODE` **is no longer used**. The sign-up code lives in the database now (see below), so the variable can be deleted from `.env` and from Vercel.

## Demo accounts

`npm run seed` creates these. The passwords are exactly as written:

| Role | Email | Password |
| --- | --- | --- |
| Student | `mona@campus.test` | `Student123` |
| Student | `youssef@campus.test` | `Student123` |
| Staff | `staff@campus.test` | `Staff12345` |
| Moderator | `moderator@campus.test` | `Moder12345` |

No admin account is seeded. See "Creating the first admin".

## Roles

| Role | Can | Cannot |
| --- | --- | --- |
| **Student** | Register freely. Browse and search posts. Post lost and found items. Add found items to a claim list. Send a claim with a message of at least 10 characters. Review a recovery after the claim is approved. Edit and delete **their own** posts. | Open `/staff`. See other people's claims. Edit or delete other people's posts or reviews. |
| **Staff** | Everything a student can do, plus: open `/staff`, see claim counts and the pending claim queue, approve or reject a claim, read the claimant's contact details, delete **their own** reviews. Needs a sign-up code to register. | Edit or delete another person's post (API returns 403). Delete any review (403). |
| **Moderator** | Everything staff can do, plus: edit and delete **any** post, delete **any** review. Needs a sign-up code to register. | — |
| **Admin** | See the current sign-up code and renew it. Promote an existing account to admin. Edit their own profile. | Cannot register (the role is rejected by the API and is not in the register form). Blocked from every other protected API with "The admin account only manages sign-up codes." Sees only `/admin` and `/profile` in the app. |

Approving a claim marks the item as returned and automatically rejects the other pending claims on that same item. A claim that was already decided cannot be decided again.

## The sign-up code

Staff and moderator registration requires a 6-character code.

- The code is one record in the `signupcodes` collection, valid for **15 minutes**.
- There is no background timer (Vercel has none). An expired code is replaced the next time somebody asks for it, which happens when the admin page loads or when `GET /api/admin/code` is called.
- **Only an admin can see it.** In the app: Admin page → "Sign-up code", with a countdown and a "New code" button that replaces the code immediately. In the terminal: `npm run codes`.
- Renewing the code invalidates the previous one at once.
- The code is not in the environment any more. `STAFF_SIGNUP_CODE` is dead.

### Creating the first admin

Nobody can register as an admin, so the first one is made from the terminal:

1. Register a normal account on the site, for example `admin@example.com`.
2. In `server/`, with `.env` pointing at that database:

```bash
npm run make-admin -- admin@example.com
```

3. Log in with that account. The app sends an admin straight to `/admin`.

After that, an admin can promote other existing accounts from the Admin page ("Add an admin").

## Scripts

In `server/`:

| Command | What it does |
| --- | --- |
| `npm start` | Runs the API (`node server.js`). |
| `npm run dev` | Runs the API and restarts on file changes (`node --watch server.js`). |
| `npm run seed` | Adds the demo users and items to an empty database. |
| `npm run seed -- --reset` | Deletes all users, items, images, carts, claims, reviews and the sign-up code, then seeds. |
| `npm run codes` | Prints the current sign-up code and when it expires. |
| `npm run make-admin -- admin@example.com` | Turns an existing account into an admin. |
| `npm run migrate-images` | Lists posts whose photo is still stored the old way (as an id instead of a path). Changes nothing. |
| `npm run migrate-images -- --apply` | Converts those posts to the new photo path format. |
| `npm run clean-images` | Lists uploaded photos that no post uses (photos uploaded in the last hour are skipped). Changes nothing. |
| `npm run clean-images -- --apply` | Deletes those unused photos. |

At the repository root:

| Command | What it does |
| --- | --- |
| `npm start` | Runs the React dev server on port 3000. |
| `npm run build` | Builds the production bundle into `build/`. |
| `npm test` | Runs `react-scripts test` (there are no test files). |

## Deploying to Vercel

`vercel.json` sets `framework: create-react-app`, builds with `react-scripts build`, serves `build/`, and rewrites `/api/(.*)` to the serverless function `api/index.js`. That function checks the environment, connects to MongoDB once per instance, and hands the request to the Express app.

1. Import the repository in Vercel.
2. Add the environment variables: `MONGODB_URI`, `JWT_SECRET`, and `CLIENT_URL` (the deployed URL, for example `https://your-app.vercel.app`; comma-separated if there are several). `STAFF_SIGNUP_CODE` is not needed.
3. In MongoDB Atlas, allow Vercel's connections under Network Access (`0.0.0.0/0` is the simple option).
4. Create the first admin: Vercel has no shell, so run this from your own machine with `server/.env` pointing at the **production** database:

```bash
cd server
npm run make-admin -- admin@example.com
```

5. If the production database still holds posts with photos in the old format, convert them once from your machine: `npm run migrate-images -- --apply`.

Do not run `npm run seed` against production.

## Known issues and limits

- **The API accepts a future date** on a post (a post dated 2030-01-01 is accepted and shown). Do not demo that; validation for it has not been added yet.
- Photos are stored inside MongoDB, so the database grows with every upload. Each photo is capped at 2 MB and must be JPG, PNG, WEBP or GIF.
- A post's photo is deleted when the post is deleted or when the photo is replaced on an edit.
- Claim approval is sequential: approving one claim rejects the remaining pending claims on that item.
- `npm ci` fails because the committed `package-lock.json` is out of sync with `package.json`. Use `npm install`.
- Passwords are hashed with `bcryptjs` at 10 rounds, which is slow by design and does not scale to high login concurrency.
- The admin account is deliberately limited to the sign-up code and admin management; it cannot browse or post from the app.
