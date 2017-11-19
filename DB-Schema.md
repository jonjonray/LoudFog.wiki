`<h1> users </h1>`

| column name  | data type           | details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key|
| username|string|not null, indexed,unique|
| email |string|not null, indexed,unique|
| cover_photo_url |string|not null|
|password_digest |string|not null|
|session_token|string|not null, indexed, unique|