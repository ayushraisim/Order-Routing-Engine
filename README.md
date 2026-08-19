# 🚚 Order Routing Engine — AI-Powered Warehouse Selection

A full-stack logistics decision platform inspired by Amazon, Flipkart, and Blinkit. Place a customer order and the system instantly selects the optimal warehouse based on distance, inventory, delivery time, and cost — with an AI-generated business explanation.

## 📖 The Problem
In modern e-commerce and logistics, when a customer places an order, the system must instantly decide which warehouse should fulfill it. Making the wrong choice leads to high shipping costs, delayed deliveries, inventory imbalances, and out-of-stock cancellations.

## 💡 The Solution
This **Order Routing Engine** acts as the brain behind fulfillment operations. It filters warehouses by active status and stock, then provides a deterministic, weighted scoring algorithm to evaluate eligible warehouses based on distance, inventory health, delivery time, and cost. Finally, it uses an **AI-powered explanation engine** to translate this complex routing logic into human-readable business context.

## 📂 Project Structure

```bash
/
├── client/          # React.js Frontend (Vite)
│   ├── src/    
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   └── pages/
└── server/          # Node.js + Express Backend
    ├── controllers/
    ├── models/
    ├── routes/
    ├── services/
    ├── server.js
    └── seed.js
```

## 🚀 Setup on a New Machine (Quick Start)

### Prerequisites
- **Node.js** (v16 or higher)
- **MongoDB** (Local instance or MongoDB Atlas cluster URL)
- **Git**

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd order-routing-engine-main
```

### 2. Backend Setup
Open a terminal and configure the backend:
```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory:
```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/order_routing
GROQ_API_KEY=gsk_your_groq_api_key_here
```

Seed the database and start the server:
```bash
node seed.js    # Seeds Indian warehouses, dummy products, and users
npm run start   # Starts the backend API (or use npm run dev)
```

### 3. Frontend Setup
Open a new terminal window:
```bash
cd client
npm install
npm run dev     # Starts the Vite development server on http://localhost:5173
```

## ⚙️ How the Routing Engine Works

```mermaid
graph TD
    A[Order Placed] --> B[Filter Active Warehouses]
    B --> C[Filter Sufficient Inventory]
    C --> D[Calculate Distance Haversine]
    D --> E[Compute 4 Weighted Factors]
    E --> F[Select Highest Scoring Warehouse]
    F --> G[Reserve Inventory]
    G --> H[Query AI for Explanation]
    H --> I[Assign Order & Save History]
```

## 🧮 Weighted Scoring Formula

| Factor | Weight | Formula | Description |
|--------|--------|---------|-------------|
| **Distance** | 35% | `1 / (1 + distance_km)` | Haversine distance in kilometers |
| **Inventory** | 35% | `availableQty / (availableQty + reservedQty)` | Total stock ratio availability |
| **Delivery** | 20% | `1 / ceil(distance_km / 200)` | Assumes 200km travel per day |
| **Cost** | 10% | `1 / (1 + distance_km * 5)` | Cost factor at ₹5 per km |

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| **POST** | `/api/route-order` | Process new order and run routing engine |
| **GET** | `/api/routing-history` | Fetch log of AI routing explanations |
| **GET/POST/PUT** | `/api/warehouses` | Manage warehouses |
| **GET/POST** | `/api/products` | Manage products |
| **GET/PUT** | `/api/inventory` | Manage inventory logic |
| **GET/POST/PUT** | `/api/orders` | Manage customer orders |

## 🛠️ Tech Stack

| Domain | Technology | Use Case |
|--------|------------|----------|
| **Frontend** | React, Vite, Material UI | Dark glassmorphism UI |
| **Backend** | Node.js, Express.js | API routing & controllers |
| **Database** | MongoDB, Mongoose | Schema definitions & persistence |
| **Map** | Leaflet, React-Leaflet | Visualizing routes and nodes |
| **AI** | Groq SDK (OpenAI GPT-OSS-20b) | Natural language business logic |

## 👥 User Roles

| Role | Credentials | Access |
|------|-------------|--------|
| **Admin** | `admin` / `admin123` | Full access (Add Warehouses, Route Orders, Dashboard) |
| **Manager** | `manager` / `manager123` | Inventory updates, mark orders Fulfilled |

## ✨ Key Features

- **Deterministic Routing**: Complex weighted calculations to prevent out-of-stock assignments.
- **AI Explanations**: Groq and `openai/gpt-oss-20b` provide business-friendly context to system decisions.
- **Interactive Mapping**: Leaflet visually draws polylines from customers to fulfillment centers across the Indian region.
- **Real-Time Inventory**: Automated reservation of quantities the exact second an order is routed.
- **Premium UI**: Seamless Material UI dark theme with glassmorphism alerts and data grids.

