# Family Movie Watchlist API

Solution to the freeCodeCamp **Build a Family Movie Watchlist API** lab
(Back-End Development and APIs certification).

An Express 5 HTTP API where family members log in and manage their movie
watchlists. Authentication uses JSON Web Tokens; authorization is role-based —
parents may modify any family member's list, children only their own.

## Running it

```bash
npm install
cp .env.example .env   # then set JWT_SECRET to any long random string
npm start
```

The server listens on `PORT` (default `3000` in `.env.example`).

## Endpoints

| Method   | Route                                       | Auth   | Description                          |
| -------- | ------------------------------------------- | ------ | ------------------------------------ |
| `GET`    | `/`                                         | —      | Health/greeting text                 |
| `POST`   | `/api/auth/login`                           | —      | Log in, returns a JWT valid for 1h   |
| `GET`    | `/api/watchlist/:userId`                    | Bearer | Read a user's watchlist              |
| `POST`   | `/api/watchlist/:userId/movies`             | Bearer | Add a movie                          |
| `PUT`    | `/api/watchlist/:userId/movies/:movieId`    | Bearer | Update a movie                       |
| `DELETE` | `/api/watchlist/:userId/movies/:movieId`    | Bearer | Remove a movie                       |

Every `/api/watchlist` route runs through `authenticate`, which requires an
`Authorization: Bearer <token>` header and rejects missing, invalid, expired, or
blacklisted tokens with `401`. The write routes additionally return `403` when a
`child` tries to modify someone else's list.

### Example

```bash
TOKEN=$(curl -s -X POST http://localhost:3000/api/auth/login \
  -H 'content-type: application/json' \
  -d '{"username":"dad_miller","password":"parent456"}' | jq -r .token)

curl http://localhost:3000/api/watchlist/1 -H "Authorization: Bearer $TOKEN"
```

## Layout

```
index.js                     Express app, middleware chain, error handler
routes/auth.js               POST /login — bcrypt compare, token signing
routes/watchlist.js          CRUD on a user's watchlist, child-role guard
middleware/authenticate.js   Bearer token extraction, blacklist + JWT check
middleware/authorize.js      Role-based modification guard
utils/jwt.js                 signToken / verifyToken (HS256, 1h expiry)
utils/db.js                  JSON-file persistence for users and watchlists
utils/token-blacklist.js     In-memory set of invalidated tokens
data/users.json              Seeded family members with bcrypt password hashes
data/watchlists.json         Seeded watchlists, written back on every change
```

## Test users

Seed accounts provided by the lab (`data/users.json`), passwords included there
in plaintext for local testing:

| Username        | Password    | Role   | id |
| --------------- | ----------- | ------ | -- |
| `dad_miller`    | `parent456` | parent | 1  |
| `mom_miller`    | `parent123` | parent | 2  |
| `jake_miller`   | `child123`  | child  | 3  |
| `sophie_miller` | `child456`  | child  | 4  |
