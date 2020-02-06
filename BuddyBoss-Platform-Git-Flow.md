## Table of Contents
* [Branches](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow#branches)
* [Branch naming](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow#branch-naming)

## Branches

* **Dev** is the branch for all development and should always be the target of [pull requests](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).
* When pull requests are approved, they will be merged into Dev branch by our team.
* When we are getting ready for a release, we will create a new release branch, and merge Dev branch into the release branch. Additional PRs added into Dev branch may or may not be merged again into the release branch.
* Once finalized, the release branch will be merged into **Master** branch.
* Tags get created from Master branch when ready to deploy.

## Branch naming

Prefixes determine the type of branch, and include:

* fix/
* feature/

### Fix branch

When creating a **fix branch**, use the correct prefix and summarize the change. Example:

<pre>fix/activity-like-button</pre>

Alternatively you can reference the Issue number:

<pre>fix/12345</pre>

### Feature branch

When creating a **feature branch**, use the correct prefix and summarize the change. Example:

<pre>feature/awesome-new-component</pre>

Alternatively you can reference the Issue number:

<pre>feature/12345</pre>

