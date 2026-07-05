# Todo API Contract

A Postman-first design of a Todo REST API: the contract (endpoints, request/response JSON, status codes) is designed and mocked here *before* any backend code exists. The goal is to have a concrete target to implement against later in C# (ASP.NET Core).

Full contract, rationale, and mock-server mechanics: [`docs/superpowers/specs/2026-07-05-todo-api-contract-design.md`](docs/superpowers/specs/2026-07-05-todo-api-contract-design.md).

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/todos` | List all todos |
| `GET` | `/todos/{id}` | Get one todo |
| `POST` | `/todos` | Create a todo |
| `PUT` | `/todos/{id}` | Replace a todo |
| `DELETE` | `/todos/{id}` | Delete a todo |

## Setup

1. Open Postman → **Import** → select both files in [`postman/`](postman/):
   - `todo-api.postman_collection.json`
   - `todo-api.postman_environment.json`
2. Select the collection → **⋮** → **Mock collection** → create the mock server.
3. Copy the generated mock URL (`https://<id>.mock.pstmn.io`).
4. Open the **Todo API - Mock** environment → set `baseUrl` to that URL → save.
5. Select the **Todo API - Mock** environment (top-right dropdown) → send requests.

## Status

- [x] `POST /todos` (Create Todo) — fully built: request body, `201 Created` / `400 Validation Error` examples, Tests script. Use this as the template for the rest.
- [ ] `GET /todos` (List Todos) — skeleton only, needs saved example(s) + Tests.
- [ ] `GET /todos/{id}` (Get Todo by Id) — skeleton only, needs `200`/`404` examples + Tests.
- [ ] `PUT /todos/{id}` (Update Todo) — skeleton only, needs `204`/`404`/`400` examples + Tests.
- [ ] `DELETE /todos/{id}` (Delete Todo) — skeleton only, needs `204`/`404` examples + Tests.

When adding examples for the unchecked requests, use the `x-mock-response-name` request header to pin which saved example the mock server returns (see the design doc's "Mock Server matching mechanics" section, and the header already set on the `POST /todos` request for a working example).
