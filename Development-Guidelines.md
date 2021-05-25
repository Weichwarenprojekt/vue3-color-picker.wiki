### Tools & Technologies
* NestJS
* Vue3
* NodeJS 14.16.0 LTS
* JetBrains Webstorm / VS Code

### Git-Workflow
The main branch only holds working versions of the project. When implementing a new feature you start with a feature branch based on the main branch.

The name of the feature branch will be `feature/name-of-the-issue-in-kebab-case`. If you work on an issue named "New Feature", the name of the branch would look like that: `feature/new-feature`. If the issue is finished, your feature branch will be merged into the main branch.

### Commit Style

```
type(scope): message - #<issue_number>

body
```
* types: feat, fix, style, refactor, ... (the types are documented [here](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type))
* scope: server or client
* message: a short description of the changes
* id-block: necessary for features but optional for fixes, refactors, etc.
* body: an optional longer description

### Code Style
The code style for our typescript code strictly follows the rules defined by the npm module prettier.