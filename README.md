# Reading List – Assignment 9

Web Programming – Fall 2026  
Student: Harun Ahmet Koç  
Student ID: 230408013

## About

The Reading List is a small full-stack application. Express provides a REST API for books stored in memory, and the React client lets users search, filter, sort, add, edit, mark, rate and delete books. The server computes statistics from its current data. There is no database or authentication.

## Installation and running

Use an LTS version of Node.js. The project was tested with Node.js v24.24.0.

Open two terminal windows in the project folder.

**Terminal 1 – server**

```bash
cd server
npm ci
npm start
```

The default server address is http://localhost:3000. The default allowed client origin is http://localhost:5173. Use npm run dev to restart automatically when server files change.

**Terminal 2 – client**

```bash
cd client
npm ci
npm run dev -- --strictPort
```

Open http://localhost:5173 in the browser. The default API base URL is http://localhost:3000/api. If you use another server or client port, set the matching variables, for example on macOS/Linux:

```bash
# Server terminal
PORT=4000 CLIENT_ORIGIN=http://localhost:5174 npm start

# Client terminal
VITE_API_URL=http://localhost:4000/api npm run dev -- --port 5174 --strictPort
```

You may also copy client/.env.example to client/.env and edit VITE_API_URL locally. Do not commit .env. The client makes direct cross-origin requests, not requests through a Vite proxy.

## File organization

- server/server.js: Express configuration, REST routes, CORS and error handling.
- server/booksStore.js: Seed data, async immutable CRUD operations, filtering, sorting and statistics.
- server/validate.js: Book, identifier and query validation.
- client/src/api/books.js: Shared Fetch API helper and endpoint functions.
- client/src/components/: Controlled filters, book form, book list, and statistics.
- client/src/App.jsx: UI state, request cleanup and confirmed mutations.
- client/src/main.jsx: React entry point.
- client/src/index.css: Minimal styling.
- client/.env.example: Example API base URL.
- .gitignore: Excludes dependencies, build output and private environment files.

## API notes

The server automatically assigns numeric IDs. POST and PUT require the title, author, year and genre; read and rating default to false and null. PATCH merges the submitted fields into the current book and validates the complete result. Unknown body fields, including client-provided id, do not become stored fields.

GET /api/books supports genre, read, q, sort, order, limit and page. Sorting uses a copy instead of modifying the stored books array. Unrated books are always placed last when sorting by rating.

GET /api/crash is an intentional demonstration endpoint. It throws inside an async handler so the error middleware returns JSON with status 500. It is included for this assignment only; it is not an application feature.

## Testing evidence – curl --include

The following are real responses captured against a test server on port 38290. The commands use the same API as the default port 3000. The records show the initial statistics, combined filters, one book, creation, validation, repeated queries, duplicate rejection, PUT, PATCH, deletion, repeated deletion and final statistics.

```text
$ curl --include --max-time 4 -X GET http://127.0.0.1:38290/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-JvXDmIif6zwDCKQ3nP8/0IEPgEE"
Date: Fri, 18 Dec 2026 09:20:01 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":6,"read":4,"unread":2,"averageRating":4.5,"byGenre":{"fantasy":2,"fiction":2,"science":1,"history":1}}
```

```text
$ curl --include --max-time 4 -X GET 'http://127.0.0.1:38290/api/books?genre=fantasy&read=true&sort=year&order=desc'
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 235
ETag: W/"eb-gQVIKe8bs+LMAqkLhjL6lXr7esc"
Date: Fri, 18 Dec 2026 09:20:01 GMT
Connection: keep-alive
Keep-Alive: timeout=5

[{"id":6,"title":"The Fellowship of the Ring","author":"J.R.R. Tolkien","year":1954,"genre":"fantasy","read":true,"rating":5},{"id":1,"title":"The Hobbit","author":"J.R.R. Tolkien","year":1937,"genre":"fantasy","read":true,"rating":5}]
```

```text
$ curl --include --max-time 4 -X GET http://127.0.0.1:38290/api/books/1
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 108
ETag: W/"6c-wksYbf6e3ZJvQpjSjKuybvZ7BPQ"
Date: Fri, 18 Dec 2026 09:20:01 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":1,"title":"The Hobbit","author":"J.R.R. Tolkien","year":1937,"genre":"fantasy","read":true,"rating":5}
```

```text
$ curl --include --max-time 4 -X POST -H 'Content-Type: application/json' --data-binary '{"title":"  Test Book  ","author":"Sample Author","year":2020,"genre":"science","id":999}' http://127.0.0.1:38290/api/books
HTTP/1.1 201 Created
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Location: /api/books/7
Content-Type: application/json; charset=utf-8
Content-Length: 110
ETag: W/"6e-JeYuhOww47juH13EJvgn9ysC5DU"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":7,"title":"Test Book","author":"Sample Author","year":2020,"genre":"science","read":false,"rating":null}
```

```text
$ curl --include --max-time 4 -X GET http://127.0.0.1:38290/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-hMZDAmGrfp7BNYGNPJmecUZajic"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":7,"read":4,"unread":3,"averageRating":4.5,"byGenre":{"fantasy":2,"fiction":2,"science":2,"history":1}}
```

```text
$ curl --include --max-time 4 -X POST -H 'Content-Type: application/json' --data-binary '{"title":"Bad","author":"X","year":999,"genre":"fiction"}' http://127.0.0.1:38290/api/books
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 70
ETag: W/"46-fS56UIU73Fn7Yrta4L2r/UueoQk"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Year must be an integer between 1000 and the current year."}
```

```text
$ curl --include --max-time 4 -X GET 'http://127.0.0.1:38290/api/books?genre=fiction&genre=history'
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 54
ETag: W/"36-eWIQheY9O7QXLeBXlRo8gfVZkyI"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Invalid or repeated query parameter: genre"}
```

```text
$ curl --include --max-time 4 -X GET http://127.0.0.1:38290/api/books/999999
HTTP/1.1 404 Not Found
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 27
ETag: W/"1b-z2XdT0RBVuOwsYq0WL+e3NUScIM"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Book not found."}
```

```text
$ curl --include --max-time 4 -X POST -H 'Content-Type: application/json' --data-binary '{"title":"test book","author":"SAMPLE AUTHOR","year":2020,"genre":"science"}' http://127.0.0.1:38290/api/books
HTTP/1.1 409 Conflict
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 61
ETag: W/"3d-GBnKybuWIP+OinY/nj2iyiSjGGI"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"A book with this title and author already exists."}
```

```text
$ curl --include --max-time 4 -X PUT -H 'Content-Type: application/json' --data-binary '{"title":"Test Book Revised","author":"Sample Author","year":2021,"genre":"history","read":true,"rating":4}' http://127.0.0.1:38290/api/books/7
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 114
ETag: W/"72-SeqtwJ5xrDXvxw8PPMPt4siFVKc"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":7,"title":"Test Book Revised","author":"Sample Author","year":2021,"genre":"history","read":true,"rating":4}
```

```text
$ curl --include --max-time 4 -X PATCH -H 'Content-Type: application/json' --data-binary '{"rating":5,"ignored":"yes","id":999}' http://127.0.0.1:38290/api/books/7
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 114
ETag: W/"72-Vkj0iUQNIIzjwhRaHYzVj+S9+34"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"id":7,"title":"Test Book Revised","author":"Sample Author","year":2021,"genre":"history","read":true,"rating":5}
```

```text
$ curl --include --max-time 4 -X DELETE http://127.0.0.1:38290/api/books/7
HTTP/1.1 204 No Content
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

```text
$ curl --include --max-time 4 -X DELETE http://127.0.0.1:38290/api/books/7
HTTP/1.1 404 Not Found
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 27
ETag: W/"1b-z2XdT0RBVuOwsYq0WL+e3NUScIM"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Book not found."}
```

```text
$ curl --include --max-time 4 -X GET http://127.0.0.1:38290/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://localhost:5173
Vary: Origin
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-JvXDmIif6zwDCKQ3nP8/0IEPgEE"
Date: Fri, 18 Dec 2026 09:20:02 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":6,"read":4,"unread":2,"averageRating":4.5,"byGenre":{"fantasy":2,"fiction":2,"science":1,"history":1}}
```

## Browser Network evidence

I tested the client and server in Chromium on separate origins (client http://127.0.0.1:38191, server http://127.0.0.1:38190). When a book was created, the browser sent an OPTIONS preflight for /api/books before sending the JSON POST. The Chromium DevTools Network response showed status 204 No Content and these actual response headers:

```text
OPTIONS http://127.0.0.1:38190/api/books
HTTP status: 204
Access-Control-Allow-Headers: content-type
Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,DELETE
Access-Control-Allow-Origin: http://127.0.0.1:38191
Connection: keep-alive
Content-Length: 0
Date: Fri, 18 Dec 2026 09:20:40 GMT
Keep-Alive: timeout=5
Vary: Origin, Access-Control-Request-Headers
X-Powered-By: Express
```

The allowed origin matched the client, POST appeared in the allowed methods, and content-type was allowed. The browser was therefore able to continue with the POST request.

## Reasoning questions

### 1. Parameters

The book ID identifies one resource, so it belongs in the route path, such as /api/books/1. Genre and sort change the selection and presentation of a collection, so they are query parameters on /api/books. If ID were a query parameter, the server would need another way to distinguish a single object request from the collection request.

### 2. Body parsing

Experiment: I moved express.json() below the routes in a temporary server copy, then sent a valid JSON POST to /api/books. The terminal printed "Observed body: undefined" and the POST returned 400 because the handler could not obtain a book object. The normal version registers the parser before all routes.

### 3. One response

Experiment: I removed the return before the early 404 in the GET /api/books/:id route and requested /api/books/999999. The client received the initial 404, but the server then attempted to send another JSON response and logged "Cannot set headers after they are sent to the client". The return is necessary to stop the handler after an error response.

### 4. PUT and PATCH

PATCH is better for changing only a rating from 4 to 5, because the book's title, author and other properties should stay the same. PUT is better when submitting the complete edit form because it replaces the book with the supplied complete resource fields. The curl examples use both methods on the same book.

### 5. CORS

Experiment: I set CLIENT_ORIGIN to http://localhost:9999 and opened the React client from http://127.0.0.1:38191. Chromium's console reported that the request was blocked by CORS because the Access-Control-Allow-Origin value did not equal the supplied origin. The server logged GET /api/books?order=asc and GET /api/stats, but the browser refused to let the client read the responses; curl still returned six books because it does not enforce the browser same-origin policy.

### 6. Validation

Client checks help users fill the form, but a person can bypass the React page and send HTTP requests directly. The server therefore checks types, allowed values, required fields and duplicates before making any change. This keeps invalid data out of the shared collection.

### 7. State

Experiment: I added a temporary book and the statistics showed seven books, then restarted the server. The same statistics route returned six books again, so the changes had only been stored in process memory. A database or another persistent storage mechanism would be needed to keep changes after a restart.

## Self-study notes

- **Query encoding:** URLSearchParams creates a URL-safe query string. The client sets each active filter and serializes it before sending GET /api/books.
  - https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams
- **String sorting:** localeCompare returns a negative, zero or positive result for string ordering. The store uses this for titles and authors and numerical comparison for years and ratings.
  - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare
- **Vite environment variables:** Vite exposes variables prefixed with VITE_ through import.meta.env. VITE_API_URL is therefore available to the API module, but should never contain a secret.
  - https://vite.dev/guide/env-and-mode
- **Empty response:** Express res.end() finishes a response without a body. DELETE uses res.status(204).end(), and the client returns null rather than trying to parse JSON.
  - https://expressjs.com/en/5x/api/response/
- **Request cancellation:** AbortController provides a signal to fetch and abort() cancels a pending request, which can cause an AbortError. The list and statistics effects abort their old requests during cleanup and ignore cancelled results.
  - https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
- **CORS:** The cors middleware writes response headers and the browser decides whether the client can read the response. The server uses a single configured origin instead of a wildcard.
  - https://expressjs.com/en/resources/middleware/cors/
  - https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request

## Challenges

The main challenges were validating the merged book for PATCH, checking duplicates without mutating stored data, and sorting unrated books last in both directions. Connecting the two applications also required matching the CORS origin and handling cancelled requests and empty 204 responses correctly. The client refreshes the book list and statistics only after a successful change, so a failed request does not add a false result to the screen.

## Final checks

The server was tested for all CRUD methods, invalid IDs and queries, duplicate records, filtering, pagination, statistics, malformed JSON and the demonstration 500 route. The client build passed, and browser tests covered search, filtering, sorting, creating, toggling read, rating, editing, duplicate errors, deleting, statistics and CORS preflight. The temporary experiment versions were removed before delivery.
