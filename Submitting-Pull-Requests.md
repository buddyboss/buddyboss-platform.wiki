## Github Pull Requests

In Github, every issue gets solved by submitting a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). A pull request is created from a new branch, that contains code for fixing an existing issue. It is called a "pull request" because you are requesting for the project owner to pull changes from your fork.

We use the `good first issue` label to mark issues that are suitable for new contributors. You can find all the issues with this label [here](https://github.com/buddyboss/buddyboss-platform/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22). 

When you see an issue that needs to be worked on, the first thing you should do is to create a new branch from `dev`, making sure to [follow our branch naming standards](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow#branch-naming). You will need to publish this branch, and then you can create your pull request using [this form](https://github.com/buddyboss/buddyboss-platform/compare).

## Pull Request Guidelines

- The 'base' branch should always be `dev` and the 'compare' branch should be your newly created branch.
    - If you are not familiar with branching please read [_A successful Git branching model_](http://nvie.com/posts/a-successful-git-branching-model/) before you go any further.
- Follow our [branch naming standards](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow#branch-naming).
- Connect the pull request to an issue by adding the text 'Fixes #ISSUE_NUMBER' in the description.
- Follow the [WordPress Coding Standards](https://make.wordpress.org/core/handbook/coding-standards/).
- Make sure the default `grunt` task passes.
- After creating branch, make a code review request for that branch first so that we know you are working on this feature or fix.
- Release branch will only contain latest `dev` branch changes and whatever changes done for the hotfixes for the release.
- When committing, reference your issue number (#1234) and include a note about the fix.
- Ensure that your code supports the minimum supported versions of PHP and WordPress; this is shown at the top of the readme.txt file.