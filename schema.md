# PostgreSQL Database Schema

## `users`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `username`        	| string        	| not null, indexed, unique 	|
| `email`           	| string        	| not null, indexed, unique 	|
| `password_digest` 	| string        	| not null                  	|
| `session_token`   	| string        	| not null, indexed, unique 	|
| `workspace_id`     	| integer        	| indexed, foreign key		|
| `created_at`      	| datetime      	| not null                  	|
| `updated_at`      	| datetime      	| not null                  	|
* `workspace_id` references `workspaces`
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `workspace_id`

## `workspaces`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `name`            	| string        	| not null                  	|
| `description`     	| text          	|                           	|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|

## `projects`
| **column name** 	| **data type** 	| **details**               	|
|-----------------	|---------------	|---------------------------	|
| `id`            	| integer       	| not null, primary key     	|
| `name`          	| string        	| not null, indexed		|
| `description`   	| text          	|                           	|
| `workspace_id`       	| integer       	| not null, indexed, foreign key|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* `workspace_id` references `workspaces`
* index on `[name, workspace_id]`, unique: true

## `tasks`
| **column name** 	| **data type** 	| **details**           	|
|-----------------	|---------------	|-----------------------	|
| `id`            	| integer       	| not null, primary key 	|
| `name`          	| string        	| not null              	|
| `description`   	| text          	|                       	|
| `project_id`    	| integer       	| not null, indexed, foreign key|
| `due_date`      	| datetime       	| not null              	|
| `priority`      	| string        	|                       	|
| `status`        	| string        	|                       	|
| `update`        	| text          	|                       	|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* `project_id` references `projects`

## `assignments`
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
* `project` references `projects`
* index on `[user_id, project_id]`, unique: true