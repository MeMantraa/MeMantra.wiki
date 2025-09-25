# Naming Conventions

## Branch Names Convention
Use the following patterns for clarity and traceability. Each branch should link to a GitHub issue.
```
<type>-[issue#]-[description]
```

- **Feature / Story**  
Example: `story-45-implement-mantra-category-tags`

- **Bug Fix**  
Example: `bug-83-fix-mantra-text-container-overflow`

- **Testing**  
Example: `testing-13-create-unit-tests-for-user-profile`

- **Refactoring**  
Example: `refactor-67-reduce-algorithm-code-complexity`

- **DevOps / Infrastructure**  
Example: `devops-23-add-step-set-environment-variable`


***


## [Commit Message Conventions](https://www.conventionalcommits.org/en/v1.0.0/)

We follow a **Conventional Commits** style to keep history clean, consistent, and auto-linkable to GitHub issues.

### Format

- **type** → category of change (see list below)  
- **#issue** → GitHub issue number (links commit to project board)  
- **short description** → concise summary (max ~50 characters, imperative mood)
```
<type>(issue#)[optional scope]: <description>

[optional body]

```

### Types
- `feat` → new feature  
- `fix` → bug fix  
- `test` → adding or modifying tests  
- `refactor` → restructuring code without behaviour change  
- `devops` → CI/CD, infrastructure, or tooling changes  
- `docs` → documentation changes  
- `chore` → maintenance, configs, or cleanup  

### Examples
* `feat(#45): add mantra category tags`
* `fix(#83): resolve text overflow in mantra view`
* `test(#13): add unit tests for user profile`
* `refactor(#67): simplify recommendation algorithm`
* `devops(#23): add env variable setup step`
* `docs(#50): update README setup instructions`
* `chore(#5): update dependencies`

### Other resources
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
