# PASSO API Complete Design

## Resources
1. Fares
2. Localities
3. Vehicle Types

---

## Fares Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /fares | Get all fares |
| GET | /fares/{id} | Get specific fare |
| POST | /fares | Create new fare (admin) |
| PUT | /fares/{id} | Replace fare (admin) |
| PATCH | /fares/{id} | Update fare fields (admin) |
| DELETE | /fares/{id} | Delete fare (admin) |

### Query Parameters
| Parameter | Example | Purpose |
|-----------|---------|---------|
| from | ?from=Banjul | Filter by starting location |
| to | ?to=Serekunda | Filter by destination |
| vehicleType | ?vehicleType=Taxi | Filter by vehicle |
| sort | ?sort=price | Sort results |
| order | ?order=asc | Sort direction |
| limit | ?limit=10 | Number of results |
| offset | ?offset=20 | Pagination |

---

## Example 1 - Get all fares from Banjul to Serekunda

### Request
GET /fares?from=Banjul&to=Serekunda HTTP/1.1
Host: api.passo.gm
Accept: application/json

### Response
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": 1,
      "from": "Banjul",
      "to": "Serekunda",
      "vehicleType": "Taxi",
      "price": 15,
      "lastUpdated": "2026-03-01"
    },
    {
      "id": 2,
      "from": "Banjul",
      "to": "Serekunda",
      "vehicleType": "Bus",
      "price": 12,
      "lastUpdated": "2026-03-01"
    }
  ],
  "total": 2
}

---

## Example 2 - Create a new fare

### Request
POST /fares HTTP/1.1
Host: api.passo.gm
Content-Type: application/json
Authorization: Bearer admin-token

{
  "from": "Soma",
  "to": "Farafenni",
  "vehicleType": "Taxi",
  "price": 50
}

### Response
HTTP/1.1 201 Created
{
  "id": 9,
  "from": "Soma",
  "to": "Farafenni",
  "vehicleType": "Taxi",
  "price": 50,
  "lastUpdated": "2026-04-08"
}

---

## Example 3 - Update a fare price

### Request
PATCH /fares/1 HTTP/1.1
Content-Type: application/json
Authorization: Bearer admin-token

{
  "price": 18
}

### Response
HTTP/1.1 200 OK
{
  "id": 1,
  "from": "Banjul",
  "to": "Serekunda",
  "vehicleType": "Taxi",
  "price": 18,
  "lastUpdated": "2026-04-08"
}

---

## Example 4 - Delete a fare

### Request
DELETE /fares/1 HTTP/1.1
Authorization: Bearer admin-token

### Response
HTTP/1.1 204 No Content

---

## Localities Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /localities | Get all localities |
| GET | /localities/{name} | Get specific locality |
| GET | /localities/{name}/fares | Get fares for locality |

## Example 5 - Get all localities

### Request
GET /localities HTTP/1.1

### Response
HTTP/1.1 200 OK
{
  "data": [
    "Banjul",
    "Serekunda",
    "Brikama",
    "Farafenni",
    "Soma"
  ],
  "total": 5
}

---

## Vehicle Types Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /vehicle-types | Get all vehicle types |
| GET | /vehicle-types/{type}/fares | Get fares by vehicle |

## Example 6 - Search by vehicle type

### Request
GET /vehicle-types/Taxi/fares HTTP/1.1

### Response
HTTP/1.1 200 OK
{
  "data": [
    { "id": 1, "from": "Banjul", "to": "Serekunda", "price": 15 },
    { "id": 4, "from": "Brikama", "to": "Banjul", "price": 25 }
  ],
  "total": 2
}

---

## Status Codes Used
| Code | Meaning | When Used |
|------|---------|-----------|
| 200 | OK | Successful GET or PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Not logged in |
| 403 | Forbidden | Not admin |
| 404 | Not Found | Fare does not exist |
| 500 | Server Error | Database crash |