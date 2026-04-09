# API Design Critique

## The Bad API
POST /getFares
GET /createFare.php?from=X&to=Y&price=15
POST /updatePrice/1/newPrice/18
GET /deleteFare?id=1
POST /getAllLocalities

---

## Problems Identified

### Problem 1 - Using verbs in URIs
POST /getFares        ← "get" is a verb
GET /createFare.php   ← "create" is a verb
POST /updatePrice     ← "update" is a verb
GET /deleteFare       ← "delete" is a verb
POST /getAllLocalities ← "get" and "all" are verbs

Why it is a problem:
The HTTP method (GET, POST, PUT, DELETE) is already
the verb. Adding verbs to URIs is redundant and breaks
the uniform interface REST constraint.

### Problem 2 - Exposing technology (.php)
GET /createFare.php

Why it is a problem:
Shows what technology the server uses. This is a security
risk and breaks the layered system constraint. If you
change technology you break all clients.

### Problem 3 - Wrong HTTP methods
GET /deleteFare  ← GET should never delete anything
GET /createFare  ← GET should never create anything

Why it is a problem:
GET is a safe and idempotent method. It should never
change data. Using GET to delete means anyone who
visits the URL (even a search engine) could delete data.

### Problem 4 - Data in URL instead of request body
GET /createFare.php?from=X&to=Y&price=15

Why it is a problem:
Sensitive data should be in the request body not
the URL. URLs are logged and visible in browser history.

### Problem 5 - Not using plural nouns
/getFares should be /fares
/getAllLocalities should be /localities

---

## Corrected RESTful Design

| Bad | Good | Why |
|-----|------|-----|
| POST /getFares | GET /fares | Use GET to read |
| GET /createFare.php | POST /fares | Use POST to create |
| POST /updatePrice/1/newPrice/18 | PATCH /fares/1 | Use PATCH to update |
| GET /deleteFare?id=1 | DELETE /fares/1 | Use DELETE to delete |
| POST /getAllLocalities | GET /localities | Use GET to read |