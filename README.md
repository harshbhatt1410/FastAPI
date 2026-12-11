# FastAPI Campaigns API

A small REST API for creating and managing campaigns. It is built with
FastAPI, SQLModel, SQLAlchemy, Pydantic, and SQLite.

## Features

- Create, read, update, and delete campaigns
- SQLite database with automatic table creation
- Seed campaigns created on first startup
- Pydantic request and response validation
- Interactive API documentation with Swagger UI and ReDoc
- Generic response envelope for campaign endpoints

## Project structure

```text
FastAPI/
|-- App/
|   |-- __init__.py
|   `-- main.py
|-- database.db
|-- requirements.txt
`-- README.md
```

## Requirements

- Python 3.10 or newer
- A virtual environment is recommended

The project dependencies are listed in `requirements.txt`.

## Installation

Clone the repository and enter the project directory:

```powershell
git clone https://github.com/harshbhatt1410/FastAPI.git
cd FastAPI
```

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

## Run the server

Start the development server from the project root:

```powershell
python -m fastapi dev App/main.py
```

The server starts at:

- API: `http://127.0.0.1:8000`
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

The FastAPI development command watches the project for file changes and
reloads the server automatically.

## Database

The application uses a relative SQLite URL (`sqlite:///database.db`). The
database file is created in the process's current working directory.

When the documented command is run from the project root, the database is
stored at `database.db` in the project root. Running the server from `App/`
instead creates `App/database.db`.

On startup, the application:

1. Creates the `campaign` table when it does not exist.
2. Adds two sample campaigns when the table is empty.
3. Keeps existing campaign records on later starts.

The database file is application data, so remove it only when you intentionally
want to reset the campaign records.

## API endpoints

All campaign responses use this envelope:

```json
{
  "data": {}
}
```

For a list response, `data` contains an array.

### Home

`GET /`

Returns a welcome message:

```json
{
  "message": "Hello World!"
}
```

### List campaigns

`GET /campaigns`

Returns all campaigns:

```json
{
  "data": [
    {
      "campaign_id": 1,
      "name": "Summer Launch",
      "due_date": "2026-12-11T06:52:18.877573Z",
      "created_at": "2026-12-11T06:52:18.877663Z"
    }
  ]
}
```

### Get one campaign

`GET /campaigns/{id}`

Returns the campaign with the supplied ID.

Example:

```powershell
curl.exe http://127.0.0.1:8000/campaigns/1
```

If the ID does not exist, the API returns HTTP `404`:

```json
{
  "detail": "Campaign not found"
}
```

### Create a campaign

`POST /campaigns`

Request body:

```json
{
  "name": "New Campaign",
  "due_date": "2026-12-31T00:00:00Z"
}
```

Example:

```powershell
curl.exe -X POST http://127.0.0.1:8000/campaigns `
  -H "Content-Type: application/json" `
  -d '{\"name\":\"New Campaign\",\"due_date\":\"2026-12-31T00:00:00Z\"}'
```

The endpoint returns HTTP `201` and the created campaign.

### Update a campaign

`PUT /campaigns/{id}`

The request body uses the same fields as campaign creation:

```json
{
  "name": "Updated Campaign",
  "due_date": "2027-01-15T00:00:00Z"
}
```

The existing campaign is updated and returned in the response envelope.

### Delete a campaign

`DELETE /campaigns/{id}`

Returns HTTP `204` with no response body.

## Campaign fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign_id` | integer | No | Generated primary key |
| `name` | string | Yes | Campaign name |
| `due_date` | datetime or `null` | No | Campaign due date |
| `created_at` | datetime | Automatic | UTC creation timestamp |

`due_date` accepts ISO 8601 datetime strings, including UTC values ending in
`Z`.

## Development notes

- `App/main.py` contains the FastAPI application, models, database setup, and
  route handlers.
- `Campaign` is a SQLModel table model.
- `CampaignCreate` is a Pydantic request model.
- `Response[T]` is a generic Pydantic response envelope.
- `SessionDep` provides a database session through FastAPI dependency injection.
- The application currently sets `root_path="/api/v1"` in `FastAPI(...)`.
  This is intended for deployments behind a proxy and is not a route prefix.
  In the installed FastAPI version it may produce a deprecation warning.

## Troubleshooting

### Server does not start

Make sure the virtual environment is active and dependencies are installed:

```powershell
python -m pip install -r requirements.txt
```

Run the command from the project root so `App/main.py` is found.

### Database errors

If the SQLite database is corrupted or you want to reset sample data, stop the
server and delete the `database.db` file from the directory where the server
was started. The application creates a new database and seed campaigns on the
next startup.

### Port 8000 is already in use

Stop the existing process or start FastAPI on another port:

```powershell
python -m fastapi dev App/main.py --port 8001
```

## License

No license has been added to this project yet.
