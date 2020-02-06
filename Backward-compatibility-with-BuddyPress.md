## BuddyPress compatibility

BuddyBoss Platform was originally forked from the open source project [BuddyPress](https://buddypress.org/) and it is important that we maintain backward compatibility with BuddyPress as much as possible. 

The overriding philosophy is that any existing BuddyPress site should be able to easily switch to BuddyBoss Platform, and continue to work as normal with minimal effort. The site owner may need to adjust some admin options, and update their theme, but nothing beyond that. This requires that data from BuddyPress continues to work when a user switches to BuddyBoss Platform. This also requires that most existing BuddyPress plugins continue to work with BuddyBoss Platform. 

For these reasons, most of the naming schemes for functions, classes, hooks, and templates are intentionally kept the same as in BuddyPress. Read our [Naming Conventions document](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions) for more information.

## Function versioning

Our initial fork of BuddyPress was created from BuddyPress [Version 3.1.0](https://codex.buddypress.org/releases/version-3-1-0/). The first release of BuddyBoss Platform was versioned back down to [1.0.0](https://www.buddyboss.com/resources/buddyboss-platform-releases/1-0-0/) to signify it as an initial release, with subsequent updates versioned as [1.0.1](https://www.buddyboss.com/resources/buddyboss-platform-releases/1-0-1/), [1.0.2](https://www.buddyboss.com/resources/buddyboss-platform-releases/1-0-2/) and so on.

The functions in BuddyPress are commented to show when they were first added, written as `@since [version]`. We have renamed all of these instances to `@since BuddyPress [version]`. When we add our own new functions, we will comment them as `@since BuddyBoss [version]`. This way as time goes on, it will be clear where each function came from. If we bring in new functions from BuddyPress (for example, a security patch) we will comment those still as `@since BuddyPress [version]`, to make it clear where the function was introduced. If you update a function that was originally from BuddyPress, the `@since` remains the same, unless you have completely changed the purpose of that function (which you normally should not do).