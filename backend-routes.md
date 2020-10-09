# Backend Routes

## HTML
* `GET /` `StaticPagesController#root` - landing page

## API Endpoints
### `users`
* `POST /api/users` - signup
* `GET /api/users/:user_id` - show user profile
* `GET /api/workspaces/:workspace_id/users` - index list of users that match a workspace
  * _nested under_ `workspaces`
***

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

***

### `workspaces`
* `POST /api/workspaces` - create new workspace
* `PATCH /api/workspaces/:id` - update workspace details
* `DELETE /api/workspaces/:id` - destroy workspace

***

### `projects`
* `GET /api/projects/:id` - show specific project
* `POST /api/projects` - create new project
* `PATCH /api/projects/:id` - update project details
* `DELETE /api/projects/:id` - destroy project
* `GET /api/workspaces/:workspace_id/projects` - index list of projects that match a workspace
  * _nested under_ `workspaces`

***

### `tasks`
* `GET /api/tasks/:task_id` - show specific task
* `POST /api/tasks` - create new task
* `PATCH /api/tasks/:id` - update task details
* `DELETE /api/tasks/:id` - destroy task
* `GET /api/users/:user_id/tasks` - index list of user's assigned tasks
  * _nested under_ `users`
* `GET /api/projects/:project_id/tasks` - index list of tasks that match a project
  * _nested under_ `projects`