# Description

Try to use classic [git-flow](https://danielkummer.github.io/git-flow-cheatsheet/index.ru_RU.html) process with some changes
![](https://jeffkreeftmeijer.com/git-flow/git-flow.png)

# Branches

## Static branches

* `dev` - main branch for development; current source code; all PR must go here; need reviews; need run CI;
* `master` - stable version; must be deployable; need updates every week;
* `release` - for preparing release; // нафига?
* `staging` - branch with beta-code (dev-code); for autodeploy on test(beta) server;

## Development branches

### Rules

* To create branches for the task you need from the branch `dev`. 
* Ready branches merge into `dev`.
* Merging to `dev` ONLY via Pull Request:
  - Must be reviewed by 2 contributors
  - CI passed

### Dev-branch naming

Using pattern `[feature|bugfix|hotfix]/[branch-name]`
How to check branch "first-name":
* `feature` - for enhancement/feature functionality
* `bugfix` - for removing bugs in code
* `hotfix` - inly for critical bugs
Example:
* `feature/back-sockets`
* `bugfix/front-assembly`
* `hotfix/xss-inject`

## Branch lifecycle

@todo