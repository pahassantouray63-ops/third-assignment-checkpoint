# Restaurant Menu and Ordering System API

## Resources
1. Menu Items
2. Categories
3. Orders
4. Order Items

---

## Menu Items Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /menu-items | Get all menu items |
| GET | /menu-items/{id} | Get specific item |
| POST | /menu-items | Add new item (admin) |
| PUT | /menu-items/{id} | Replace item (admin) |
| PATCH | /menu-items/{id} | Update item (admin) |
| DELETE | /menu-items/{id} | Delete item (admin) |
| GET | /menu-items?category=X | Filter by category |
| GET | /menu-items?available=true | Filter available only |

### Example - Get all menu items
GET /menu-items?category=drinks HTTP/1.1

Response: 200 OK
{
  "data": [
    { "id": 1, "name": "Bissap", "price": 25, "available": true },
    { "id": 2, "name": "Wonjo", "price": 20, "available": true }
  ],
  "total": 2
}

---

## Categories Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /categories | Get all categories |
| GET | /categories/{id} | Get specific category |
| GET | /categories/{id}/menu-items | Get items in category |
| POST | /categories | Create category (admin) |
| DELETE | /categories/{id} | Delete category (admin) |

---

## Orders Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /orders | Get all orders (admin) |
| GET | /orders/{id} | Get specific order |
| POST | /orders | Place a new order |
| PATCH | /orders/{id} | Update order status |
| DELETE | /orders/{id} | Cancel order |

### Example - Place a new order
POST /orders HTTP/1.1
Content-Type: application/json

{
  "tableNumber": 5,
  "items": [
    { "menuItemId": 1, "quantity": 2 },
    { "menuItemId": 3, "quantity": 1 }
  ]
}

Response: 201 Created
{
  "id": 10,
  "tableNumber": 5,
  "status": "pending",
  "total": 70,
  "createdAt": "2026-04-08T14:30:00Z"
}

---

## Status Codes
| Code | When Used |
|------|-----------|
| 200 | Successful GET or PATCH |
| 201 | Order placed successfully |
| 204 | Order cancelled |
| 400 | Missing or invalid fields |
| 401 | Not logged in |
| 403 | Not admin |
| 404 | Item or order not found |
| 500 | Server error |