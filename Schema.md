# Schema

## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| lat             | float     | not null                  |
| lng             | float     | not null                  |
| created_at      | datetime  | not null                  |
| update_at       | datetime  | not null                  |

* Maybe location?
* Maybe separate table for sessions tokens to allow multiple logins. 

## Groups

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| owner_id    | integer   | not null, indexed     |
| name        | string    | not null              |
| description | text      | not null              |
| lat         | float     | not null              |
| lng         | float     | not null              |
| private     | boolean   | not null, default: false |
| created_at  | datetime  | not null              |
| update_at   | datetime  | not null              |

* Groups will have users through a joins table
* Groups may have photos

## Events

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| owner_id    | integer   | not null, indexed     |
| group_id    | integer   | not null, indexed     |
| name        | string    | not null              |
| description | text      | not null              |
| location    | string    | not null              |
| start_time  | datetime  | not null              |
| end_time    | datetime  | not null              |
| lat         | float     | not null              |
| lng         | float     | not null              |
| created_at  | datetime  | not null              |
| update_at   | datetime  | not null              |

* Events will have RSVPs through a joins table with users

## Messages

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| sender_id   | integer   | not null, indexed     |
| chat_id     | integer   | not null, indexed     |
| text        | text      | not null              |
| created_at  | datetime  | not null              |
| update_at   | datetime  | not null              |

* Maybe add group or event id
