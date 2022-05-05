
***
# API-Routes
   This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged-in user can create a new task, and add it to a list without causing a page refresh/redirect.
  * ``` POST /api/list/:id ```
* A logged-in user can delete a task from a list without causing a page refresh/redirect.
  * ``` DELETE /api/list/:id/task/:id ```
* A logged-in user can edit any task field without causing a page refresh/redirect.
  * ``` PUT /api/list/:id/task/:id ```

## Lists
* A logged-in user can delete a list without causing a page refresh/redirect.
  * ``` DELETE /api/list/:id ```
* A logged-in user can rename a list without causing a page refresh/redirect.
  * ``` PUT /api/list/:id ```




