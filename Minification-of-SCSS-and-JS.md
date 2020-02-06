## Table of Contents
* [SCSS](https://github.com/buddyboss/buddyboss-platform/wiki/Minification-of-SCSS-and-JS#scss)
* [JavaScript](https://github.com/buddyboss/buddyboss-platform/wiki/Minification-of-SCSS-and-JS#javascript)

## SCSS
When updating SCSS files in the BuddyBoss Platform plugin, please only edit CSS in the **SCSS files**. If you edit the CSS files directly, then when we run `grunt` all of your edits will be lost. CSS edits need to be added into the SCSS files and then auto-compiled into CSS files with the grunt command.

Most of the SCSS files can be found in:
<pre>
/buddyboss-platform/src/bp-templates/bp-nouveau/common-styles/
/buddyboss-platform/src/bp-templates/bp-nouveau/sass/
</pre>

To get the minified CSS files, run task `grunt` in Terminal. This will automatically generate all of the minified CSS files and also JavaScript and .POT files.

For further details on how to set up `grunt`, see the section on [how to install dependencies and generate assets](https://github.com/buddyboss/buddyboss-platform/wiki/How-to-set-up-BuddyBoss-development-environment#install-dependencies-and-generate-assets) in the guide to set up a BuddyBoss development environment.

## JavaScript

When changing the JS files, please only edit unminified files (i.e. the readable JS files). If you edit the minified JS files directly, then when we run `grunt` all of your edits will be lost. 

To get the minified JS files, run task `grunt` in Terminal. This will automatically generate all of the minified JS files and also CSS and .POT files.

To ensure you can test your changes, run with `SCRIPT_DEBUG` turned on, i.e. add `define( 'SCRIPT_DEBUG', true );` to your wp-config.php file. If `SCRIPT_DEBUG` is turned on, you will only be loading `.js` files. If it is turned off, then you will only be loading `.min.js` files.