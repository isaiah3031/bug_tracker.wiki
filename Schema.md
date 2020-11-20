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

`Comments`
| column name | data type | details              |
|-------------|-----------|----------------------|
|story_id     | integer   | not null, foreign_key|
|text         | string    | not null             |
|is_reject    | boolean   | not null             |