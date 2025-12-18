# Task Management API — Frontend Integration Guide (Postman)

This document describes the available API endpoints, required authentication, request/response shapes, and Postman instructions for testing. Import the included `postman_collection.json` into Postman to run examples.

Base URL
- Local development: `https://task-management-deployment-kl38.onrender.com`
- Use the Postman environment variable `{{baseUrl}}` (default value:  `https://task-management-deployment-kl38.onrender.com`).

Authentication
- Type: JWT Bearer
- Header: `Authorization: Bearer <jwt>`
- Token must include a `userId` claim; the middleware uses this to load the user.
- Environment variable in Postman: `token` (set after login)

How to use the Postman collection
- Import `postman_collection.json` into Postman.
- Create an environment with variables: `baseUrl` and `token`.
- Run `Auth -> Login` to obtain a token, then copy the returned token to the `token` environment variable (or use Postman tests to auto-set it).

Response shape
- All responses are JSON and include at least `success: boolean`.
- Successful responses include `data` (and sometimes `count`). Errors use `error` or `message`.

Auth Endpoints

- POST /api/auth/register (not implemented; backend TODO)
	- Purpose: create a new user and return token.
	- Postman: `Auth -> Register` (method POST)
	- Body (raw JSON):
		{
			"name": "Jane Doe",
			"email": "jane@example.com",
			"password": "s3cret"
		}
	- Expected: `201 Created` with `data` and `token` (implementation pending).

- POST /api/auth/login (not implemented; backend TODO)
	- Purpose: authenticate user and return token.
	- Postman: `Auth -> Login` (method POST)
	- Body (raw JSON):
		{ "email": "jane@example.com", "password": "s3cret" }
	- Expected: `200 OK` with `data` and `token`.

- GET /api/auth/me
	- Purpose: return current user profile.
	- Protected: yes. In Postman set header `Authorization: Bearer {{token}}`.
	- Postman: `Auth -> Me` (method GET)

Tasks Endpoints (all protected)

- GET /api/tasks
	- Purpose: list tasks for authenticated user (includes subtasks).
	- Postman: `Tasks -> List Tasks` (method GET)
	- Response: `{ success: true, count: <n>, data: [ { task } ] }`

- GET /api/tasks/:id
	- Purpose: get a task by ID (includes subtasks).
	- Postman: `Tasks -> Get Task` (method GET). Replace `:id` in the URL with a task id.

- POST /api/tasks
	- Purpose: create a task.
	- Postman: `Tasks -> Create Task` (method POST)
	- Body example:
		{
			"title": "Write docs",
			"description": "Finish API docs",
			"status": "todo",
			"priority": "high",
			"dueDate": "2025-12-31",
			"subtasks": [{ "title": "Draft" }]
		}
	- Notes: `status` uses `in-progress` on the client; server maps it to `in_progress` for Prisma.

- PUT /api/tasks/:id
	- Purpose: update a task.
	- Postman: `Tasks -> Update Task` (method PUT). Provide subset of task fields.

- DELETE /api/tasks/:id
	- Purpose: delete a task (subtasks cascade deleted by Prisma).
	- Postman: `Tasks -> Delete Task` (method DELETE)

Subtasks Endpoints (protected)

- GET /api/tasks/:taskId/subtasks
	- Purpose: list subtasks for a task.
	- Postman: `Subtasks -> List Subtasks for Task` (method GET)

- GET /api/subtasks/:id
	- Purpose: get a subtask by id.
	- Postman: `Subtasks -> Get Subtask` (method GET)

- POST /api/tasks/:taskId/subtasks
	- Purpose: create a subtask for a task.
	- Postman: `Subtasks -> Create Subtask` (method POST)
	- Body example:
		{ "title": "Draft", "description": "Initial draft", "completed": false }

- PUT /api/subtasks/:id
	- Purpose: update a subtask.
	- Postman: `Subtasks -> Update Subtask` (method PUT)

- DELETE /api/subtasks/:id
	- Purpose: delete a subtask.
	- Postman: `Subtasks -> Delete Subtask` (method DELETE)

Implementation notes & caveats
- Many route handlers include `// TODO` comments about HTTP status codes — some endpoints currently return JSON with default statuses. Expect inconsistent HTTP status codes until TODOs are addressed.
- `routes/auth.js` `register` and `login` are not implemented; frontend cannot obtain a token from the server until these are implemented.
- `middleware/auth.js` attaches `req.user` with `id`, `email`, and `name`. If you need additional user fields, update middleware to select them.

Postman collection
- Import `postman_collection.json` from the repository root. It contains prepared requests matching the endpoints above and uses environment variables `baseUrl` and `token`.

If you'd like, I can:
- Auto-populate the Postman collection with tests that set the `token` environment variable after login.
- Implement `register` and `login` endpoints so frontend can test auth end-to-end.
