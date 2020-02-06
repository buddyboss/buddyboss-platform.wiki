## Table of Contents
* [PHP](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#php)
* [JavaScript](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#javascript)
* [CSS and SASS](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#css-and-sass)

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
dummy