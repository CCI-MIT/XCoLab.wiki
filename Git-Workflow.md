# Branches

When developing, you should create a new branch from the `develop` branch (don't develop in `master`).

## Naming

* Use branch prefixes to specify what type of change you are working on, e.g. `bugfix/`, `feature/`, or `refactoring/`.
* If working on a Jira issues, make sure you use the issue code in the branch, e.g. COLAB-1234.
* Use a short description of what you are doing in the branch name

Examples:
* `feature/COLAB-2200-view-only-role`
* `bugfix/COLAB-2202-roles-displayed-incorrectly`

## Staying up to date

If you're working on your branch for longer, you might want to pull in recent changes from `develop`. You should try to do this by rebasing rather than merging if possible, to keep the commit history clean.

# Committing

## What should go in a commit

Make sure you don't pack too many things in one commit. If possible, you should only ever pack code changes for a single issue in a commit. If there are severally logically distinct changes, consider splitting them into distinct commits even if they are part of the same issue. If there are lots of larger code changes (refactoring, style changes) make sure you split these from functional changes, as they might otherwise be drowned out.

## Commit messages

In your commits, make sure you include a short summary of the changes in the first line. If you are working on a JIRA issue, you should include the issue code in the beginning of the commit between square brackets, e.g. `[COLAB-1234]`. Your commit message should **always** describe the changes you made, avoid generic commit messages.

For more details on how to write a good commit message, see [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/).

# Merging

There are two ways your changes can get merged. If you're not a contributor, you will always need to submit a pull request. Contributors can also directly merge smaller changes to the `develop` branch.