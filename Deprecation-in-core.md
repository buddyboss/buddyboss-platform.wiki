## Table of Contents
* [What is deprecation?](https://github.com/buddyboss/buddyboss-platform/wiki/Deprecation-in-core#what-is-deprecation)
* [How do we deprecate functions?](https://github.com/buddyboss/buddyboss-platform/wiki/Deprecation-in-core#how-do-we-deprecate-functions)
* [What happens when a deprecated function is called?](https://github.com/buddyboss/buddyboss-platform/wiki/Deprecation-in-core#what-happens-when-a-deprecated-function-is-called)

## What is deprecation?

Deprecation is a method of discouraging usage of a feature, or practice, in favor of something else without breaking backwards compatibility or totally prohibiting its usage.

There are various reasons why a function, method, or feature may be deprecated. To name a few:
* We may want to remove a function we do not use any longer.
* We may decide to change or improve how a function works, but due to breaking backwards compatibility we need to deprecate the old function instead.
* We may need to make naming conventions standardized.
* We may find opportunities to merge similar functions to avoid reusing the same code in difference places.

While notices are not ideal or attractive, they are just warnings. _Deprecation warnings do not mean your website is broken, it just serves as a reminder that code will need to be updated._

## How do we deprecate functions?

When we deprecate something in BuddyBoss Platform, we take a few actions to make it clear to developers and to maintain backwards compatibility.

**1.** We add a warning notice using the WordPress function `_deprecated_function` which shows what version, what function, and what replacement is available. For example: 
<pre>_deprecated_function( __FUNCTION__, '1.2.3', 'bp_core_get_user_displayname' );</pre>
**2.** We remove usage of the deprecated function from the main source code, and copy it over to [/src/bp-core/deprecated/](https://github.com/buddyboss/buddyboss-platform/tree/master/src/bp-core/deprecated) directory. 
* If the function was originally from BuddyPress it is moved into the [/buddypress/](https://github.com/buddyboss/buddyboss-platform/tree/master/src/bp-core/deprecated/buddypress) directory.
* If the function was added by BuddyBoss (after we forked BuddyPress) it is moved into the [/buddyboss/](https://github.com/buddyboss/buddyboss-platform/tree/master/src/bp-core/deprecated/buddyboss) directory. 
* You can easily tell when it was added, as the function's comments will show `@since BuddyPress 1.2.3` or `@since BuddyBoss @1.2.3`.

**3.** We add a docblock to the function/method showing what version the function was deprecated in. For example: `@deprecated BuddyBoss 1.2.3`.

The function or method itself is not removed from the codebase. This preserves backwards compatibility until removed (usually over a year or several major releases into the future).

## What happens when a deprecated function is called?

If an extension or theme uses a deprecated function, you may see a warning like the following example:

<pre>Notice: bp_core_get_member_display_name is deprecated since version 1.2.3! Use bp_core_get_user_displayname instead.</pre>

This tells you what is deprecated, when, where, and what replacement is available.

Notices and warnings are usually shown inline but there are some plugins you can use to collect them and shown nicely in the footer of your site, for example [Query Monitor](https://wordpress.org/plugins/query-monitor/).


