# 🏕️ YelpCamp

A full-stack campground review web app. Users can sign up, post campgrounds with photos and a map location, and leave star-rated reviews. It's built with **Node.js, Express, MongoDB and EJS**.

## ✨ Features

- **Authentication**: register, login and logout with Passport (local strategy) and persistent sessions
- **Campgrounds CRUD**: create, edit and delete campgrounds. Only the author can edit or delete.
- **Image uploads**: multiple images per campground, stored on **Cloudinary** (via Multer)
- **Maps**: forward geocoding with **Mapbox** and an interactive map on every campground
- **Reviews**: star ratings and comments, with authorization checks
- **Validation**: server-side schemas with **Joi**, plus client-side form validation
- **Security**: Helmet CSP, NoSQL-injection sanitizing, HTML sanitizing and httpOnly session cookies
- **Flash messages** and custom error handling
- Sessions stored in MongoDB with `connect-mongo`

## 🛠 Tech Stack

| Layer | Tools |
|---|---|
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Views | EJS, ejs-mate layouts, Bootstrap |
| Auth | Passport, passport-local-mongoose |
| Media and maps | Cloudinary, Multer, Mapbox SDK |
| Security | Helmet, express-mongo-sanitize, sanitize-html, Joi |

## 📁 Project Structure

```
├── app.js           # Express app setup, middleware, security, routes
├── routes/          # campgrounds, reviews, users
├── controllers/     # route handlers (MVC)
├── models/          # Campground, Review, User (Mongoose)
├── views/           # EJS templates
├── middleware.js    # auth, ownership and validation middleware
├── schemas.js       # Joi validation schemas
├── cloudinary/      # Cloudinary + Multer storage config
├── seeds/           # seed script with sample campgrounds
└── public/          # static JS and CSS
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18+, MongoDB (local or Atlas), and Cloudinary and Mapbox accounts.

```bash
npm install
cp .env.example .env     # then fill in your keys
npm run seed             # optional: load 100 sample campgrounds
npm run dev              # starts with nodemon at http://localhost:3000
```

### Environment variables

| Variable | Description |
|---|---|
| `DB_URL` | MongoDB connection string (defaults to local `yelp-camp`) |
| `SECRET` | Session secret |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET` | Cloudinary credentials |
| `MAPBOX_TOKEN` | Mapbox public access token |
| `SEED_AUTHOR_ID` | *(optional)* user ID to set as author of seeded campgrounds |
| `PORT` | *(optional)* server port, default `3000` |

## 📜 Scripts

| Command | What it does |
|---|---|
| `npm start` | Run the server |
| `npm run dev` | Run with auto-reload (nodemon) |
| `npm run seed` | Reset and seed the database |

## 👤 Author

**Geetansh Dadani** — B.Tech CSE, JECRC Foundation
GitHub: [@geetansh22](https://github.com/geetansh22)

## 📄 License

[MIT](LICENSE)
