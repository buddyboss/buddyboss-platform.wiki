## BuddyPress compatibility

BuddyBoss Platform was originally forked from the open source project [BuddyPress](https://buddypress.org/). It is important that we maintain backwards compatibility with BuddyPress as much as possible. This ensures that data from BuddyPress continues to work when a user switches to BuddyBoss Platform. This also ensures that most BuddyPress plugins will continue to work with BuddyBoss Platform. 

For these reasons, most of the naming schemes are intentionally kept the same as in BuddyPress. Read our [Naming Conventions document](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions) for more information.

## Function versioning

Our initial fork of BuddyPress was done on Version 3.1.0. The first release of our Platform is going to be Version 1.0.0, and then we will proceed with 1.0.1 and so on. The functions in BuddyPress are commented to show when they were first added, written as `@since [version]`. We have renamed all of these instances to `@since BuddyPress [version]`. When we add our own new functions, we will comment them as `@since BuddyBoss [version]`. This way as time goes on, it will be clear where each function came from. If we bring in new functions from BuddyPress (for example, a security patch) we will comment those still as `@since BuddyPress [version]`, to make it clear where the function was introduced. If you update a function that was originally from BuddyPress, the `@since` remains the same, unless you have completely changed the purpose of that function (which you normally should not do).