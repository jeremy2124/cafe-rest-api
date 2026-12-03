# Cafe REST API

A RESTful API built with **Flask** and **SQLAlchemy** that manages a database of cafes (Wi-Fi, sockets, seats, coffee price). It supports all four CRUD operations and returns JSON.

## Features

- `GET /random` – random cafe
- `GET /all` – all cafes, sorted by name
- `GET /search?loc=<location>` – search by location (404 if nothing is found)
- `POST /add` – add a new cafe (form data)
- `PATCH /update-price/<id>?new_price=` – update the coffee price
- `DELETE /report-closed/<id>?api-key=` – delete a cafe, protected by an API key

## Tech stack

Python, Flask, Flask-SQLAlchemy, SQLite, REST, JSON

## Setup

```bash
git clone <repo-url>
cd <repo-folder>
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your own values. The `.env` file is ignored by Git, so no keys or passwords end up on GitHub.

Run:

```bash
python main.py
# open http://127.0.0.1:5000
```

## Kurzbeschreibung (Deutsch)

REST-API mit Flask und SQLAlchemy für eine Café-Datenbank. Alle CRUD-Operationen (GET, POST, PATCH, DELETE) sind umgesetzt, das Löschen ist mit einem API-Key geschützt. Ich habe dabei gelernt, wie man eine API strukturiert und HTTP-Statuscodes richtig benutzt.

---

Built as part of the Udemy course *100 Days of Code: The Complete Python Pro Bootcamp*.
