This document represents current branching and release strategy. It
provides a brief overview of the two release models that we use:
[release deployment](MailObjects-Branching-Strategy-Release-Deployment.md) and [continuous deployment](MailObjects-Branching-Strategy-Continuous-Deployment.md).

Each workflow tries to make things as simple as possible while still being flexible enough to work for all teams at MailObjects.

At the end of each document is a list of common scenarios you will encounter and how MailObjects's branching strategies apply.

## What is the purpose of this document?

As MailObjects continues to grow and expand its operations globally, consistency across all teams and partners is a key focus. The more aligned all MailObjects projects are, the more productive everyone will be.

This documentation outline:
* How we develop features
* When and how we create a release
* What to do when a hot fix is required
* Anything else related to our branching strategy

### This document is not...

**Written in stone.** Pull requests welcome! We will iterate on this document based on feedback.

**The one true way to work on projects.** There are edge-cases and this document does not intent to answer them all.

**A guide on deployment or workflows.** Build deployment and workflow strategies on top of these branching models in a way that best fits your team.

## Project Types

Depending on the type of project, one of two branching strategies is used:

### Continuous Deployment

Use this strategy for projects where features get deployed as soon as they're ready.

[Learn more](MailObjects-Branching-Strategy-Continuous-Deployment.md)

### Release Deployment

Use this strategy for projects where features get bundled into a release and then
deployed together.

[Learn more](MailObjects-Branching-Strategy-Release-Deployment.md)

<img width="2550" height="1650" alt="image" src="https://github.com/user-attachments/assets/c20a05e2-a88c-4ebc-9a49-d61dbc0027fa" />

## Branch Naming

Branch naming is left mostly up to the discretion of the person creating the branch with a few exceptions. `master` and `develop` are always named exactly that. The Release/Feature/Bugfix/Hotfix/Support branches should follow a pattern defined in the project type documents (ie. `release-vX.Y.Z` or
`hotfix-fix-db-connection-code` or `bugfix-fix-db-connection-code` or `feature-fix-db-connection-code`).

Branch names should use dashes to separate words of the name and should avoid any uppercase letters.

Other than that, choose names that are descriptive and concise. You don't need a branch name that is a novel because most branches should be relatively short-lived (hours to days, not weeks).

## Git @ MailObjects

MailObjects uses git for all source control. Git is a very flexible tool and we have adopted some patterns when using git specifically at MailObjects.

### Updating branches

** Important **

Git always works on a local copy of a repository. As a result, whenever you do any operations that involve multiple branches (eg. merge) be sure to update both branches before performing the operation.

### `git pull`

Git provides a single command to update your local branch with changes from a remote. `git pull` is this command. Most of the time it does exactly what you want without any problems, but you should know that `git pull` is really `git fetch` followed by `git merge`. So when you pull from a remote, you're actually updating the remote tracking branch (eg. `origin/mybranch`) and then merging that into your local branch `mybranch`.

It's good to know that this happens under the hood. Some people prefer to do the `git fetch` and `git merge` operations separately. Most of the time `git pull` will do what you want and is an acceptable way to update your local branch with changes from remote.

### Protected Branches

GitHub recently added [Protected branches](https://github.com/blog/2051-protected-branches-and-required-status-checks). Protected branches:
- Can't be force pushed
- Can't be deleted
- Can't have changes merged into them until required status checks pass

`master` and `develop` branches should always be protected. These protected branches should never be directly committed to. They should only be updated through PR merges.

## Anti-Patterns

After reading all of the above, none of the [Anti-Patterns](MailObjects-Branching-Strategy-Antipatterns.md) should
come as a surprise.