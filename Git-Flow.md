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

