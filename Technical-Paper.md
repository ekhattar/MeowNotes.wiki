# MeowNotes by Elias Khattar

MeowNotes is a simple note-taking app for cat lovers.

## Architecture

The source code for MeowNotes is found in the `meownotes/` folder.

### Overview

![MeowNotes app](https://github.com/ekhattar/MeowNotes/blob/master/documentation/diagrams/meownotes-app.png)
**Figure 1: MeowNotes app structure**

The MeowNotes Flask app is created in `meownotes/__init__.py` based on the blueprint defined in `meownotes/pawprint.py`.

### Backend

The blueprint makes use of all the backend logic in `meownotes/dbquery.py` as well as some utils from `meownotes/utils.py`.

The backend queries the SQLite database `meownotes.db` using SQL queries that are prepared from predefined templates (e.g., `INSERT INTO TABLE (COLS) VALUES (VALS)`) given inputs using the function `prepare_query()` in `meownotes/dbquery.py`.

For conditional SQL `SELECT`, `INSERT`, and `DELETE`, the function supports multiple match types:

- **exact matches** (e.g., `... WHERE col='val'`)
- **partial matches** (e.g., `... WHERE col LIKE '%val'`)
- **multiple column matches** (e.g., `...WHERE 'val' in (col, col2)`)

Multiple conditions can also be specified in order to form more precise queries, e.g., `WHERE ... AND ...`.

For MeowNotes, there are two main objects of interest: `users` and `notes` (each have a db table).
In `dbquery.py`, the raw database results are parsed with `parse_user()` and `parse_note()` to return dicts of the respective formats using the database columns:

```python
user = {
    "uid": db_result[0],
    "username": db_result[1],
    "password": db_result[2]
}

note = {
    "note_id": db_note[0],
    "uid": db_note[1],
    "date_created": db_note[2],
    "ui_date": dateutil.parser.parse(db_note[2]).strftime('%b %d, %H:%m'),
    "title": db_note[3],
    "tags": db_note[4].split(","),
    "content": db_note[5],
}
```

These are then used in `pawprint.py` when processing database call results.

### Frontend

Based on the routes defined in the blueprint with the decorators `@MEOW_BP.route("/...")`, MeowNotes returns either one of the frontend templates under the `templates/...` folder or redirects to a different route based on the logic defined.

The templates are all based on the parent template `templates/meownotes.html` and inherit its content.
The parent template contains the simple menu navigation and static imports for the content in `meownotes/static/css` and `meownotes/static/js`.
There are a total of 6 child templates for MeowNotes that represent the distinct views/features of the app.

Screenshots of the different MeowNotes views possible are shown in the [readme screenshots section](https://github.com/ekhattar/MeowNotes#screenshots).

### Routing

There are 12 routes defined in the `pawprint` blueprint, along with the default Flask route for static content `/static`.
Below, the routes are shown indicating which ones also accept `POST` requests with data (and not just the default `GET`).
What happens after browser navigation to each route is described in more detail in the [readme routes section](https://github.com/ekhattar/MeowNotes#routes) as well as in comments directly in the code.

![Routes](https://github.com/ekhattar/MeowNotes/blob/master/documentation/flask-routes.png)
**Figure 2: Flask routes**

What is special in MeowNotes is that the login functionality is combined with the sign up.
This means that for a new user, they simply must enter a username and password that is not used in the landing page form.

- if the username **exists** and the password is **does not match** the one stored, the user is returned to the landing page where they see an error message below the form
- if the username **exists** and the password is **correct**, they then login to see the MeowNotes dashboard
- if the username **does not yet exist**, then a new account is created for the user and the hashed password is stored in the `users` table for that user

Note that the raw password is never stored in the database, instead `check_password_hash()` and `generate_password_hash` from Werkzeug are used to compare and store the passwords.

This combined sign up and login was an intentional decision to simplify the app.

## Complete landscape

To setup and install MeowNotes, the utility `make` can be used for the tasks defined in the `Makefile`.
These include tasks to:

- create the virtualenv and install dependencies (`flask`, `python-dateutil`, `uwsgi`, `pylint`, `pytest`)
- (re)create the SQLite database (deletes data and recreates tables based on the schema `meownotes/meownotes-schema.sql`)
- test using `pytest`
  - I decided to implement some basic smoke tests in order to have an easy indicator when I broke something
- lint using `pylint` with the config from the `.pylintrc` file
  - I used static code checking to help catch syntax errors and ensure better code quality
- run MeowNotes in 3 modes (debug on port 5000, prod with Werkzeug on port 8000, and prod with uWSGI on port 8000 - see [readme](https://github.com/ekhattar/MeowNotes/blob/master/README.md#start-meownotes-locally))
  - the debug mode shows additional output and live reload on change, thus making for easier development and debugging

MeowNotes can be run locally using either Flask's built-in server `Werkzeug` or the `uWSGI` server, whose entrypoint is in `wsgi.py`.

The `uWSGI` environment is the same as for the [MeowNotes app deployed and hosted from pythonanywhere](http://ekhattar.pythonanywhere.com/). This is why I decided to also have the uWSGI server option locally because anyways I needed to make the `wsgi.py` file and I could make sure it would run on pythonanywhere.

![Overview](https://github.com/ekhattar/MeowNotes/blob/master/documentation/diagrams/complete-diagram.png)
**Figure 3: Overview**

The entire landscape is shown above in the figure.
