# Runbook — SupportEngineerChallenge

> Update this file as part of the exercise.

## Service overview
- **Service:** SupportEngineerChallenge.Api
- **Purpose:** Minimal task tracker (create + list tasks)
- **Data store:** SQLite (`app.db` in the API working directory)

## Common commands

**Run locally**
```bash
cd src/SupportEngineerChallenge.Api
dotnet run
```

**Run tests**
```bash
dotnet test
```

## Key endpoints
- `GET /api/tasks?userId={id}&limit={n}`
- `POST /api/tasks`

## Using log artifacts

- **Create-task 500:** Inspect `artifacts/sample_api_log.txt` (or production logs). Look for the `CreateTask request` line — `X-Client-Timestamp present=False` or `length=0` indicates missing/invalid header. The stack trace shows `FormatException` at `DateTime.Parse`.
- **Slow list:** Look for `ListTasks completed` lines with high `elapsedMs` (e.g. `artifacts/sample_slow_list_log.txt`). Correlate `userId` and `limit` with slow requests.

## Troubleshooting checklist 

### “Create task fails with 500”
- Check API logs in console.
- Verify request payload and headers.
- Look for unhandled exceptions in `POST /api/tasks`.

- Support was able to reproduce this issue
- User is seeing a "500 Internal Error Message"when trying to add a task
- Steps to reproduce:
1. Go to the Task Tracker
2. Select an user
3. Enter the name of a New Task
4. Click "Add" button

- Logs:
1. Failed Request: CreateTask request UserId=user-002 Title=test X-Client-Timestamp present=False length=0
2. Error: System.FormatException: String '' was not recognized as a valid DateTime

-Root cause:
1. We are trying to parse an empty string into a DateTime object, which is causing the 500 Internal error message
2. TaskEndpoints.cs:line 41 passes missing header value into System.DateTime.Parse(String s) without validating 

- Fix suggested:
1.At TaskEndpoints.cs:line 41 DateTime.Parse() was replaced for DateTime.TryParse()


### “Tasks list is slow”
- Confirm dataset size (seed can be large).
- Inspect how the list endpoint fetches and filters data.
- Review query patterns and database usage.

- Support was not able to reproduce this issue

### “Duplicates / wrong order after refresh”
- Compare API response vs UI rendering.
- Check the UI state update logic during refresh.
- Verify how the list is merged and ordered.

- Support was able to reproduce this task
- User is seeing duplicated tasks and tasks out of order when clicking the button "Refresh"

- Steps to reproduce:
1. Go to the Task Tracker
2. Click "Refresh" button

- Logs:
1. UI is showing duplicated tasks, however, API is not
2. Example UI: user-001
3987	Seeded task 3987 for user-001	open	5/25/2026, 1:42:43 PM
3987	Seeded task 3987 for user-001	open	5/25/2026, 1:42:43 PM
1880	Seeded task 1880 for user-001	open	5/25/2026, 1:43:43 PM
1880	Seeded task 1880 for user-001	open	5/25/2026, 1:43:43 PM
3. Example API response: http://localhost:5000/api/tasks?userId=user-001&limit=50
  {
    "id": 7669,
    "userId": "user-001",
    "title": "Seeded task 7669 for user-001",
    "status": "open",
    "createdAt": "2026-05-25T13:44:43.223078",
    "updatedAt": "2026-05-25T13:44:43.223078"
  },
  {
    "id": 9276,
    "userId": "user-001",
    "title": "Seeded task 9276 for user-001",
    "status": "done",
    "createdAt": "2026-05-25T13:44:43.223078",
    "updatedAt": "2026-05-25T13:44:43.223078"
  },
  {
    "id": 1880,
    "userId": "user-001",
    "title": "Seeded task 1880 for user-001",
    "status": "open",
    "createdAt": "2026-05-25T13:43:43.223078",
    "updatedAt": "2026-05-25T13:43:43.223078"
  },
  {
    "id": 3987,
    "userId": "user-001",
    "title": "Seeded task 3987 for user-001",
    "status": "open",
    "createdAt": "2026-05-25T13:42:43.223078",
    "updatedAt": "2026-05-25T13:42:43.223078"
  }
]

-Root cause:
1. We can see here that the API is returning unique values: http://localhost:5000/api/tasks?userId=user-001&limit=50
2. Based on the logs and API response, this error is probably not coming from the database or API
3. Most probably this issue is on the front-end side on how they are displaying the info from the API
- Fix suggested:
1.Contact the front-end team to see if they can impkement a fix on how this list is being displayed after the refresh


## Verification steps 
- Create tasks from UI and via Swagger.
- Refresh tasks repeatedly; confirm no duplicates and ordering is correct.
- Validate list endpoint returns only requested user's tasks.

## Rollback / mitigation ideas 
- Roll back to last known good version.
- Temporarily disable problematic client behavior (feature flag / UI change).
- Add guardrails (e.g. input validation, error handling) to prevent unhandled exceptions.
