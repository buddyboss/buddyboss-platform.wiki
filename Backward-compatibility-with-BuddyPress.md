## Table of Contents
* [BuddyPress compatibility](https://github.com/buddyboss/buddyboss-platform/wiki/Backward-compatibility-with-BuddyPress#buddypress-compatibility)
* [Function versioning](https://github.com/buddyboss/buddyboss-platform/wiki/Backward-compatibility-with-BuddyPress#function-versioning)
* [BuddyPress add-on settings](https://github.com/buddyboss/buddyboss-platform/wiki/Backward-compatibility-with-BuddyPress#buddypress-add-on-settings)
* [Spoofing BuddyPress add-ons](https://github.com/buddyboss/buddyboss-platform/wiki/Backward-compatibility-with-BuddyPress#spoofing-buddypress-add-ons)

## BuddyPress compatibility

BuddyBoss Platform was originally forked from the open source project [BuddyPress](https://buddypress.org/) and it is important that we maintain backward compatibility with BuddyPress as much as possible. 

The overriding philosophy is that any existing BuddyPress site should be able to easily switch to BuddyBoss Platform, and continue to work as normal with minimal effort. The site owner may need to adjust some admin options, and update their theme, but nothing beyond that. This requires that data from BuddyPress continues to work when a user switches to BuddyBoss Platform. This also requires that most existing BuddyPress plugins continue to work with BuddyBoss Platform. 

For these reasons, most of the naming schemes for functions, classes, hooks, and templates are intentionally kept the same as in BuddyPress. Read our [Naming Conventions document](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions) for more information.

## Function versioning

Our initial fork of BuddyPress was created from BuddyPress [Version 3.1.0](https://codex.buddypress.org/releases/version-3-1-0/). The first release of BuddyBoss Platform was versioned back down to [1.0.0](https://www.buddyboss.com/resources/buddyboss-platform-releases/1-0-0/) to signify it as an initial release, with subsequent updates versioned as [1.0.1](https://www.buddyboss.com/resources/buddyboss-platform-releases/1-0-1/), [1.0.2](https://www.buddyboss.com/resources/buddyboss-platform-releases/1-0-2/) and so on.

The functions in the original BuddyPress plugin were commented to show when they were first added, written as `@since [version]`. When we forked BuddyPress, we changed all of these function comments to read as `@since BuddyPress [version]` to avoid confusion, as newer BuddyBoss functions may have a lower version number than years old BuddyPress functions.

Whenever adding new functions to BuddyBoss Platform, they should be commented as `@since BuddyBoss [version]`. This way as time goes on, it will be clear where each function came from. If you update a function that was inherited from BuddyPress, you can leave the `@since BuddyPress [version]` and add `@updated BuddyBoss [version]` on the next line below.

## BuddyPress add-on settings

Many existing BuddyPress add-ons store their options at Settings > BuddyPress > Options. If those plugins are activated with BuddyBoss Platform, those same settings should automatically display at BuddyBoss > Integrations > BuddyPress Plugins. If this doesn't work automatically it might indicate a bug or plugin conflict.

## Spoofing BuddyPress add-ons

Many existing BuddyPress add-ons check first to see if BuddyPress is activated. If the plugin determines that BuddyPress is disabled, then the plugin will not allow itself to activate. Almost all of these plugins would work fine out of the box with BuddyBoss Platform, except that they do not recognize BuddyPress as being activated. 

The solution to this unfortunate situation is that we have added various methods to "spoof" these plugins so they will activate with BuddyBoss Platform. They do not all use the same method to check for BuddyPress activation, so we have had to introduce several spoofing methods. If a plugin doesn't activate properly it might indicate a bug or plugin conflict.