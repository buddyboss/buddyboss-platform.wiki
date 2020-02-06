## Table of Contents
* [Translation](https://github.com/buddyboss/buddyboss-platform/wiki/String-localization-guidelines#translation)
* [Testing](https://github.com/buddyboss/buddyboss-platform/wiki/String-localization-guidelines#testing)

## Translation

1. All text instances need to be available for translation.
2. Use `buddyboss` textdomain in all strings.
3. Avoid HTML. If needed, insert the HTML using sprintf.

For more information, see WP core document [i18n for WordPress Developers](https://codex.wordpress.org/I18n_for_WordPress_Developers).

## Testing

You will need to manually review code to ensure that all text instances are added into a textdomain. However there is a method to automatically check if added textdomains were written incorrectly. In Terminal you can run `grunt` and it will automatically generate an updated POT language file. If the grunt process finds any incorrect textdomains it will fail, and will alert you to the exact file and line number where the error was found.

You can also test your languages using [Loco Translate](https://wordpress.org/plugins/loco-translate/) by following this [tutorial for translating BuddyBoss Platform](https://www.buddyboss.com/resources/docs/getting-started/translating-buddyboss-platform/). After translating the text from your modified code, you can check if your translations display on the frontend or not.
