## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`name`| string | not null
`email | string | not null
`created at` | datetime | not null
`updated at` | datetime | not null

## `locations`
column name | data type | details
----------- | --------- | --------------
`created at` | datetime | not null
`updated at` | datetime | not null
`id ` | integer   | not null, primary key
`name` | string | not null

## `events`
column name | data type | details
----------- | --------- | --------------
`created at` | datetime | not null
`updated at` | datetime | not null
`id ` | integer   | not null, primary key
`user_id` | integer | not null
`location_id` | integer | not null
`name` | string | not null
`date` | datetime | not null
`occured` | boolean | default: false, not null
`open` | boolean | default: true, not null

## `rsvps`
column name | data type | details
----------- | --------- | --------------
`created at` | datetime | not null
`updated at` | datetime | not null
`event_id ` | integer   | not null, primary key
`user_id` | integer | not null



