Vibe Commerce - Mock E-Com Cart Backend

Requirements:
- Node.js
- npm

Setup:
1. cd backend
2. npm install
3. npm run dev   # requires nodemon

APIs:
- GET /api/products
- GET /api/cart
- POST /api/cart { productId, qty }
- DELETE /api/cart/:id
- POST /api/checkout { cartItems?, name?, email? }

DB:
- SQLite (data.sqlite created alongside index.js)

Notes:
- Products seeded on first run.
