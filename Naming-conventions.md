## Table of Contents
* [PHP](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#php)
* [JavaScript](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#javascript)
* [CSS and SASS](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#css-and-sass)

## PHP
BuddyBoss Platform follows WordPress PHP naming conventions. On top of that, function, class, and hook names should be prefixed. For functions the prefix is `bp_`, for classes is `class-bp-COMPONENT_NAME` and for hooks is `bp_`.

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