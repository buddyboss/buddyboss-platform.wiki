## Table of Contents
* [Our Project Board](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Project-Board#our-project-board)
* [Explanation of each column](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Project-Board#explanation-of-each-column)

## Our Project Board

We are using a [Github Project Board](https://help.github.com/en/github/managing-your-work-on-github/about-project-boards) to visually organize all of the issues and pull requests for BuddyBoss Platform. This allows everyone to easily see what issues (bugs, enhancements) are catalogued, which issues have pull requests (fixes), and the current progress/status of each pull request.

Our project board:
[https://github.com/buddyboss/buddyboss-platform/projects/1](https://github.com/buddyboss/buddyboss-platform/projects/1)

## Explanation of each column

Our board is following a Kanban format, meaning cards are visually moving through columns from left to right across the board, with each column indicating the card's current status. Our board uses Github automations to automatically move cards through many of the columns. 

Below is an explanation of each column:

<table>
<thead>
<tr>
<th>Column</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>New Features</strong></td>
<td>When the BuddyBoss staff adds fully scoped features, the associated issues are added to the 'New Features' column.</td>
</tr>
<tr>
<td><strong>New Issues</strong></td>
<td>When people <a href="https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Issues">submit new issues</a>, the issues are automatically added to the 'New Issues' column. The issues remain in this column until their associated pull requests (fixes) get merged.</td>
</tr>
<tr>
<td><strong>In Progress</strong></td>
<td>When people <a href="https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Pull-Requests">submit pull requests</a>, for fixing issues, those pull requests are automatically added to the 'In Progress' column. The associated issues remain in the 'New Issues' column until the pull requests are merged.</td>
</tr>
<tr>
<td><strong>Needs Review</strong></td>
<td>When a developer believes their pull request has resolved the issue, they will manually move the pull request into the 'Needs Review' column, and request another developer to review the pull request.</td>
</tr>
<tr>
<td><strong>Approved by Reviewer(s)</strong></td>
<td>When a developer reviews and approves another developer's pull request, that pull request will automatically move into the 'Approved by Reviewer(s)' column.</td>
</tr>
<tr>
<td><strong>Merged for Release</strong></td>
<td>Once a developer has approved a pull request, it becomes possible for the fix to be merged into the base DEV branch. When the fix is merged, the pull request and its associated issues will automatically move into the 'Merged for Release (dev branch)' column.</td>
</tr>
<tr>
<td><strong>Released</strong></td>
<td>When the BuddyBoss staff pushes out an official <a href="https://www.buddyboss.com/resources/buddyboss-platform-releases/">release</a>, all of the issues and pull requests for that release are moved into the 'Released' column. We periodically archive older items from this column.</td>
</tr>
</tbody>
</table>