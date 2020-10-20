# PostgreSQL Database Schema

## `users`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `username`        	| string        	| not null, indexed, unique 	|
| `email`           	| string        	| indexed, unique       	|
| `password_digest` 	| string        	| not null                  	|
| `session_token`   	| string        	| not null, indexed, unique 	|
| `created_at`      	| datetime      	| not null                  	|
| `updated_at`      	| datetime      	| not null                  	|
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `workspaces`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `name`            	| string        	| not null                  	|
| `description`     	| text          	|                           	|
| `creator_id`     	| integer          	| not null, indexed, foreign key|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* `creator_id` references `users`
* index on `[creator_id, name]`, unique: true

## `projects`
| **column name** 	| **data type** 	| **details**               	|
|-----------------	|---------------	|---------------------------	|
| `id`            	| integer       	| not null, primary key     	|
| `name`          	| string        	| not null, indexed		|
| `description`   	| text          	|                           	|
| `workspace_id`       	| integer       	| not null, indexed, foreign key|
| `creator_id`       	| integer       	| not null, indexed, foreign key|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* `workspace_id` references `workspaces`
* `creator_id` references `users`
* index on `[workspace_id, name]`, unique: true

## `tasks`
| **column name** 	| **data type** 	| **details**           	|
|-----------------	|---------------	|-----------------------	|
| `id`            	| integer       	| not null, primary key 	|
| `name`          	| string        	| not null              	|
| `description`   	| text          	|                       	|
| `due_date`      	| datetime       	|               	|
| `priority`      	| string        	|                       	|
| `status`        	| string        	|                       	|
| `update`        	| text          	|                       	|
| `project_id`    	| integer       	| not null, indexed, foreign key|
| `creator_id`    	| integer       	| not null, indexed, foreign key|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* `project_id` references `projects`
* `creator_id` references `users`
* index on `project_id` and on `creator_id`

## `users_tasks`
| **column name** 	| **data type** 	| **details**                    	|
|-----------------	|---------------	|--------------------------------	|
| `id`            	| integer       	| not null, primary key          	|
| `user_id`       	| integer       	| not null, indexed, foreign key 	|
| `task_id`       	| integer       	| not null, indexed, foreign key 	|
* join/linking table between `users` (0+) and assigned (0+) `tasks`
* `user_id` references `users`
* `task_id` references `tasks`
* index on `[user_id, task_id]`, unique: true

## `users_projects`
| **column name** 	| **data type** 	| **details**                    	|
|-----------------	|---------------	|--------------------------------	|
| `id`            	| integer       	| not null, primary key          	|
| `user_id`       	| integer       	| not null, indexed, foreign key 	|
| `project_id`       	| integer       	| not null, indexed, foreign key 	|
* join/linking table between `users` (0+) and assigned (0+) `projects`
* `user_id` references `users`
* `project_id` references `projects`
* index on `[user_id, project_id]`, unique: true

## `users_workspaces`
| **column name** 	| **data type** 	| **details**                    	|
|-----------------	|---------------	|--------------------------------	|
| `id`            	| integer       	| not null, primary key          	|
| `user_id`       	| integer       	| not null, indexed, foreign key 	|
| `workspace_id`       	| integer       	| not null, indexed, foreign key 	|
* join/linking table between `users` (0+) and their (0+) `workspaces`
* `user_id` references `users`
* `workspace_id` references `workspaces`
* index on `[user_id, workspace_id]`, unique: true