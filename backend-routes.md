# Backend Routes

## HTML
* `GET /` `StaticPagesController#root` - landing page

## API Endpoints
### `users`
* `POST /api/users` - signup
* `GET /api/users/:user_id` - show user profile (has user's assigned tasks info)
***

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

***

### `workspaces`
* `GET /api/workspaces/:workspace_id` - show workspace (also contains user and project info)
* `POST /api/workspaces` - create new workspace
* `PATCH /api/workspaces/:id` - update workspace details
* `DELETE /api/workspaces/:id` - destroy workspace

***

### `projects`
* `GET /api/projects/:id` - show specific project (includes projects tasks info)
* `POST /api/projects` - create new project
* `PATCH /api/projects/:id` - update project details
* `DELETE /api/projects/:id` - destroy project
* `GET /api/workspaces/:workspace_id/projects` - index list of projects that match a workspace
  * _nested under_ `workspaces`

***

### `tasks`
* `POST /api/tasks` - create new task
* `PATCH /api/tasks/:id` - update task details
* `DELETE /api/tasks/:id` - destroy task

note: there is no individual `tasks` `GET` route since task info will be pulled in other routes.
