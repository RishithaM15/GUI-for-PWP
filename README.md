# GUI for PWP

A desktop app built with Python and Tkinter that puts a login system in front of a four-panel control dashboard. Users create an account, sign in, and land on a personalized dashboard laid out for a log, directional controls, and a video feed.

## Features

- **Account creation.** New users enter a first name, last name, username, and password. The app checks that the username isn't already taken and assigns each account a unique random 6-digit ID.
- **Login.** Credentials are checked against a local SQLite database, with a pop-up message if they don't match an existing account. Password fields are masked as you type.
- **Dashboard.** After signing in, the user sees a window titled with their first name and split into four panels:
  - **Log** for status messages
  - **Directional controls** (↑ ← → ↓)
  - **Video feed**
  - An open panel reserved for a future feature

The dashboard panels are currently layout placeholders, ready to be wired up to real controls and a camera stream.

## How it works

```
main.py ──► login.py ──► gui.py
               │
               └──► createaccount.py ──► database.db (SQLite)
```

| File | What it does |
|---|---|
| `main.py` | Entry point; opens the login screen |
| `login.py` | Login window and credential check |
| `createaccount.py` | Account-creation window; creates the `database` table on first run |
| `gui.py` | Builds the four-panel dashboard after a successful login |
| `database.db` | SQLite database storing accounts (`id, fn, ln, username, password`) |

## Running it

Requires Python 3.10. Tkinter and SQLite come with the standard library, so there's nothing extra to install.

```bash
python main.py
```

It was originally built on Replit, so you can also open it there and press **Run**.

## Tools

Python, Tkinter, SQLite

## Related projects

- [GUI_IO](https://github.com/RishithaM15/GUI_IO): the expanded version, with working drive controls, an activity log, and live lane and sign detection
