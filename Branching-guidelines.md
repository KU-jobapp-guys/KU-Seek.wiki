## Branch naming convention

As Github flow is a branch-based workflow, our team will follow these conventions when creating branches in order to help organize branches.

### Basic Rules
1. Lowercase and Hyphen-separated: For example, feature/new-login or bugfix/header-styling.
1. Alphanumeric Characters: Use only alphanumeric characters (a-z, 0–9) and hyphens (-).
1. No Continuous Hyphens: Do not use continuous hyphens. For example, feature--new-login can be confusing and hard to read.
1. No Trailing Hyphens: For example, feature-new-login- is not a good practice.
1. Descriptive: The name should be descriptive, concise, and reflect what the branch is for.

## Branch prefixes
We will use these prefixes for differentiating between the purpose of branches.

| Branch Type  | Branch Prefix  | Example|
| ------------- | :-------------: |-----------|
| Feature branch  | feature/    | feature/dashboard|
| Bugfix branch  | bugfix/      |bugfix/profile-saving|
| Hotfix branch  | hotfix/      |hotfix/broken-ui|
| Release branch  | release/      |release/v.1.0.0|
| Documentation branch| docs/   |docs/installation-guide|
| Refactoring branch| refactor/   |refactor/iteration-xxx-refactoring|
| Miscellaneous |None|initialize-default-files|

## Commit messages
Commit style for commit messages are not strictly enforced but is encouraged.
1. Use imperative, present tense when possible: "change" not "changed" nor "changes"
1. Don't capitalize the first letter

### Examples 
- change the form field in taskboard.html
- add views for handling calendar events
- update UI in base.html

## References
https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534 \
A good summary on branch naming conventions.

https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13 \
A summary on commit messages.