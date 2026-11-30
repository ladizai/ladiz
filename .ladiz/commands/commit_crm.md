---
description: "Create a fitting branch, commit with conventional message, and push changes"
argument-hint: "[optional-context]"
mode: code
---

1. Inspect the current branch, status, and changes to understand what is being worked on:

    ```bash
    # Check current branch and changed files
    git branch --show-current
    git status --short

    # View the diff of all changes (staged and unstaged)
    git diff HEAD
    ```

2. Create a new branch whose name matches the work in the diff:

    - Use format: `type/short-kebab-case-description`
    - Types: `feat`, `fix`, `refactor`, `style`, `docs`, `test`, `chore`
    - Examples:
        - `feat/chat-file-attachments`
        - `fix/webview-lint-warnings`
        - `style/chat-action-buttons`
        - `refactor/task-error-handling`

    ```bash
    git checkout -b type/short-kebab-case-description
    ```

3. Based on the diff output, formulate a commit message following conventional commit format:

    - **feat**: New feature or functionality
    - **fix**: Bug fix
    - **refactor**: Code restructuring without behavior change
    - **docs**: Documentation changes
    - **test**: Adding or updating tests
    - **chore**: Maintenance tasks, dependencies, configs
    - **style**: UI/formatting/styling changes without logic changes

    Format: `type(scope): brief description` (keep first line under 72 characters, imperative mood).

4. Stage all changes and commit:

    ```bash
    git add -A
    git commit -m "type(scope): brief description"
    ```

    **If pre-commit hooks fail:**

    - Review the error output (linter errors, type checking errors, etc.)
    - Fix the identified issues in the affected files
    - Re-stage the fixes: `git add -A`
    - Retry the commit: `git commit -m "type(scope): brief description"`

5. Push the new branch to the remote repository and set upstream:

    ```bash
    git push -u origin type/short-kebab-case-description
    ```

    **If pre-push hooks fail:**

    - Review the error output (test failures, type checking errors, etc.)
    - Fix the identified issues in the affected files
    - Stage and commit the fixes using step 4
    - Retry the push: `git push -u origin type/short-kebab-case-description`
