# PostgreSQL Database Schema

## `users`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `username`        	| string        	| not null, indexed, unique 	|
| `email`           	| string        	| not null, indexed, unique 	|
| `password_digest` 	| string        	| not null                  	|
| `session_token`   	| string        	| not null, indexed, unique 	|
| `created_at`      	| datetime      	| not null                  	|
| `updated_at`      	| datetime      	| not null                  	|
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `teams`
| **column name**   	| **data type** 	| **details**               	|
|-------------------	|---------------	|---------------------------	|
| `id`              	| integer       	| not null, primary key     	|
| `name`            	| string        	| not null                  	|
| `description`     	| string        	|                           	|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|

## `projects`
| **column name** 	| **data type** 	| **details**               	|
|-----------------	|---------------	|---------------------------	|
| `id`            	| integer       	| not null, primary key     	|
| `name`          	| string        	| not null, indexed, unique 	|
| `description`   	| string        	|                           	|
| `team_id`       	| integer       	| not null                  	|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
* index on [`name`, `team_id`], unique: true

## `tasks`
| **column name** 	| **data type** 	| **details**           	|
|-----------------	|---------------	|-----------------------	|
| `id`            	| integer       	| not null, primary key 	|
| `name`          	| string        	| not null              	|
| `description`   	| text          	|                       	|
| `project_id`    	| integer       	| not null              	|
| `due_date`      	| integer       	| not null              	|
| `priority`      	| string        	|                       	|
| `status`        	| string        	|                       	|
| `update`        	| text          	|                       	|
| `created_at`    	| datetime      	| not null              	|
| `updated_at`    	| datetime      	| not null              	|
