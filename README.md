# FastFood: Node.js Ordering Site

A server-rendered fast-food restaurant website built with Node.js, Express, EJS and MongoDB. It has a menu, a client-side cart, and full user authentication: sign-up, login and logout, with sessions stored in MongoDB, CSRF protection and an admin-only page.

> A learning project from 2022–2023 focused on backend fundamentals: sessions, authentication, authorization and security middleware.

## Features

- **Pages:** home, about, menu (burgers, pizza, sandwiches, hot dogs and fries) and cart
- **Sign-up:** checks the name, email format and password (6+ characters, matching confirmation), and blocks duplicate emails. Passwords are hashed with bcrypt (12 salt rounds)
- **Login and logout:** session-based authentication. Invalid input is kept in the session, so forms show the error and keep what the user typed after a redirect
- **Sessions in MongoDB:** `express-session` with `connect-mongodb-session`, so logins survive server restarts
- **Authorization:** an `/admin` page only for users with `isAdmin`. Navigation adapts through `res.locals.isAuth` and `res.locals.isAdmin`
- **CSRF protection:** `csurf` middleware with a token rendered into every form
- **Cart:** add items, change quantities and see the total, in browser JavaScript (`public/scripts/addToCart.js`)
- **Error pages:** custom 401, 403, 404 and 500 pages

## Tech stack

| Area | Choice |
| --- | --- |
| Runtime | Node.js |
| Framework | Express |
| Views | EJS templates with shared includes |
| Database | MongoDB (official driver) |
| Sessions | `express-session`, `connect-mongodb-session` |
| Security | `bcryptjs`, `csurf` |
| Styling | Plain CSS |

## Project structure

```
app.js                 # Express setup: sessions, CSRF, auth locals, routes, error handlers
data/database.js       # MongoDB connection
routes/
  default-routes.js    # Home, about, signup, login, logout, admin
  food-routes.js       # Menu and cart
controllers/           # Route handlers
views/
  includes/            # Shared head and header
  index, about, menu, cart, signup, login, admin
  401, 403, 404, 500   # Error pages
public/
  styles/              # Page CSS
  scripts/             # Cart logic
  images/              # Menu photos
```

## Getting started

Requirements: Node.js 18 or newer and MongoDB running locally on `mongodb://127.0.0.1:27017`.

```bash
npm install
node app.js            # http://localhost:3000
```

The app uses a database named `fastfood` with `users` and `sessions` collections. To try the admin page, set `isAdmin: true` on a user document in MongoDB.

## Roadmap

- [ ] Move the MongoDB URI and session secret into environment variables
- [ ] Store menu items in MongoDB instead of the template
- [ ] Save carts and orders on the server, with an order history
- [ ] Admin tools to manage menu items and orders
- [ ] Replace `csurf`, which is no longer maintained, with a maintained CSRF library
