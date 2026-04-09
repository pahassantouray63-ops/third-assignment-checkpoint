# Status Code Practice

## 1. User successfully gets list of fares
Status Code: 200 OK
Response:
{
  "data": [...fares],
  "total": 8
}

## 2. User creates a new fare (admin)
Status Code: 201 Created
Response:
{
  "id": 9,
  "from": "Soma",
  "to": "Farafenni",
  "vehicleType": "Taxi",
  "price": 50
}

## 3. User tries to create fare without "from" field
Status Code: 400 Bad Request
Response:
{
  "error": "Validation Failed",
  "message": "The 'from' field is required",
  "field": "from",
  "code": "MISSING_FIELD"
}

## 4. User requests fare ID 999 (does not exist)
Status Code: 404 Not Found
Response:
{
  "error": "Fare not found",
  "id": 999
}

## 5. User tries to delete a fare (not logged in)
Status Code: 401 Unauthorized
Response:
{
  "error": "Unauthorized",
  "message": "You must be logged in to perform this action"
}

## 6. User logged in as passenger tries to delete fare (not admin)
Status Code: 403 Forbidden
Response:
{
  "error": "Forbidden",
  "message": "You do not have permission to delete fares"
}

## 7. Server database crashes during request
Status Code: 500 Internal Server Error
Response:
{
  "error": "Internal Server Error",
  "message": "Something went wrong. Please try again later."
}

## 8. User successfully updates fare price
Status Code: 200 OK
Response:
{
  "id": 1,
  "from": "Banjul",
  "to": "Serekunda",
  "vehicleType": "Taxi",
  "price": 18,
  "lastUpdated": "2026-04-08"
}

## 9. User makes 3 identical DELETE requests for same fare
First request:  204 No Content  ← deleted successfully
Second request: 404 Not Found   ← already deleted
Third request:  404 Not Found   ← already deleted
Note: DELETE is idempotent - the result is the same,
the fare is gone either way.

## 10. User sends malformed JSON
Status Code: 400 Bad Request
Response:
{
  "error": "Bad Request",
  "message": "Invalid JSON format in request body"
}