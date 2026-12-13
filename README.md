# Brewtique Café App

A full-stack café ordering web application built with React, Express, and MongoDB. Customers can create an account or sign in, browse a categorized café menu, manage their shopping cart, place orders, and view order history.

---

## Features

- **User Authentication**: Sign up and log in with email and password backed by MongoDB, `bcryptjs` password hashing, and JWT token generation (`2h` expiration).
- **Landing Page**: Hero section with a fading image carousel (`react-bootstrap` Carousel) and quick navigation to the menu and orders.
- **Categorized Café Menu**: Fetches 30 menu items from the backend API organized into 5 categories:
  - Coffee
  - Cold Coffee
  - Tea & Non-Coffee
  - Specialty Drinks
  - Bakery & Snacks
- **Cart Management**: Add items from the menu, remove individual items, view the live total in INR (`₹`), and submit orders via React Context (`CartContext`).
- **Order History**: View placed orders with item breakdowns, totals, and order status (`Placed`).

---

## Tech Stack

### Frontend (`client/`)
- **React 19** (`react`, `react-dom`, `react-scripts`)
- **React Router DOM v7** (`react-router-dom`) for client-side routing
- **React Context API** (`CartContext`) for cart and user state
- **Bootstrap 5 & React-Bootstrap** (`bootstrap`, `react-bootstrap`) + custom CSS stylesheets
- **Tailwind CSS / PostCSS** configured via `client/tailwind.config.js` and `client/postcss.config.js`

### Backend (`server/`)
- **Node.js & Express 5** (`express`)
- **MongoDB & Mongoose** (`mongoose`) for user persistence
- **Authentication**: `bcryptjs` and `jsonwebtoken`
- **Middleware & Config**: `cors`, `dotenv`

---

## Project Structure

```text
brewtique-cafe-app/
├── package.json                  # Root devDependencies (tailwindcss, postcss, autoprefixer)
├── client/                       # Create React App frontend
│   ├── public/                   # Static assets and index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── CCarousel.js      # Hero background image carousel
│   │   │   ├── Footer.js         # Site footer with contact & links
│   │   │   └── Header.js         # Top navigation bar
│   │   ├── pages/
│   │   │   ├── SignupLogin.js    # Authentication page (/)
│   │   │   ├── Home.js           # Landing page (/home)
│   │   │   ├── Menu.js           # Categorized menu page (/menu)
│   │   │   ├── Cart.js           # Shopping cart & checkout (/cart)
│   │   │   └── Orders.js         # Order history page (/orders)
│   │   ├── App.js                # Route definitions
│   │   ├── CartContext.js        # Global cart and user context
│   │   └── index.js              # App entry point wrapped in CartProvider
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   └── package.json
└── server/                       # Express backend
    ├── models/
    │   └── User.js               # Mongoose User schema (fullName, email, password)
    ├── routes/
    │   └── auth.js               # /api/auth/signup and /api/auth/login routes
    ├── server.js                 # Express server, MongoDB connection, menu & order APIs
    └── package.json
```

---

## Frontend Routes

| Path | Component | Description |
| :--- | :--- | :--- |
| `/` | `SignupLogin` | Login and account creation form |
| `/home` | `Home` | Hero landing page with carousel and navigation buttons |
| `/menu` | `Menu` | Categorized menu listing with "Add to Cart" actions |
| `/cart` | `Cart` | Cart items, total calculation, and "Place Order" action |
| `/orders` | `Orders` | Displays orders placed for the active user |

---

## API Endpoints

Base URL in local development: `http://localhost:5000`

### Authentication (`/api/auth`)
- **`POST /api/auth/signup`**
  - Request body: `{ "fullName": string, "email": string, "password": string }`
  - Creates a new user in MongoDB with a hashed password and returns `201` with `{ token, user: { id, fullName, email } }`.
- **`POST /api/auth/login`**
  - Request body: `{ "email": string, "password": string }`
  - Verifies credentials and returns `200` with `{ token, user: { id, fullName, email } }`.

### Menu & Orders
- **`GET /api/menu`**
  - Returns the list of 30 café menu items (`{ id, name, price, category, image }`).
- **`POST /api/orders`**
  - Request body: `{ "user": string, "items": Array }`
  - Saves an order with status `"Placed"` and returns `201` with `{ "message": "Order placed" }`.
- **`GET /api/orders/:user`**
  - Returns all orders associated with the specified `:user`.

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended) and `npm`
- A [MongoDB](https://www.mongodb.com/) database URI (local or MongoDB Atlas)

### 1. Configure Environment Variables

Create a `.env` file in the `server/` directory (`server/.env`) with the following variables:

```env
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
PORT=5000
```

> `PORT` is optional and defaults to `5000`.

### 2. Install Dependencies

Install backend and frontend dependencies separately:

```bash
# Backend dependencies
cd server
npm install

# Frontend dependencies
cd ../client
npm install
```

### 3. Run the Application

Open two terminals:

**Terminal 1 — Start the backend server:**
```bash
cd server
node server.js
```
The Express API will listen on `http://localhost:5000`.

**Terminal 2 — Start the React frontend:**
```bash
cd client
npm start
```
The app will open in your browser at `http://localhost:3000`.

---

## Available Scripts (Frontend)

Inside `client/`:
- `npm start` — Runs the React app in development mode at `http://localhost:3000`.
- `npm test` — Launches the Jest test runner in interactive watch mode.
- `npm run build` — Builds the production bundle into `client/build/`.

---

## Current Implementation Notes

- **In-memory Menu & Orders**: User accounts are stored in MongoDB, while the `menu` catalog and `orders` array are stored in memory inside `server/server.js`. Restarting the server resets placed orders.
- **Session State**: `CartContext` currently initializes `user` to `'User'`, and `SignupLogin` redirects to `/home` upon successful login/signup without storing the returned JWT or user profile in `CartContext`.
- **Header Navigation**: The `Home` link in `Header.js` currently points to `/` (`SignupLogin`), whereas logging in or signing up redirects to `/home` (`Home`).
