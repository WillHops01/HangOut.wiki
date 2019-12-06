USERS:

| Column Name     	| Type    	| Details                   	|
|-----------------	|---------	|---------------------------	|
| id              	| integer 	| not null, primary key     	|
| username        	| string  	| not null, indexed, unique 	|
| password_digest 	| string  	| not null                  	|
| session_token   	| string  	| not null, indexed         	|

associated to Events through Groups?


MEMBERS: (joins table for users and groups)

| Column Name 	| Type    	| Details     	|
|-------------	|---------	|-------------	|
| user_id     	| integer 	| foreign key 	|
| group_id    	| integer 	| foreign key 	|

GROUPS:

| Column Name 	| Type    	| Details                   	|
|-------------	|---------	|---------------------------	|
| id          	| integer 	| not null, primary key     	|
| name        	| string  	| not null, indexed, unique 	|
| description 	| text    	| not null                  	|
| activities  	| array   	| array: true, default: []  	|

EVENTS:

| Column Name 	| Type    	| Details               	|
|-------------	|---------	|-----------------------	|
| name        	| string  	| indexed, null: false  	|
| description 	| text    	| null: false           	|
| date        	| date    	| indexed, null: false  	|
| id          	| integer 	| primary key           	|
| group_id    	| integer 	| foreign key           	|