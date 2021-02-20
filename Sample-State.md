`Sample State`
```
{
  entities: {
    projects: {
      1: {
        title: 'todo list',
	id: 1
      }
    },
    stories: {
      1: {
        title: "As a user I want to see the logout button at all times",
	description: "Users should always have the option to log out",
        type: 'feature',
        iteration: 'current',
        complexity: 1,
        status: 'in_progress',
	project_id: 1
      },
      2: {
        title: "New stories are not commited to the database",
	description: "There is a problem in the StoryFormContainer",
        type: 'bug',
        iteration: 'current',
        complexity: 2,
        status: 'in_progress',
	project_id: 1
      }
    },
  },
  ui: {

  },
  errors: {
    login: ["Incorrect username/password combination"],
    reject: ["Must include a comment"],
    story: ["Must include a title, description, and project id"]
  }
}`