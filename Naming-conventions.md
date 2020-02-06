## Table of Contents
* [PHP](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#php)
* [JS](https://github.com/buddyboss/buddyboss-platform/wiki/Naming-conventions#js)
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
* `woocommerce_after_checkout_validation`
* `woocommerce_get_formatted_order_total`

## JS
Use [WordPress JS naming conventions](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/#naming-conventions).

## CSS and SASS
content