Welcome to the pithypersimmon wiki!

# EndPoints Overview

| Method        | Endpoint      | Description  |
| ------------- |:-------------:| ------------:|
| `POST` | /api/users/signedin | test |
| `GET` | /api/users/signedin | test |
| `GET` | /api/events | Returns all events in the database |
| `POST` | /api/events | All information is passed in via the inputs with the exception of username which should be the session.name |
| `GET` | /api/events/:id | Get an event based on its unique object id field that mongoDB provides by default |
| `GET` | /api/events/attending/:username | Return all events that a particular user is attending. Username must be passed in as the last part of the URL path. Username is obtained from accessing session.name. |
| `GET` | /api/events/hosting/:username | Return all events that a particular user is hosting. Username must be passed in as the last part of the URL path. Username is obtained from accessing session.name. |



