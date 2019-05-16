# MeowNotes by Elias Khattar

MeowNotes is a simple note-taking app for cat lovers.

## Architecture

The source code for MeowNotes is found in the `meownotes/` folder.

![MeowNotes app](https://github.com/ekhattar/MeowNotes/blob/master/documentation/diagrams/meownotes-app.png)
**Figure 1: MeowNotes app structure**

The MeowNotes Flask app is created in `meownotes/__init__.py` based on the blueprint defined in `meownotes/pawprint.py`.
The blueprint makes use of all the backend logic in `meownotes/dbquery.py` as well as some utils from `meownotes/utils.py`.
The backend queries the SQLite database `meownotes.db`.

Based on the routes defined in the blueprint with the decorators `@MEOW_BP.route("/...")`, the app returns either one of the frontend templates under the `templates/...` folder or redirects to a different route based on the logic defined.

These templates are all based on the parent template `templates/meownotes.html` and inherit its content.
The parent template contains the simple menu navigation and static imports for the content in `meownotes/static/css` and `meownotes/static/js`.
There are a total of 6 child templates for MeowNotes that represent the distinct views/features of the app.

There are 12 routes defined in the `pawprint` blueprint.
![Routes](https://github.com/ekhattar/MeowNotes/blob/master/documentation/flask-routes.png)
**Figure 2: Flask routes**

![Overview](https://github.com/ekhattar/MeowNotes/blob/master/documentation/diagrams/complete-diagram.png)
**Figure 3: Overview**
