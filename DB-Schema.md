## `users`

| column name  | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key|
| username|string|not null, indexed,unique|
| email |string|not null, indexed,unique|
| cover_photo_url |string|not null|
|password_digest |string|not null|
|session_token|string|not null, indexed, unique|

## `songs`

| column name  | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key|
| title|string|not null, indexed,unique|
| user_id |integer|not null, indexed, foreign key|
| song_url |string|not null|

## `comments`

| column name  | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key|
| body|string|not null, indexed,unique|
| user_id |integer|not null, indexed, foreign key|
| song_id|integer|not null, indexed, foreign key|

## `likes`

| column name  | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key|
| user_id |integer|not null, indexed, foreign key|
| song_id|integer|not null, indexed, foreign key|
