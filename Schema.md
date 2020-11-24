`users`
|  column name  | data type | details |
|---------------|-----------|---------|
|id             | integer    | not null, primary key|
|username       | string     | not null, indexed, unique|
|password_digest| string     | not null|
|session_token  | string     | not null, indexed, unique|
* index on `username, unique: true`
* index on `session_token, unique: true`

`Projects`
| column name | data type | details |
|-------------|-----------|---------|
| title       | string    | not null| 

`Stories`
| column name | data type | details                            |
|-------------|-----------|------------------------------------|
|title        | string    | not null                           |
|description  | string    | not null                           |
|type         | string    | [bug, feature]                     |
|iteration    | string    | [current, backlog, icebox]         |
|complexity   | integer   | [-1..3] (-1 represents unestimated)|
|status       | string    | [nil, in_progress, finished]       |
|project_id   | integer   | not null, foreign key              |
* `project_id` references projects

`Comments`
| column name | data type | details              |
|-------------|-----------|----------------------|
|story_id     | integer   | not null, foreign_key|
|text         | string    | not null             |
|is_reject    | boolean   | not null             |
`story_id` references stories