The PR branch name should be short and dash(-) sperated lower case string which could reflect the content of the PR best.

The commit message should be ruled as [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). We are mainly using types below:

* feat: A new feature
* fix: A bug fix
* refactor: A code change that neither fixes a bug nor adds a feature
* test: Adding missing tests or correcting existing tests
* style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* docs: Documentation only changes
* chore: Other stuff
* tools: Tools related changes (build/push/test)

The scopes are:

* launcher: Inside utils container
* xudctl: Inside utils container too. A self-crafted bash-like shell written in python.

The image related scopes:
* bitcoind
* litecoind
* geth
* lnd
* connext
* xud

Examples:

```
feat(xud): upgrade to 1.0.0-beta.3
```

