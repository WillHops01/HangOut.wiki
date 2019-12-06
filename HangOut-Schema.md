Users Table

Username	string		not null
Email		string		not null
Password_digest	string		not null	
Session token		string
Location?? (users have a location so that site can suggest groups on Home)


Members Table

many to many, joins groups to users?
User_id
Group Id


Groups Table			

Group Name		string
Group Description	text
Location		string
group activities	array?


Events Table

Event name		string
Event description	text
event date		date?
Group id		integer


Respondants Table (many to many joins events to attending users?)
Event_id
User_id

USERS:

| Column Name     	| Type    	| Details                   	|
|-----------------	|---------	|---------------------------	|
| id              	| integer 	| not null, primary key     	|
| username        	| string  	| not null, indexed, unique 	|
| password_digest 	| string  	| not null                  	|
| session_token   	| string  	| not null, indexed         	|

GROUPS:

| Column Name 	| Type    	| Details                   	|
|-------------	|---------	|---------------------------	|
| id          	| integer 	| not null, primary key     	|
| name        	| string  	| not null, indexed, unique 	|
| description 	| text    	| not null                  	|
| activities  	| array   	| array: true, default: []  	|

