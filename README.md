# Flask SQLAlchemy Relationships Lab

A Flask JSON API for an event program. It models events, sessions, speakers, and
speaker bios with SQLAlchemy relationships, and includes a seed script and
automated tests.

## Features

- One-to-many: an event owns its sessions; deleting an event deletes its sessions.
- One-to-one: a speaker has at most one bio; deleting a speaker deletes its bio.
- Many-to-many: sessions and speakers are connected through `session_speakers`.
- JSON endpoints for listing events and speakers and retrieving related records.

## Data model

![Entity-Relationship Diagram](assets/erd.png)

| Relationship | Mapping |
| --- | --- |
| Event → Session | One-to-many |
| Speaker → Bio | One-to-one |
| Session ↔ Speaker | Many-to-many through `session_speakers` |

## API

All routes return JSON.

| Method and route | Response |
| --- | --- |
| `GET /events` | Events with `id`, `name`, and `location` |
| `GET /events/<id>/sessions` | Sessions with `id`, `title`, and ISO-formatted `start_time` |
| `GET /speakers` | Speakers with `id` and `name` |
| `GET /speakers/<id>` | Speaker details and `bio_text` |
| `GET /sessions/<id>/speakers` | Speakers for a session, including `bio_text` |

Missing event, speaker, or session records return a JSON `404` error. A speaker
without a bio uses `"No bio available"` for `bio_text`.

Example `GET /events` response:

```json
[
  {
    "id": 1,
    "name": "Tech Future Conference",
    "location": "New York"
  }
]
```

### Example response screenshot

The screenshot shows the seeded events returned by `GET /events`.

![GET /events JSON response](assets/events-api.png)

## Setup and run

The Pipfile targets Python 3.8.

```bash
pipenv install
pipenv shell
cd server
export FLASK_APP=app.py
export FLASK_RUN_PORT=5555
flask db upgrade head
python seed.py
flask run
```

The API is available at `http://127.0.0.1:5555`. The SQLite database is
created under `server/instance/` and is ignored by Git.

## Tests

From the `server/` directory, run:

```bash
pytest
```

The test suites cover model relationships, cascade behavior, and API responses.

## Documentation

- [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/)
- [SQLAlchemy ORM](https://docs.sqlalchemy.org/en/14/orm/)
