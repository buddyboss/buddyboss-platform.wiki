This page will guide you through the process of setting up your BuddyBoss Platform development environment on your local machine.

## Table of Contents
* [Pre-requisites](https://github.com/buddyboss/buddyboss-platform/wiki/How-to-set-up-BuddyBoss-development-environment#pre-requisites)
* [Configure a local WordPress instance](https://github.com/buddyboss/buddyboss-platform/wiki/How-to-set-up-BuddyBoss-development-environment#configure-a-local-wordpress-instance)
* [Clone BuddyBoss Platform repository](https://github.com/buddyboss/buddyboss-platform/wiki/How-to-set-up-BuddyBoss-development-environment#clone-buddyboss-platform-repository)
* [Install dependencies and generate assets](https://github.com/buddyboss/buddyboss-platform/wiki/How-to-set-up-BuddyBoss-development-environment#install-dependencies-and-generate-assets)
* [Install BuddyBoss Theme](https://github.com/buddyboss/buddyboss-platform/wiki/How-to-set-up-BuddyBoss-development-environment#install-buddyboss-theme)

## Pre-requisites
Before starting, make sure you have the following software installed and working on your machine:
1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to clone the BuddyBoss Platform repository (or your fork of the repository).
2. [NPM](https://www.npmjs.com/get-npm) to install Node packages used to build assets and other tasks.
3. [Grunt](https://gruntjs.com/) to generate minified CSS and JavaScript files, and language files.


## Configure a local WordPress instance
For this guide we will use [MAMP](https://www.mamp.info/en/), which is a local WordPress development environment for macOS. If using Windows you can use [XAMPP](https://www.apachefriends.org/index.html) or [WAMP](http://www.wampserver.com/en/), and if using Linux you can use [LAMP](https://www.linux.com/tutorials/easy-lamp-server-installation/). But it is worth noting that it is possible to set up a WordPress development environment using several other stacks. Just make sure your local development environment is able to run MySQL and PHP, so we can run a local WordPress instance and install BuddyBoss Platform in it.

To configure our local WordPress instance, you will need to:

1. Install [MAMP](https://www.mamp.info/en/) (or your operating system alternative)
2. Create a new database.
3. Download WordPress from [wordpress.org](https://wordpress.org/download/) and extract the files to a new folder.
4. Rename the `wp-config-sample.php` file to `wp-config.php` and update the database details according to your local server.
5. Run wp-admin/install.php and follow the instructions to install WordPress.
6. If everything worked as expected, you should have a WordPress installation on your localhost.

You can optionally install the [Imagick](https://www.php.net/manual/en/book.imagick.php) and [libreoffice](https://www.libreoffice.org/download/download/) PHP extensions in your local server. These will be required for some advanced features in our upcoming [Documents](https://github.com/buddyboss/buddyboss-platform/issues/266) component.

## Clone BuddyBoss Platform repository
To install BuddyBoss Platform on your WordPress installation, you need to decide whether you will clone the BuddyBoss Platform repository directly or your BuddyBoss Platform fork. If you plan to contribute to BuddyBoss Platform code base, it is recommended that you create a fork. If needed, see [this GitHub document on how to create a fork](https://help.github.com/en/github/getting-started-with-github/fork-a-repo).

1. Open Terminal.
2. Change the current working directory to wp-content/plugins in your WordPress installation.
3. Type the following into Terminal, replacing `USER_NAME` with your GitHub username:
<pre>$ git clone https://github.com/USER_NAME/buddyboss-platform.git</pre>
4. Press **Enter**. Your forked clone will be created.
5. If everything worked as expected, you should see BuddyBoss Platform listed as a plugin in your WordPress admin.

Once installed, your HEAD branch should be automatically set to `dev` branch. This is the branch you will fork and then do you work from. Learn more about our [Git Flow](https://github.com/buddyboss/buddyboss-platform/wiki/BuddyBoss-Platform-Git-Flow) process.

## Install dependencies and generate assets
To install BuddyBoss Platform dependencies (this includes Grunt that is used to generated minified versions of the SCSS and JS files), navigate in Terminal to your `buddyboss-platform` repository directory, then run:

<pre>$ composer install</pre>

<pre>$ npm install</pre>

To automatically rebuild the assets whenever a JS or SCSS file is modified run:

<pre>$ grunt</pre>

## Install BuddyBoss Theme
BuddyBoss Platform is theme independent, meaning you can run it with any WordPress theme and it should work. However it is recommended to use it with our BuddyBoss Theme, which has been designed to style every output from BuddyBoss Platform perfectly. 

You can and should test BuddyBoss Platform with other generic themes, but keep in mind that most customers will be using the BuddyBoss Theme with it. If your code fix requires changes in the BuddyBoss Theme, you will want to note this in your [pull request](https://github.com/buddyboss/buddyboss-platform/wiki/Submitting-Pull-Requests) so that our team can update the theme internally before merging your pull request.

To install BuddyBoss Theme, you will need to:

1. [Purchase](https://www.buddyboss.com/pricing/) the BuddyBoss Theme and download the ZIP files.
2. Log into your WordPress website and access the admin Dashboard.
3. Click on Themes -> Add New.
4. Click Upload, and attach the zip file `buddyboss-theme.zip`
5. Click Upload, and attach the zip file `buddyboss-theme-child.zip`
6. Once both finish uploading, activate the child theme.

