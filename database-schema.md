# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique | 
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `about_me`.       | string    | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ future ~~~ server names, profile theme
  
## `servers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `owner_id`           | bigint    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`
  
## `server_subscriptions`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | bigint    | not null, primary key                  |
| `user_id`         | bigint    | not null, indexed, unique, foreign key |
| `server_id`       | bigint    | not null, indexed, unique, foreign key |             
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ `user_id` references `users`  
+ `server_id` references `servers`
+ index on `[:user_id, :server_id], unique: true`

## `channels`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | bigint    | not null, primary key                  |
| `name`            | string    | not null
| `server_id`       | bigint    | not null, indexed, unique, foreign key |             
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |
 
+ `server_id` references `servers`

## `messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | string    | not null                       |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `messageable_type`| string    | not null                       |  
| `messageable_id`  | bigint    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `[:messageable_type, :messageable_id]`

## `plays`
| column name       | data type | details               |
|:------------------|:---------:|:----------------------|
| `id`              | integer   | not null, primary key |
| `user_id`         | integer   | not null, foreign key |
| `video_id`        | integer   | not null, foreign key |             
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

+ `user_id` references `users`  
+ `video_id` references `videos`
  
## `upvotes`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `user_id`         | integer   | not null, indexed, unique, foreign key |
| `comment_id`      | integer   | not null, indexed, unique, foreign key |             
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ `user_id` references `users`  
+ `comment_id` references `comments`
+ index on `[:comment_id, :user_id], unique: true`

## `downvotes`
| column name       | data type | details                                |
|:------------------|:---------:|:---------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `user_id`         | integer   | not null, indexed, unique, foreign key |
| `comment_id`      | integer   | not null, indexed, unique, foreign key |             
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ `user_id` references `users`  
+ `comment_id` references `comments`
+ index on `[:comment_id, :user_id], unique: true`
