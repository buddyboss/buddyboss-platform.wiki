## Table of Contents
* [Github Pull Requests](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Pull-Requests#github-pull-requests)
* [Pull Request Guidelines](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Pull-Requests#pull-request-guidelines)

## Github Pull Requests

In Github, every issue gets solved by submitting a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). A pull request is created from a new branch, that contains code for fixing an existing issue. It is called a "pull request" because you are requesting for the project owner to pull changes from your fork.

We use the `good first issue` label to mark issues that are suitable for new contributors. You can find all the issues with this label [here](https://github.com/buddyboss/buddyboss-platform/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22). 

When you see an issue that needs to be worked on, the first thing you should do is to create a new branch from `dev`, making sure to [follow our branch naming standards](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow#branch-naming). You will need to publish this branch, and then you can create your pull request using [this form](https://github.com/buddyboss/buddyboss-platform/compare). It is critical that you follow the below checklist to be sure your pull request displays on our project board and is correctly reviewed.

## Pull Request Guidelines

- Follow our [branch naming standards](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow#branch-naming) when creating your branch.
- After creating your branch, [make a pull request](https://github.com/buddyboss/buddyboss-platform/compare) for that branch first so that we know you are working on this bug fix or feature. 
  - The 'base' branch should always be `release` and the 'compare' branch should be your newly created branch.
  - Connect the pull request to an issue by adding the text `Fixes #1234` (using the actual issue number) in the pull request description. This ties the pull request to the issue in Github. To confirm it worked, go to the issue and you should see the text `May be fixed by #456`.
  - The 'Project' for the pull request needs to be manually assigned to 'BuddyBoss Platform'. Otherwise the pull request will not display on our [Project Board](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Project-Board) and we will miss it!
- When committing changes, reference your issue number (#1234) and include a note about the fix.
- Follow the [WordPress Coding Standards](https://make.wordpress.org/core/handbook/coding-standards/).
- Ensure that your code supports the minimum supported versions of PHP and WordPress; this is shown at the top of the [readme.txt](https://github.com/buddyboss/buddyboss-platform/blob/dev/src/readme.txt) file.
- Set `WP_DEBUG` to 'true' in your wp-config.php file while testing.
- Make sure the default `grunt` task passes.
- Make sure to explain in the pull request description how to test your changes.
- Once you believe the pull request is finished, move it into the 'Needs Review' column and add the `Needs Review` label to it. Our developers will review it and either approve it or request changes.