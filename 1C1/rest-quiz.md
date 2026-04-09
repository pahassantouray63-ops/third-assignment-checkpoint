# REST Principles Quiz

## 1. What does REST stand for?
REST stands for REpresentational State Transfer.
It is a style of designing APIs that uses standard HTTP methods,
resources identified by URLs, and stateless communication.

## 2. Name and explain 3 of the 6 REST constraints

### 1. Stateless
Every request must contain all the information needed to process it.
The server does not remember previous requests.
Example: Every request to GET /fares must include all needed info
like filters or authentication — the server does not remember
who you are from the last request.

### 2. Client-Server Architecture
The client and server are separated. The client handles the
user interface and the server handles data and business logic.
They communicate only through HTTP.
Example: The PASSO mobile app (client) is separate from
the PASSO API server. They can be updated independently.

### 3. Uniform Interface
All resources follow the same consistent patterns.
This makes the API predictable and easy to learn.
Example: Whether you are getting fares or localities,
the pattern is always the same:
GET /fares, GET /localities, GET /vehicle-types

## 3. Why is statelessness important for scalability?
Statelessness means any server can handle any request because
no session data is stored on the server. This means you can
add more servers easily to handle more users without worrying
about which server a user is connected to. If one server goes
down, another can handle the request immediately.

## 4. What is the difference between PUT and PATCH?
PUT replaces the ENTIRE resource with new data.
PATCH only updates the SPECIFIC fields you send.

Example:
PUT /fares/1 → You must send ALL fields (from, to, vehicleType, price)
PATCH /fares/1 → You only send what changed e.g. { "price": 18 }

## 5. Why use nouns instead of verbs in URIs?
Because the HTTP method (GET, POST, PUT, DELETE) already IS the verb.
Adding verbs to URIs is redundant and confusing.

Bad:  POST /createFare    (verb in URI)
Good: POST /fares         (noun in URI, POST is the verb)

Bad:  GET /getFares       (verb in URI)
Good: GET /fares          (noun in URI, GET is the verb)

## 6. What does idempotent mean? Give an example.
Idempotent means calling the same request multiple times
produces the same result as calling it once.

Example:
GET /fares/1 called 10 times → returns same fare every time ✅
DELETE /fares/1 called 10 times → fare is deleted, same result ✅
POST /fares called 10 times → creates 10 new fares! ❌ NOT idempotent