# Postgres Database Schema


## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `fname`           |  string   | not null, indexed         |
| `lname`           |  string   | not null, indexed         |
| `email`           |  string   | not null, indexed, unique |
| `Profile Pic`     | string    | not null, default 'link'  |
| `Date of Birth`   | date      | not null                  |
| `weight`          | float     |                           |
| `sex`             | string    | not null                  |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


- index on `name` 
- need guidance `#unsure if username/name will have unique constraint.  Strava uses real names in place of usernames`
- need guidance `users will be called athletes, should be the column name vs (name) or (username), Should the whole users table be called athletes???? `
- need guidance `add default activity type to users table`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many activities, comments, props/kudos/likes, followers, users_they_follow`  
- potential `has_many equipment(shoes/skates/bikes), routes` 


## `activities`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `athlete_id` |  integer  | not null, indexed, foreign key |
| `type`       |  string   | not null, indexed?             |
| `title`      |  string   | not null, default: type / time of day |
| `desctiption`| string    |                                |
| `media`      |  string   | how do you store maps and data points |
| `start_time` | datetime  | not null                       |
| `end_time`   | datetime  | not null                       |
| `distance`   | float     |                                |
| `speed`      | float     |                                |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `athlete_id` references `users/athletes`
- index on `athlete_id`
- `belongs_to athlete`
- `has_many props, comments`
- `type included in [run, skate, bike, ebike, other] for now`

## `comments`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `author_id`  |  integer  | not null, indexed, foreign key |
| `activity_id`|  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `author_id` references `athletes`
- `activity_id` references `activities`
- index on `author_id`
- index on `:activity_id` 
- `belongs_to author`
- `belongs_to activity`

## `Props/kudos/likes?`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `liker_id`   |  integer  | not null, indexed, foreign key |
| `activity_id`|  integer  | not null, indexed, foreign key |
| `comment_id` |  integer  | indexed, foreign key           |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `liker_id` references `athletes`
- `activity_id` references `activities`
- `activity_id` references `comments`
- index on `author_id`
- index on `activity_id` 
- index on `comment_id` if on a comment 
- `index on [:comment_id/activity_id, :user_id], unique: true`
- `belongs_to athlete`
- `belongs_to activity`

## `follows`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `follower_id`|  integer  | not null, indexed, foreign key |
| `following_id`|  integer  | not null, indexed, foreign key |
| `comment_id` |  integer  | indexed, foreign key           |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

`belongs_to follower/athlete`
`has_many following_id`

- index on `[:follower_id :following_id], unique: true`



