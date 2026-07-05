# Todo API Contract Design

**Date**: 2026-07-05
**Status**: Approved
**Purpose**: Design the Todo API contract in Postman (Collection + Mock Server + Tests) before writing any backend code, so a later C# (ASP.NET Core) implementation has a concrete, agreed-upon target to match.

## Scope

**In scope**: contract design for 5 CRUD endpoints, a Postman Collection, an Environment (`{{baseUrl}}`), a Mock Server backed by saved examples, Tests scripts, and a public GitHub repo holding the exported Collection JSON for future CI use.

**Explicitly out of scope** (YAGNI — add later if actually needed):
- Pagination / filtering query params on `GET /todos`
- Authentication / authorization
- `PATCH` (partial update) — only full-replace `PUT` is designed
- The CI workflow itself (a GitHub Actions job running `newman` against this collection is a natural next step, but is not built as part of this task)

## Data model

Classic minimal model, matching the Microsoft ASP.NET Core Web API tutorial (`TodoApi`) shape so the later C# implementation can reuse it directly:

```json
{
  "id": 1,
  "title": "Buy milk",
  "isCompleted": false
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | `long` (integer) | Server-assigned, auto-increment. Never accepted from the client. |
| `title` | `string` | Required, non-empty. |
| `isCompleted` | `boolean` | Defaults to `false` on creation. |

## Error format

Errors follow ASP.NET Core's default `ProblemDetails` / `ValidationProblemDetails` shape (RFC 7807), so the contract requires zero translation when the real backend is built — the framework produces this shape automatically.

**404 Not Found** (`ProblemDetails`):
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
  "title": "Not Found",
  "status": 404,
  "traceId": "00-mock-trace-id-00"
}
```

**400 Bad Request** (`ValidationProblemDetails`):
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": ["The Title field is required."]
  },
  "traceId": "00-mock-trace-id-00"
}
```

`traceId` is illustrative only — mock examples use a fixed placeholder string; the real backend will generate a real one.

A non-numeric `id` segment (e.g. `/todos/abc`) is a routing-level 404 produced by the framework before any handler code runs — not a designed business-logic branch, so it isn't given its own contract row below.

## Endpoint contracts

Base path: `{{baseUrl}}/todos`

### 1. `GET /todos` — List Todos

- Request: no body, no query params.
- `200 OK` — array of Todo (possibly empty):
  ```json
  [
    { "id": 1, "title": "Buy milk", "isCompleted": false },
    { "id": 2, "title": "Walk the dog", "isCompleted": true }
  ]
  ```
  An empty list is still `200 []`, not `404` — an empty collection is a valid successful result.
- No error responses.

### 2. `GET /todos/{id}` — Get Todo by Id

- Request: no body. Path variable `id` (long).
- `200 OK` — single Todo object.
- `404 Not Found` — `ProblemDetails`, when `id` does not exist.

### 3. `POST /todos` — Create Todo

- Request body:
  ```json
  { "title": "Buy milk" }
  ```
- `201 Created` — the created Todo, with server-assigned `id` and `isCompleted: false`, plus a `Location` header pointing at `{{baseUrl}}/todos/{id}`.
  ```json
  { "id": 1, "title": "Buy milk", "isCompleted": false }
  ```
- `400 Bad Request` — `ValidationProblemDetails`, when `title` is missing or empty.

### 4. `PUT /todos/{id}` — Update Todo (full replace)

- Request body — both fields required (full replace, no `PATCH` exists in this contract):
  ```json
  { "title": "Buy milk", "isCompleted": true }
  ```
- `204 No Content` — success. No response body, matching the canonical ASP.NET Core tutorial and consistent with `DELETE` below.
- `404 Not Found` — `ProblemDetails`, when `id` does not exist.
- `400 Bad Request` — `ValidationProblemDetails`, when `title` is missing or empty.

### 5. `DELETE /todos/{id}` — Delete Todo

- Request: no body. Path variable `id` (long).
- `204 No Content` — success, no response body.
- `404 Not Found` — `ProblemDetails`, when `id` does not exist.

## Postman artifacts

- `postman/todo-api.postman_collection.json` — one collection, 5 top-level requests (flat, no folders), in the order above.
- `postman/todo-api.postman_environment.json` — one environment ("Todo API - Mock") with a single variable `baseUrl` (empty placeholder until the Mock Server is created).

**Division of labor** (by explicit request): only `POST /todos` (Create Todo) is fully built out — request body, two saved Examples (`201 Created`, `400 Validation Error`), and a Tests script. The other four requests are committed as skeletons (correct method + URL + path variables already wired up) with a `description` pointing back to this doc's contract table, section by section. Building their saved Examples and Tests scripts by hand, directly in the Postman app, is the intended learning exercise — that hands-on practice is the point of this project, not just having a finished artifact.

## Mock Server matching mechanics

A Postman Mock Server matches an incoming request to a saved Example primarily by method + URL. When a single request has **multiple** saved Examples (e.g. a success and an error case), that default matching does not reliably pick the one you want. The deterministic fix is the `x-mock-response-name` request header — set it to the exact Example name, and the mock server returns that Example regardless of other matching heuristics.

The worked `POST /todos` request ships with `x-mock-response-name: 201 Created` set by default, so sending it as-is against the mock server deterministically returns the happy path. To see the `400 Validation Error` example instead, change that header's value to `400 Validation Error` (or duplicate the request and change the header on the copy). Apply the same header technique when hand-building Examples for the other four requests (`GET /todos/{id}` and `PUT /todos/{id}` each need it to distinguish their success/`404`/`400` cases; `DELETE /todos/{id}` needs it for success vs. `404`).

## Tests scripts

Each request's Tests tab asserts on `pm.response.code` and, where applicable, on response body shape/types using `pm.response.json()`. Because some requests have more than one valid outcome (e.g. `POST /todos` can legitimately return `201` or `400` depending on which Example was selected), the Tests script branches on the actual status code rather than assuming a single fixed outcome — see the worked `POST /todos` script for the pattern to copy.

## GitHub

- New repo: `todo-api-contract`, public, owned by `lyqnb77`.
- Created via `gh repo create todo-api-contract --public --source=. --remote=origin`, initial commit pushed to `main`.
- The exported Collection JSON living in `postman/` is the artifact a later CI job (e.g. `newman run postman/todo-api.postman_collection.json -e postman/todo-api.postman_environment.json`) would consume — wiring that CI job up is future work, not part of this task.
