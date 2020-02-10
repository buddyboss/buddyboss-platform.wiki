## Table of Contents

* [Github Issues](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Issues#github-issues)
* [Bug Report](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Issues#bug-report)
* [New Enhancement](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Issues#new-enhancement)
* [New Feature (Scoped)](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Issues#new-feature-scoped)

## Github Issues

Github uses [Issues](https://help.github.com/en/github/managing-your-work-on-github/about-issues) to keep track of bugs and enhancement requests. Each issue is resolved with a [Pull Request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). Once a pull request is opened, we will review it and merge it into the base DEV branch if approved. Go to our [Issues page](https://github.com/buddyboss/buddyboss-platform/issues/new/choose) to submit a new issue, after reading the below documentation.

We have three types of issues:
* Bug Report
* New Enhancement
* New Feature (Scoped)

## Bug Report

Most issues submitted will be Bug Reports. To qualify as a bug, the issue needs to meet the following requirements:
* Something in the core BuddyBoss Platform is not working as expected
* The issue is only reproducible with BuddyBoss Platform activated
* The issue also occurs when BuddyBoss Theme is disabled

Please use [this form](https://github.com/buddyboss/buddyboss-platform/issues/new?assignees=&labels=bug&template=2-bug-report.md&title=) to submit a Bug Report. 

**Important** - In the right side of the form, you will see an area where you can add metadata to the issue, including Assignees, Labels, and Project. It is absolutely critical that you select "BuddyBoss Platform" from the Project dropdown. This is the only way to get the issue to display on our [Project Board](https://github.com/buddyboss/buddyboss-platform/projects/1). If you skip this step, we may go a long time without noticing your issue.

When you are in the form, you will see that we provide a templated structure for the issue. Please follow our structure exactly, to help developers figure out how to understand and replicate the issue. If you don't have anything to add to a particular section, leave the section title and replace the helper text with "None".

It is critical that you explain what the problem is, step by step instructions for how to reproduce it, and what the correct expected behavior should be. If any of this information is missing we will reject the issue. If possible, please also add screenshots and/or videos to help explain the issue. If there is an associated support ticket, please paste the ticket ID for our reference. This information is all helpful for developers.

## New Enhancement

If an existing feature is working correctly, but needs some minor adjustments to its functionality, then you might submit the issue as a New Enhancement rather than a bug. The following are examples of New Enhancements:
* Requesting to add a hook or action
* Requesting to improve the frontend visual output of some functionality
* Slight modifications to functionality

If you are asking for a totally new component, or major additions to an existing component, this would actually be considered as a Feature Request, and should not be added as a New Enhancement, and we will probably reject the issue.

Please use [this form](https://github.com/buddyboss/buddyboss-platform/issues/new?assignees=&labels=feature%3A+enhancement&template=3-enhancement.md&title=) to submit a New Enhancement.

**Important** - In the right side of the form, you will see an area where you can add metadata to the issue, including Assignees, Labels, and Project. It is absolutely critical that you select "BuddyBoss Platform" from the Project dropdown. This is the only way to get the issue to display on our [Project Board](https://github.com/buddyboss/buddyboss-platform/projects/1). If you skip this step, we may go a long time without noticing your issue.

When you are in the form, you will see that we provide a templated structure for the issue. Please follow our structure exactly, to help developers figure out how to understand and replicate the issue. If you don't have anything to add to a particular section, leave the section title and replace the helper text with "None". If there is an associated support ticket, please paste the ticket ID for our reference. This information is all helpful for developers.

## New Feature (Scoped)

We love hearing your suggestions, as most of our product development is based on user feedback. However we do not want you to be logging feature requests in Github, as we receive a huge amount of requests and it will clutter our project board and make it more difficult to sort through issues. The new features that do get added to this repository are added by our staff; these issues have been validated by our team and then scoped with proper detail for developers.

For now, feature requests can be submitted by paying customers through our support system at buddyboss.com, and should not be added in Github as issues. Feature request issues submitted to Github will be automatically closed by our staff. But don't worry, we will create a better system for managing feature requests!