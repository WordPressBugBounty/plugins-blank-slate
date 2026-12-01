=== Blank Slate ===
Contributors: areimann, wpscholar
Donate link: https://www.paypal.me/wpdonate
Tags: blank, empty, canvas, landing, page builder
Requires at least: 5.8
Requires PHP: 7.2
Tested up to: 7.2
Stable tag: 1.3.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Provides a blank page template for use with WordPress page builders.

== Description ==

This creates a page template giving you a blank page so only the content of the page is displayed. Header and footer are totally empty. This is great for page builders (Beaver Builder, Divi, etc), landing pages and squeeze pages.

[youtube https://www.youtube.com/watch?v=B8V-b8RDjiU]

== Screenshots ==

1. Shows you how to select the page template called “Blank Slate”

== Installation ==

1. Unzip and upload the plugin into the plugins directory and then activate it.
2. Go to Pages
3. Add New, or select an existing page
4. Scroll down on the right (in theory) and select the page template called “Blank Slate”

== Block themes ==

On block themes (such as Twenty Twenty-Five) choose "Blank Slate" in the Template panel of the page or post settings (WordPress 6.7 or newer). Pages that already use the older "Blank Slate" template keep working. On classic themes, choose it in the Template dropdown on pages or posts.

== Other Notes ==

This plugin will load everything that is normally included in the wp_head() and wp_footer(), so all scripts and styles should load as normal.

== Upgrade Notice ==

= 1.3.2 =
* Removes outdated Plugin URI.

= 1.3.1 =
* Adds "Blank Slate" to the Post template dropdown on classic themes. Tested with WordPress 7.2.

= 1.3.0 =
* Works with block themes and the Site Editor. Requires WordPress 5.8 and PHP 7.2 or newer. Tested with WordPress 7.1 and PHP 8.5.

= 1.2.2 =
* Tested with PHP 8.0 and 8.1.

= 1.2.1 =
* Fix minor WP compatibility issue.

= 1.2 =
* Themes can now override plugin templates. Minor security and maintenance fixes. Tested with WordPress version 5.5.

= 1.1.5 =
* Minor code updates. Compatible with WordPress 5.4.

= 1.1.4 =
* Added support for language translations. Minor bugfix. Compatible with WordPress 5.0.

= 1.1.3 =
* The latest version of Blank Slate requires WordPress version 4.7 or greater! Compatible with version 5.0.

== Changelog ==

= 1.3.2 =
* Maintenance: Remove outdated Plugin URI.

= 1.3.1 =
* Enhancement: Add "Blank Slate" to the Post template dropdown on classic themes (matching block themes).
* Maintenance: Tested with WordPress 7.2.

= 1.3.0 =
* New: "Blank Slate" block template, so the template can be chosen on block themes (WordPress 6.7+).
* Fix: "translation loading triggered too early" notice on WordPress 6.7+.
* Maintenance: removed the wp_body_open() polyfill and load_plugin_textdomain() (WordPress.org loads translations automatically).
* Maintenance: requires WordPress 5.8 and PHP 7.2; tested with WordPress 7.1 and PHP 8.5; license declared in the readme.

= 1.2.2 =
* Tested with PHP 8.0 and 8.1.

= 1.2.1 =
* Fix minor WP compatibility issue: wp_body_open().

= 1.2 =
* Enhancement: Allow themes to override plugin templates
* Maintenance: Add wp_body_open() template tag
* Security: Update Lodash version

= 1.1.5 =
* Updated code to meet coding standards.

= 1.1.4 =
* Added support for language translations.
* Bugfix for template context. Prevent assigned template from being used on archive pages where the first page is using the Blank Slate template.

= 1.1.3 =
* Removed old approach that is only supported in WordPress version 4.6 and older.
* Updated code for better integration with the pro version.
* Updated code to better adhere to WordPress coding standards.
* Tested in WordPress 5.0.

= 1.1.2 =
* Showing title for themes that don't support title-tag

= 1.1.1 =
* Template that is loaded now loads viewport correctly

= 1.1 =
* Fixes where it will work with WP 4.7.0

= 1.0 =
* Initial release
