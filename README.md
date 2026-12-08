# Coffee Rating

A full-stack coffee voting web application built with Flask and SQLite where every click atomically increments the vote count in the database, keeps votes across restarts, sorts coffees by popularity, and highlights the current leader.

![Screenshot](screenshot.png)

## Built with
Python, Flask, SQLite, HTML, CSS, JavaScript (`fetch`)

## Run it on your computer
Requirements: Python 3.10 or newer.

Windows (PowerShell):
```powershell
cd starter
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

macOS / Linux:
```bash
cd starter
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open http://127.0.0.1:5000 in your browser.

## API
| Method | Path | What it does |
|---|---|---|
| GET | `/items` | All coffees (`id`, `name`, `votes`) sorted highest votes first |
| POST | `/items/<id>/vote` | Atomically add one vote and return the updated item; `404` if the id does not exist |

## How I tested it
Start the server, then run `python check_votes.py` in another terminal, restart the server, and run `python check_votes.py --after-restart`:

```text
PASS  GET /items answers 200 with a list
PASS  there are 4 to 6 items
PASS  every item has id, name and votes
PASS  POST /items/<id>/vote answers 200
PASS  the vote reply holds the saved count
...sending 100 votes at the same moment
PASS  all 100 fast votes were answered with 200
PASS  all 100 fast votes were counted
PASS  voting for an item that does not exist answers 404

7 passed, 0 failed
```

After restarting the server:
```text
PASS  GET /items answers 200 with a list
PASS  the votes are the same after the restart

2 passed, 0 failed
```

## Project structure
```text
starter/
  app.py            Flask server, SQLite setup, and API routes
  schema.sql        SQLite table definition and initial coffee items
  requirements.txt  Python dependencies (Flask)
  static/           index.html, app.js, style.css, and icons/
check_votes.py      Concurrency, 404, and restart persistence test script
coffees.json        Coffee descriptions and icon paths
screenshot.png      Application screenshot
```

## What I learned
- Performing `UPDATE items SET votes = votes + 1 WHERE id = ?` in a single SQL statement prevents lost updates when many vote requests arrive concurrently.
- Checking `cursor.rowcount == 0` reliably detects nonexistent item IDs so the API can return HTTP `404`.
- Updating UI state directly from the server's JSON response ensures the page always reflects the persisted database count.

## Credits
- Coffee cup SVG icons in `starter/static/icons/` and starter template provided by VirtualWorks Full Stack Development Internship (Task 3).
