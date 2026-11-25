# Continuous Deployment

Use this strategy for projects where features get deployed as soon as they're ready.

We follow the [**GitHub flow**](https://guides.github.com/introduction/flow/)
workflow as closely as possible. This page showcases common development scenarios
and how to deal with them from a branching point of view.

- [Branches Overview](#branches-overview)
- [Develop a new feature](#develop-a-new-feature)
- [Develop multiple features in parallel](#develop-multiple-features-in-parallel)
- [Production hot fix](#production-hot-fix)
- [Last step: create a stabled release](#last-step-create-a-stabled-release-version)
- [Summary](#summary)

## Branches Overview

<img width="672" height="266" alt="image" src="https://github.com/user-attachments/assets/d8d87687-3f1e-491b-bdfe-ee02cb750857" />

| Branch  | Protected?  | Base Branch      | Description    |
| :-------|:------------|:-----------------|:---------------|
| `master`| YES         | N/A              | What is live in production (**stable**).<br/>A pull request is required to merge code into `master`. |
| feature | NO          | `master`         | Cutting-edge features (**unstable**). These branches are used for any maintenance features / active development. |
| `hotfix-*` | NO       | `master`         | These are bug fixes against production.<br/> |

## Develop a new feature

<img width="505" height="116" alt="image" src="https://github.com/user-attachments/assets/6054216d-7fac-4063-a2b9-88249810cc51" />

1. Create a feature branch based off of `master`.

   ```
   $ git checkout master
   $ git checkout -b MYTEAM-123-new-documentation
   $ git push --set-upstream MYTEAM-123-new-documentation
   ```

1. Develop the code for the new feature and commit as you go.

   ```
   $ … make changes
   $ git add -A .
   $ git commit -m "Add new documentation files"
   $ … make more changes
   $ git add -A .
   $ git commit -m "Fix some spelling errors"
   $ git push
   ```

1. Navigate to the project on [GitHub](https://www.github.com) and open a pull request
with the following branch settings:
   * Base: `master`
   * Compare: `MYTEAM-123-new-documentation`

1. When the pull request has been reviewed, merge and close it and then delete the `MYTEAM-123-new-documentation`
branch. This can all be done from the GitHub pull-request page.

1. Deploy `master` to a staging environment to verify (_some teams have this
    automated, some prefer a manual deploy with some conventions, either is fine_).

1. If everything is good in staging, promote it to production and you're done.
If not, roll back production to the previous release and return to Step 1.

## Develop multiple features in parallel

There's nothing special about that. Each developer follows the above
[Develop a new feature](#develop-a-new-feature) process.

During development, make sure to update from `master` often so that when you
get ready to complete your feature you don't have to deal with large code
conflicts.

## Production hot fix

*In rare situations you may need to get a fix into production fast! Use this
workflow to push a hotfix to production when you can't spare the time to
follow the standard 'Develop a feature' workflow.*

<img width="283" height="85" alt="image" src="https://github.com/user-attachments/assets/c1afd949-358a-4a3f-88fb-5cefba75217a" />

*This is very similar to how we [Develop a new feature](#develop-a-new-feature)
described above.*

1. Make sure your `master` branch is up-to-date

   ```
   $ git checkout master
   $ git fetch
   $ git merge origin/master
   ```

1. Create a hot fix branch based off of `master`

   ```
   $ git checkout -b hotfix-documentation-broken-links
   $ git push --set-upstream hotfix-documentation-broken-links
   ```

1. Add a test case to validate the bug, fix the bug, and commit
   *When doing a hotfix you should at _least_ pair on the fix with somebody or
   review it in person with one other engineer before releasing it. We're
   running without training wheels here and want to do our best not to have to
   do a stream of hotfixes in production.*
   ```
   … add test, fix bug, verify
   $ git add -A .
   $ git commit -m "Fix broken links"
   $ git push
   ```

1. Navigate to the project on [GitHub](https://www.github.com) and open a pull request
   with the following branch settings:
   * Base: `master`
   * Compare: `hotfix-documentation-broken-links`

1. When the pull request has been reviewed, merge and close it and then delete the `hotfix-documentation-broken-links`
   branch. This can all be done from the GitHub pull-request page.

## Last step: create a stabled release version

1. Now you are ready to create the actual release. Navigate to the project page
   on GitHub and draft a new release with the following settings:
   * Tag version: `vX.Y.Z`
   * Target: `master`
   * Release title: `Release vX.Y.Z`
   * Description: Include a high-level list of things changed in this release.
   * Upload release zip bin file folder: `name vX.Y.Z-yyyymmdd`
   Click `Publish release`.

## Summary

New `feature` and `hotfix` have same steps. so do following steps for each request:

> When there are few developers working on source code:
1. Create a branch(es) from master (with prefix: `hotfix-*` or `feature-*`)
1. After `commits` then `push` branch(es) and `pull request` to merge, make sure to update from master for getting latest changes by others before merge
1. `Review` them and `merge` to master on github website
1. Create a new `Release` and `tag vX.Y.Z` on master

> When there is one developer working on source code (fast-forward):
1. Create a `track remote branch` from master (with prefix: `hotfix-*` or `feature-*`)
1. After `commits` then `push` to master
1. Create a new `Release` and `tag vX.Y.Z` on master

### Deploy to Environments

1. deploy your desire last release on `master` to `test environment`
1. if it was passed, deploy to `pre-production environment` otherwise [rollback](#rollback-processing)
1. if it was passed, deploy to `production environment` and add prefix `Stabled` to release title on github otherwise [rollback](#rollback-processing)

### Rollback Processing

1. create an `issue` on project repository
1. delete unstable version from environment(s)
1. load latest stabled release from `master` to `environment(s)`