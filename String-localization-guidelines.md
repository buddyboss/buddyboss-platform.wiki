## Table of Contents
* [Text Instances](https://github.com/buddyboss/buddyboss-platform/wiki/String-localization-guidelines#text-instances)
* [Testing](https://github.com/buddyboss/buddyboss-platform/wiki/String-localization-guidelines#testing)

## Text Instances

1. All text instances needs to be available for translation.
2. Use `buddyboss` textdomain in all strings.
3. Avoid HTML. If needed, insert the HTML using sprintf.

For more information, see WP core document [i18n for WordPress Developers](https://codex.wordpress.org/I18n_for_WordPress_Developers).

## Testing

You will need to manually review code to ensure that all text instances are added into a textdomain. However there is a method to automatically check if added textdomains were written incorrectly. In Terminal you can run `grunt` and it will automatically generate an updated POT language file. If grunt process find incorrect textdomains it will fail and alert you to the exact file and line number where the error was found.
