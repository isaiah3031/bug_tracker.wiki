### HTML
* `GET /` `StaticPagesController#root`

### `users`
* `POST /api/users` sign up

### `session`
* `GET /api/session` - log in
* `POST /api/session` - log out

### `projects`
* `GET /api/projects` - returns all projects
* `POST /api/projects/new` - create a new project

### `stories`
* `GET /api/projects/:project_id/stories` returns relevant stories (filtered by data/params)
* `POST /api/projects/:project_id/stories/new` - creates a new story for the specified project

### `comments`
* `GET /api/projects/:project_id/stories/:story_id/comments` - returns relevant comments (filtered by data/params)
* `POST /api/projects/:project_id/stories/:story_id/comments/new` - create a new comment