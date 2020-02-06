## Table of Contents
* [BuddyPress Compatibility](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#buddypress-compatibility)
* [PHP](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#php)
* [JavaScript](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#javascript)
* [CSS and SASS](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#css-and-sass)

## BuddyPress Compatibility
BuddyBoss Platform was originally forked from the open source project [BuddyPress](https://buddypress.org/). It is important that we maintain backward compatibility with BuddyPress as much as possible. This ensures that data from BuddyPress continues to work when a user switches to BuddyBoss Platform. This also ensures that most BuddyPress plugins will continue to work with BuddyBoss Platform. For these reasons, most of the naming schemes are intentionally kept the same as in BuddyPress. Changing existing function names will break BuddyPress compatibility very quickly and should be avoided. Read our [Backward compatibility with BuddyPress](https://github.com/buddyboss/buddyboss-platform/wiki/Backward-compatibility-with-BuddyPress) document for more information.

## PHP
BuddyBoss Platform follows WordPress PHP naming conventions. On top of that, function, class, and hook names should be prefixed. For functions the prefix is `bp_` and for classes it is `class-bp-COMPONENT_NAME`. For hooks the prefix is `bp_` but it depends on the function name; a hook will usually have the same name as its function.

Function name examples:
* `bp_is_active()`
* `bp_get_version()`

Class name examples:
* `class-bp-admin.php`
* `class-bp-component.php`

Hook name examples (actions or filters):
* `bp_register_post_types`
* `bp_is_username_compatibility_mode`

## JavaScript
Use [WordPress JS naming conventions](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#naming-conventions).

## CSS and SASS
Class names in CSS should be prefixed to avoid CSS conflicts with other plugins. For existing classes inherited from BuddyPress the prefix is `bp-` and for newer classes added the prefix is `bb-`. CSS classes do not impact BuddyPress compatibility. We are using `bb-` for newer classes to make it easier to maintain consistent class names between BuddyBoss Platform and BuddyBoss Theme.