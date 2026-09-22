# 🚀 Order Routing Engine: Project Revision Guide

This document is a complete, self-contained guide designed to help you quickly relearn your own project from scratch before an interview or presentation. It breaks down every piece of the architecture, data, and logic.

---

## 1. Project Overview

**What it does:** The Order Routing Engine is an intelligent logistics platform that simulates e-commerce fulfillment. When an order is placed, it automatically calculates the best warehouse to ship from based on distance, inventory availability, delivery speed, and cost. It then uses AI to provide a human-readable business justification for its decision.

**Problem it solves:** E-commerce companies waste millions shipping from sub-optimal warehouses. This system automates the decision-making process by weighing competing priorities (e.g., shipping from a slightly further warehouse because it has significantly more stock) and offers full transparency into the math behind the decision.

**Tech Stack:**
* **Frontend:** React (Vite) + Material UI (MUI). Chosen for incredibly fast build times (Vite) and rapid, professional UI prototyping (MUI).
* **Backend:** Node.js + Express. Chosen for its non-blocking asynchronous nature, perfect for an I/O heavy API that handles database operations and external HTTP requests simultaneously.
* **Database:** MongoDB + Mongoose. Chosen for flexible document schemas (NoSQL) which easily map to JavaScript objects, speeding up development.
* **AI / Third-Party:** Groq SDK (`openai/gpt-oss-20b`). Chosen for ultra-fast, cheap LLM inference to generate business explanations.
* **Maps:** React Leaflet (`leaflet`). Used to render OpenStreetMap tiles to visually prove the routing logic to stakeholders.

---

## 2. Folder & File Structure

```text
order-routing-engine-main/
├── client/                     # Frontend React application (Vite)
│   ├── src/
│   │   ├── api/axios.js        # Configures Axios with base URL and JWT interceptors
│   │   ├── components/         # Reusable UI (Layout.jsx, ProtectedRoute.jsx)
│   │   ├── context/            # Global React Context (AuthContext.jsx)
│   │   ├── pages/              # Main UI views (Dashboard, RoutingDecision, etc.)
│   │   ├── App.jsx             # Core router and provider wrapper
│   │   └── main.jsx            # React mounting point
│   └── vercel.json             # Vercel deployment config for SPA routing
├── server/                     # Backend Node.js/Express application
│   ├── controllers/            # Business logic handlers for API routes
│   ├── middleware/             # Express middleware (authMiddleware.js)
│   ├── models/                 # Mongoose database schemas
│   ├── routes/                 # Express route definitions pointing to controllers
│   ├── services/               # Core isolated logic (routingEngine, aiExplanation, orderService)
│   ├── seed.js                 # Script to populate the DB with dummy data
│   └── server.js               # Entry point: DB connection, CORS, cron jobs, and route mounting
├── .gitignore                  # Git ignore rules
└── README.md                   # Setup and project documentation
```

---

## 3. Architecture

**High-Level Design (Layered / MVC Pattern):**
The backend roughly follows an MVC (Model-View-Controller) architecture, though the "View" is completely decoupled as a separate React SPA (Single Page Application).

`React UI (Client)` ↔ `Express API (Server Routes -> Controllers -> Services)` ↔ `MongoDB (Database)`

1. **Presentation Layer (React):** Handles state, routing (React Router), and user interactions.
2. **API Layer (Express Routes):** Defines URL endpoints and HTTP methods.
3. **Controller Layer:** Parses incoming requests, validates input, calls services, and formats the HTTP response (200 OK, 400 Bad Request, etc.).
4. **Service Layer (Core Logic):** Heavy lifting happens here (`routingEngine.js`, `orderService.js`). Controllers delegate complex math and third-party API calls to services to keep code clean and testable.
5. **Data Access Layer (Mongoose):** Models enforce schema validation and handle direct reads/writes to MongoDB.

---

## 4. Execution Flow (Step by Step)

### Flow A: User Authentication (Login)
1. **User Action:** Types credentials in `Login.jsx` and clicks Submit.
2. **Frontend:** `api.post('/auth/login')` is fired.
3. **API/Controller:** `authRoutes.js` routes it to `authController.login`.
4. **Database:** Controller queries `User.findOne({ username })`.
5. **Validation:** Checks if passwords match. If valid, signs a JWT (`jsonwebtoken`) using `JWT_SECRET`.
6. **Response:** Returns JSON with `token` and user details.
7. **UI Update:** `Login.jsx` calls `login(data)` from `AuthContext`. The JWT is saved to `localStorage`, React state updates, and user is navigated to `/` (Dashboard).

### Flow B: Placing an Order & Routing Decision (The Core Feature)
1. **User Action:** Manager submits order in `OrderManagement.jsx`.
2. **Frontend:** `api.post('/routing/route-order', payload)` is called.
3. **API/Controller:** `routingRoutes.js` routes to `routingController.routeOrder`.
4. **Service Delegation:** Controller passes data to `orderService.processAndRouteOrder`.
5. **Database (Read):** `orderService` fetches all `Inventory` for that `productId` and populates `warehouseId`.
6. **Service (Math):** Passes inventory to `routingEngine.selectBestWarehouse`.
   - Fetches dynamic weights from `RoutingConfig`.
   - Loops over eligible warehouses, calculating Haversine distance.
   - Calculates 4 sub-scores (Distance, Inventory, Delivery, Cost).
   - Returns the warehouse with the highest `finalScore`.
7. **Database (Write):** `orderService` deducts `availableQuantity` and increases `reservedQuantity` (Atomic-like write via `.save()`). Saves new `Order`.
8. **Service (AI):** Calls `aiExplanation.generateExplanation(data)`. Wait synchronously for Groq API response.
9. **Database (Write):** Saves the AI response and scores to `RoutingHistory`.
10. **Response:** Controller returns the massive result object to frontend.
11. **UI Update:** Frontend `navigate('/routing-decision', { state: result })`. Map draws polyline, AI text renders.

### Flow C: Automated Orders (Background Cron)
1. **Startup:** `server.js` boots up. If `ENABLE_AUTO_ORDERS=true`, it initializes a `node-cron` job.
2. **Trigger:** Every 30 seconds, cron triggers `runAutoOrder()` in `orderGenerator.js`.
3. **Data Generation:** Function selects a random name, random lat/lng in India, and random product from DB.
4. **Execution:** Directly calls `orderService.processAndRouteOrder` (bypassing Express routes entirely).
5. **Result:** Silently processes order and logs `[CRON] Auto-order created` to terminal.

---

## 5. Data Layer

**Database:** MongoDB Atlas (NoSQL).
**ORM/ODM:** Mongoose.

**Core Entities & Relationships:**
* **`User`**: (username, password, role).
* **`Warehouse`**: (name, city, lat, lng, capacity, activeStatus).
* **`Product`**: (name, sku, price, weight).
* **`Inventory`**: The "Join Table". Links `Warehouse` (1:N) and `Product` (1:N). Tracks `availableQuantity` and `reservedQuantity`.
* **`RoutingConfig`**: Singleton table holding the 4 math weights (Distance, Inventory, Delivery, Cost).
* **`Order`**: Tracks customer info and `assignedWarehouseId`.
* **`RoutingHistory`**: Belongs to `Order`. Stores a snapshot of the math (`allScores`) and the AI explanation.

---

## 6. API Reference

All routes are prefixed with `/api`.

**Auth (`/api/auth`)**
* `POST /login`: Authenticates user, returns JWT.

**Warehouses (`/api/warehouses`)**
* `GET /`: Returns all active warehouses.

**Products (`/api/products`)**
* `GET /`: Returns all products.

**Inventory (`/api/inventory`)**
* `GET /`: Returns all stock levels (populates warehouse/product names).
* `PUT /:id`: Updates stock quantities. Admin/Manager restricted.

**Orders (`/api/orders`)**
* `GET /`: Returns all orders.
* `PUT /:id`: Updates order status (e.g., pending -> fulfilled). Manager restricted.
* `POST /generate-random`: Manually triggers the cron-job logic to generate a dummy order.

**Routing (`/api/routing`)**
* `POST /route-order`: The heavy-lifter. Calculates route, reserves stock, calls AI.
* `GET /routing-history`: Returns all past routing decisions for auditing.
* `GET /routing-history/:orderId`: Returns details for a specific decision.

**Config (`/api/config`)**
* `GET /`: Fetches current scoring weights.
* `PUT /`: Updates weights. Admin restricted.

---

## 7. Core Logic Deep Dives

### A. `routingEngine.js` -> `selectBestWarehouse()`
* **What it does:** The mathematical brain of the app. It scores eligible warehouses based on 4 factors.
* **Why it's written this way:** It dynamically pulls weights from the database so Admins can tweak the algorithm on the fly without changing code. It uses the **Haversine Formula** (which accounts for the curvature of the Earth) rather than simple geometry, ensuring accurate km distances.
* **Edge cases handled:** It actively pushes rejected warehouses into an `eliminatedWarehouses` array if they lack stock or are inactive, ensuring business transparency. It forces an inverse relationship on distance (`1 / (1 + distance)`) so lower distance = higher score.

### B. `orderService.js` -> `processAndRouteOrder()`
* **What it does:** The orchestrator. It ties the DB, the Math engine, and the AI together.
* **Why it's written this way:** It extracts business logic away from the Express Controller. This makes the code highly reusable—notice how both the HTTP endpoint (`routingRoutes.js`) and the background Cron job (`orderGenerator.js`) call this exact same function!
* **Edge cases handled:** If no warehouse is eligible, it immediately aborts and returns an error payload containing the `eliminatedWarehouses` reasons before making unnecessary database writes.

### C. `aiExplanation.js` -> `generateExplanation()`
* **What it does:** Connects to the Groq API (LLM) to translate the math scores into a human-readable logistics report.
* **Why it's written this way:** It uses strict **Prompt Engineering**. It injects raw JSON data (distances, scores) into the prompt string and uses system instructions to force the AI to act as a "logistics expert". 

### D. `client/src/api/axios.js`
* **What it does:** A centralized Axios instance for the frontend.
* **Why it's written this way:** It uses **Interceptors**. Instead of manually attaching the JWT `Authorization` header to all 20+ API calls across the frontend, the Request Interceptor automatically injects it. The Response Interceptor listens globally for `401 Unauthorized` errors and forcefully logs the user out.

---

## 8. Authentication & Security

**Step-by-Step Flow:**
1. Backend issues a JWT containing `{ id, role }` signed with a secret string.
2. Frontend saves it in `localStorage` and attaches it as `Bearer <token>` to headers.
3. Backend `authMiddleware.js` (`verifyToken`) checks the header, verifies the signature, and attaches `req.user` to the request object.
4. **RBAC (Role-Based Access Control):** A second middleware `requireRole('admin')` checks `req.user.role`. If the user is a 'manager', it aborts the request with a `403 Forbidden` before the controller is even executed.

**Security Pros:** Completely stateless (no server session memory).
**Security Cons:** Storing JWTs in `localStorage` is vulnerable to XSS (Cross-Site Scripting) attacks. 

---

## 9. State Management (Frontend)

The app avoids heavy libraries like Redux, utilizing standard React hooks instead.
* **Global State (`AuthContext.jsx`):** Uses React's Context API to hold the `user` object. This allows any nested component to call `useAuth()` to check if the user is logged in or to grab their role.
* **Local State (`useState`):** Used on a per-page basis to hold fetched API data (e.g., `orders`, `inventory`).
* **Router State (`location.state`):** When jumping from Order Placement to Routing Decision, data is passed silently in memory via the `navigate()` function, avoiding an immediate redundant database fetch.

---

## 10. Error Handling & Edge Cases

* **Backend:** Almost all controllers are wrapped in `try/catch` blocks. If MongoDB throws an error (e.g., validation failed), it gets caught and returned as a standard `{ success: false, message: error.message }` JSON response with a `400` or `500` status code.
* **Frontend:** API calls are wrapped in `try/catch`. The catch blocks read `err.response.data.message` and display it in an MUI `<Alert>` or `alert()` popup.
* **Edge Case (Decimals):** In `RoutingSettings.jsx`, floating-point errors (e.g., `35.2 + 64.8 = 100.000000000004`) are mitigated using `Math.abs(total - 100) < 0.01` to ensure sliders validate correctly.

---

## 11. Setup & Run Instructions

**1. Clone the repository.**
**2. Setup Backend:**
   - `cd server`
   - `npm install`
   - Create `.env` file:
     ```env
     PORT=5000
     MONGODB_URI=your_mongo_atlas_connection_string
     JWT_SECRET=your_super_secret_key
     GROQ_API_KEY=your_groq_api_key
     ENABLE_AUTO_ORDERS=false
     ```
   - Run `node seed.js` (once, to populate dummy data).
   - Run `npm start` (or `node server.js`).

**3. Setup Frontend:**
   - `cd client`
   - `npm install`
   - Create `.env` file: `VITE_API_URL=http://localhost:5000/api`
   - Run `npm run dev`.

---

## 12. Known Limitations & Possible Improvements

If I had more time, I would address the following trade-offs:

1. **Race Conditions in Inventory:** Currently, we read inventory, do math, and then call `.save()`. Under heavy concurrent load, two users might try to buy the last item simultaneously, leading to negative stock. I would change this to an atomic MongoDB `$inc` update.
2. **Cron Job Scalability:** `node-cron` runs in memory. If I horizontally scale the Node server to 5 instances, it will generate 5 random orders every 30 seconds. I would extract the cron job into an external service (like AWS EventBridge).
3. **Security:** I would migrate the JWT storage from `localStorage` to an `HttpOnly` secure cookie to completely eliminate XSS vulnerabilities.
4. **Synchronous AI:** The frontend hangs while waiting for the Groq API to respond. I would implement message queues (RabbitMQ/Redis). The API would instantly return "Processing", and the frontend would use WebSockets to listen for the completed AI result.
5. **Database Indexing:** The `RoutingHistory` and `Order` collections are not currently indexed. I would add compound indexes to speed up dashboard queries as data grows.
