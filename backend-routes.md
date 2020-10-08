# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - (create) new user - signup
* `GET /api/users/:user_id` - (show) user profile
* `GET /api/users/:user_id/tasks` - (index) list of user's assigned tasks
  * note: `tasks` has a nested route under `users`
### `session`
* `POST /api/session` - (create) new session - log in
* `DELETE /api/session` - (destroy) session - log out
### `workspaces`
* `POST /api/workspaces` - (create) new workspace
* `PATCH /api/workspaces/:id` - (update) workspace details
* `DELETE` /api/workspaces/:id` - (destroy) workspace
* `GET /api/workspaces/:workspace_id/users` - (index) list of users that match a workspace
* `GET /api/workspaces/:workspace_id/projects` - (index) list of projects that match a workspace
  * note: `users` and `projects` have nested routes under `workspaces`
### `projects`
* `GET /api/projects/:id` - (show) specific project
* `POST /api/projects` - (create) new project
* `PATCH /api/projects/:id` - (update) project details
* `DELETE /api/projects/:id` - (destroy) project
* `GET /api/projects/:project_id/tasks` - (index) list of tasks that match a project
  * note: `tasks` has a nested route under `projects`
### `tasks`
* `GET /api/tasks/:task_id` - (show) specific task
* `POST /api/tasks` - (create) new task
* `PATCH /api/tasks/:id` - (update) task details
* `DELETE /api/tasks/:id` - (destroy) task
