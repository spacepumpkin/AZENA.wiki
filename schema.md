# PostgreSQL Database Schema

## `users`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `username`        	| string        	| not null, indexed, unique 	|
| `email`           	| string        	| not null, indexed, unique 	|
| `password_digest` 	| string        	| not null                  	|
| `session_token`   	| string        	| not null, indexed, unique 	|
| `team_id`     	| integer        	| indexed, foreign key		|
| `created_at`      	| datetime      	| not null                  	|
| `updated_at`      	| datetime      	| not null                  	|
* `team_id` references `teams`
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `team_id`

## `teams`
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
| `team_id`       	| integer       	| not null, indexed, foreign key|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* `team_id` references `teams`
* index on `[name, team_id]`, unique: true

## `tasks`
| **column name** 	| **data type** 	| **details**           	|
|-----------------	|---------------	|-----------------------	|
| `id`            	| integer       	| not null, primary key 	|
| `name`          	| string        	| not null              	|
| `description`   	| text          	|                       	|
| `project_id`    	| integer       	| not null, indexed, foreign key|
| `due_date`      	| integer       	| not null              	|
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
* join/linking table between `tasks` and assigned (0+) `users`
* `user_id` references `users`
* `task_id` references `tasks`
* index on `[task_id, user_id]`, unique: true