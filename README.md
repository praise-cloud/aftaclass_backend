# AftaClass Backend

The Node.js and Express REST API for AftaClass. It connects to MongoDB Atlas using the native Node.js `mongodb` driver and implements the middleware and REST endpoints required by the CST3144 coursework brief.

## Architecture

```text
Vue frontend (GitHub Pages) ── fetch / REST API ──> Express (Render) ── MongoDB driver ──> MongoDB Atlas
```

- `aftaclass_DB.lessons`: stores the lessons and their remaining available spaces (`availableSeats`). Initial records are in [`lessons.json`](lessons.json).
- `aftaclass_DB.order`: stores submitted customer orders (`name`, `phone`, `lessonIds`, `lessons`, `space`).

## Run locally

Requirements: Node.js, npm, and a MongoDB Atlas connection string.

1. Create `.env` in the backend directory with:

   ```env
   MONGODB_URI=your_mongodb_atlas_connection_string
   ```

2. Install dependencies and start the backend:

   ```bash
   npm ci
   npm run dev
   ```

3. Check `http://127.0.0.1:3002/lessons` for the lesson JSON.

Never commit `.env` or share its connection string.

## Render deployment

Deploy the `aftaclass_backend` repository as a Render **Web Service**. Leave **Root Directory** blank (repository root), set the build command to `npm ci`, the start command to `npm start`, and add `MONGODB_URI` in the Render environment variables. Render supplies `PORT`.

## Middleware and API

| Type / Method | Route | Purpose |
| --- | --- | --- |
| Middleware | `*` | CORS headers (`Access-Control-Allow-Origin: *`), JSON parsing, and request logger. |
| Static Middleware | `GET /images/:filename` | Returns a lesson image from `images/` or a `404` JSON error if it does not exist. |
| `GET` | `/lessons` | Returns all lessons as JSON (supports optional `?search=...`). |
| `POST` | `/order` (or `/orders`) | Validates `name` (letters only) and `phone` (numbers only) and saves a new order to the `order` collection. |
| `PUT` | `/lessons/:id` | Updates any attribute of a lesson in the `lessons` collection (e.g. `availableSeats`). |
| `GET` | `/search?q=...` | **[Challenge]** Searches lessons across attributes (`title`, `subject`, `location`, `price`, `availableSeats`, etc.). |
| `GET` | `/enrolment/:lessonid` | **[Challenge]** Returns the total purchased slots (enrolment) for a lesson. |
| `GET` | `/cart/:cartId` | Returns the items in a shopping cart. |
| `POST` | `/cart/:cartId/items` | Adds one seat for `{ "lessonId": 1 }` to the shopping cart. |
| `DELETE` | `/cart/:cartId/items/:lessonId` | Removes one seat for a lesson from the shopping cart. |
