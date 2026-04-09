# Library API Design

## Resources
1. Books
2. Authors
3. Members
4. Loans

---

## Books Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /books | Get all books |
| GET | /books/{id} | Get specific book |
| POST | /books | Add new book |
| PUT | /books/{id} | Replace book info |
| PATCH | /books/{id} | Update book fields |
| DELETE | /books/{id} | Delete a book |
| GET | /books?title=X | Search by title |
| GET | /books?author=X | Search by author |

### Example Request - Get all books
GET /books?title=Harry+Potter HTTP/1.1
Host: api.library.com
Accept: application/json

### Example Response
{
  "data": [
    {
      "id": 1,
      "title": "Harry Potter",
      "author": "J.K. Rowling",
      "available": true
    }
  ],
  "total": 1
}

---

## Authors Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /authors | Get all authors |
| GET | /authors/{id} | Get specific author |
| GET | /authors/{id}/books | Get all books by author |
| POST | /authors | Add new author |
| PUT | /authors/{id} | Update author |
| DELETE | /authors/{id} | Delete author |

### Example Request - Get books by author
GET /authors/1/books HTTP/1.1

### Example Response
{
  "data": [
    { "id": 1, "title": "Harry Potter", "available": true }
  ],
  "total": 1
}

---

## Members Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /members | Get all members |
| GET | /members/{id} | Get specific member |
| POST | /members | Register new member |
| PUT | /members/{id} | Update member info |
| DELETE | /members/{id} | Remove member |
| GET | /members/{id}/loans | Get member's loans |

---

## Loans Endpoints

| Method | URI | Purpose |
|--------|-----|---------|
| GET | /loans | Get all loans |
| GET | /loans/{id} | Get specific loan |
| POST | /loans | Borrow a book |
| PATCH | /loans/{id} | Return a book |
| GET | /loans?memberId=X | Get loans by member |

### Example Request - Borrow a book
POST /loans HTTP/1.1
Content-Type: application/json

{
  "memberId": 1,
  "bookId": 5,
  "dueDate": "2026-05-01"
}

### Example Response
HTTP/1.1 201 Created
{
  "id": 10,
  "memberId": 1,
  "bookId": 5,
  "borrowedAt": "2026-04-08",
  "dueDate": "2026-05-01",
  "returned": false
}

---

## Relationships Between Resources
- An Author has many Books
- A Member can have many Loans
- A Book can have many Loans (over time)
- A Loan belongs to one Member and one Book