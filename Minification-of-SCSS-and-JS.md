## SCSS
When updating SCSS files in the BuddyBoss Platform plugin, please only edit CSS in the **SCSS files**. If you edit the CSS files directly, then when we run `grunt` all of your edits will be lost. CSS edits need to be added into the SCSS files and then auto-compiled into CSS files with the grunt command.

To get the minified CSS files, run task `grunt` in Terminal. This will automatically generate all of the minified CSS files and also JavaScript and .POT files.

