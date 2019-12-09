USERS:

| Column Name         | Type     | Details                   |
|---------------------|----------|---------------------------|
| id                  | integer  | not null, primary key     |
| username            | string   | not null, indexed, unique |
| password_digest     | string   | not null                  |
| session_token       | string   | not null, indexed         |
| created_at          | datetime | not null                  |
| updated_at          | datetime | not null                  |
| long                | float    | not null                  |
| lat                 | float    | not null                  |
| email               | string   | not null, indexed         |
| favorite_activities | array    |                           |

associated to Events through Groups?


MEMBERS: (joins table for users and groups)

| Column Name | Type    | Details     |
|-------------|---------|-------------|
| user_id     | integer | foreign key |
| group_id    | integer | foreign key |
| id          | integer | primary key |

GROUPS:

| Column Name | Type     | Details                   |
|-------------|----------|---------------------------|
| id          | integer  | not null, primary key     |
| name        | string   | not null, indexed, unique |
| description | text     | not null                  |
| activities  | array    | array: true, default: []  |
| created_at  | datetime | not null                  |
| updated_at  | datetime | not null                  |
| creator_id  | integer  | foreign_key,not null      |
| long        | float    | not null                  |
| lat         | float    | not null                  |

EVENTS:

| Column Name | Type     | Details               |
|-------------|----------|-----------------------|
| name        | string   | indexed, null: false  |
| description | text     | null: false           |
| date        | date     | indexed, null: false  |
| id          | integer  | primary key           |
| group_id    | integer  | foreign key, not null |
| creator_id  | integer  | foreign key, not null |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
| long        | float    | not null              |
| lat         | float    | not null              |

SUGGESTED_EVENTS: (joins USERS to EVENTS based on location/interest)

| Column Name | Type    | Details     |
|-------------|---------|-------------|
| user_id     | integer | foreign key |
| event_id    | integer | foreign key |
| id          | integer | primary key |