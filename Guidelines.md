## Coding Guidelines (C#)
- Indentations should use 4 spaces, not tabs.
- There should be 1 empty line between every new block in a class, except for fields or single-line properties.
- No Model should ever reference a View.
- No View should ever reference a Model.
- Code behind a View should do nothing other than bind to a ViewModel.
- A method’s name should accurately describe what the method does.
- Methods should be documented in [the GitHub wiki](https://github.com/imfi-jz/SOPROJ11Q-Mobile/wiki).
- If your code needs commenting, if possible, try to clarify the code without comments.
- Rather than a `//TODO` comment, create a GitHub issue or a Taiga task.
- Mark fields with `const` or `readonly` where possible.
- Do not use `public` or `internal` class fields, use properties instead.
- Do not use `private` or `protected` properties, use class fields instead.
- A variable name should always describe its value. Aside from loop counters, ambiguous names such as `i` or `a` should be avoided. 
- Use `static` only for `const` values or to handle external functionality like HTTP requests.
- Bool variable names should always be confirming. Correct example: `something`, incorrect: `notSomething`.
- Prefer condition-level `return` statements over root-level `return` statements. 
- Avoid `return` statements not returning any value.
- Avoid `continue`.
- Do not leave `catch` blocks empty.
- A comma is always followed by a space.
- Operators are always surrounded by spaces.
- A code block is opened on the same line as its definition.
- A code block is ended on a separate line, unless it can end on its defining line.
- Lengthy conditions should jump to a new line, preceded by any accompanying operator.
- Horizontal scrolling through code should be avoided.
- Use the following order of contents within a class: 
1. `const` fields
1. Fields
1. Properties
1. Constructors
1. Bound methods (commands, events, etc.)
1. Methods

### Naming Conventions

- Class names use PascalCase.
- Interface names use PascalCase.
- Method names use PascalCase.
- Variable names use camelCase.
- Parameter names use camelCase.
- Field (class variable) names use camelCase.
- Property (class variable with {}) names use PascalCase.
- `const` variable names use SCREAMING_SNAKE_CASE.
- Enum names use PascalCase.
- Enum value names use SCREAMING_SNAKE_CASE.

## GitHub Guidelines

### Branching Rules
- For each userstory each user is allowed to make their own branch. The user branch should be directly based on dev and has the following format: `<UserstoryNr>_<User>`.
- Aside from user branches. Hotfix branches based on dev are also allowed.
- Main is updated once per sprint. (Every 2 weeks)

### Review Rules
- 4 reviews are required to merge from dev into main.
- 2 reviews are required from any branch into dev. (Excluding the code owner's review)
- Coding guideline violations is a valid reason for rejection.
- Debug code is a valid reason for rejection.
- Reviews should come with useful feedback. Not just criticism.
- Use the Code Highlight tool.
- Merge conflicts should be solved by the merge request's owner.
- Draft merge requests don't have to be reviewed. If it is a draft be sure to mark it with the `WIP` label.
- The merge request owner is responsible for the assigning reviewers.
- After a merge request has passed reviews, the bound userstory will be checked for completion using the DoD.

### Merge requests rules
- Merge requests should describe the changes it will make to the branch it is pushing to.
- Merge requests may not be passed if they are connected to an open issue.
- Code within a merge request should be successfully tested with unit tests.
- Merge requests to `master` should never contain debug code.
- Never include output files, for instance `.log`.

### Issue Rules
- Use the issues for bugs, glitches and thrown errors.
- An issue should include how to reproduce the issue.
- An issue should include the expected result and current result.
- If a pull request solves an issue, connect it to the issue.

## SCRUM Guidelines
- Userstories should be split up into tasks which could realistically be completed by one person.
- If you don't have a task assigned to you currently or just finished your last task ask for a new one.