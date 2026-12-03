# Coldbox v1.10.1

[![CI](https://github.com/mirucon/coldbox/actions/workflows/ci.yml/badge.svg)](https://github.com/mirucon/coldbox/actions/workflows/ci.yml) [![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fmirucon%2Fcoldbox.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fmirucon%2Fcoldbox?ref=badge_shield) [![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)

![coldbox-screenshot](/screenshot.jpg)

A beautiful blog-focused WordPress theme - Coldbox. It helps increase site traffic from Google and SNS. It is easy to customize, lightweight, SEO friendly, and quicker load. This theme is fully laid out with the Flexbox module, that is, it is really flexible.

**Contributors**: [@mirucon](https://profiles.wordpress.org/mirucon/)  
**Version**: 1.10.1\
**Requires at least**: WordPress 5.2
**Tested up to**: WordPress 7.1
**Requires PHP**: 7.4
**License**: GPL v2.0 or later  
**License URI**: http://www.gnu.org/licenses/gpl-2.0.html  
**Tags**: accessibility-ready, blog, one-column, two-columns, right-sidebar, left-sidebar, grid-layout, translation-ready, flexible-header, custom-background, custom-header, custom-colors, custom-menu, featured-images, post-formats, sticky-post, theme-options, editor-style, threaded-comments, custom-logo

See the demo: [https://coldbox.miruc.co/demo/](https://coldbox.miruc.co/demo/)

## Getting Started
If you switch from other theme to this theme, we recommend you to regenerate all of your thumbnails with the Regenerate Thumbnails plugin. It will create consistent sizes of your thumbnails, with the appropriate size for this theme.

If you start your WordPress life with this theme, then there's no need to regenerate thumbnails. The theme will automatically create the appropriate size of your thumbnail every time you set a new thumbnail image.

Then, go ahead to the Theme Customizer to customize the theme as you like. Sections whose name started with "Coldbox:" are the settings we have added for you to customize. Don't forget, there's also a section called Colors so you can customize some colors used in the theme.

See "About Coldbox" page after installing the theme :)

To get a bootstrap of child theme, visit the [Coldbox official site](https://coldbox.miruc.co/).

### Add-on Plugin
The official Add-on Plugin is now available. Download it from the WP.org plugin repository! [https://wordpress.org/plugins/coldbox-addon/](https://wordpress.org/plugins/coldbox-addon/)  

The optional Add-on provides:

* Social share buttons
* Automatic Open Graph tag output

## Theme Author information
The Coldbox theme is designed and created by mirucon  
WordPress.org Profile: [https://profiles.wordpress.org/mirucon/](https://profiles.wordpress.org/mirucon/)  
Twitter: [@mirucons](https://twitter.com/@mirucons)  


## Copyright
Coldbox WordPress Theme, Copyright 2018 Toshihiro Kanai.  
The Coldbox theme is distributed under the terms of GNU GPL.

### FontAwesome License
Font License - SIL OFL 1.1  
Code License - MIT License  
URL: http://fontawesome.io/license/  
Created by Dave Gandy  

### IcoMoon License
License - GPL / CC BY 4.0  
URL: https://icomoon.io/#icons-icomoon/  
Created by Keyamoon  

### Highlight.js License
License - BSD 3-clause License  
URL: https://highlightjs.org/  
Created by @highlightjs  

### PlaceFolder Camera Icon License
License - MIT License  
URL: http://ionicons.com/  
Created by @benjsperry

### TGM Plugin Activation License
License - GPL v2 or later\
URL: https://tgmpluginactivation.com/\
Copyright (c) 2011, Thomas Griffin

### CSS minifying function
License - GPL  
URL: https://github.com/GaryJones/Simple-PHP-CSS-Minification/blob/master/minify.php  
Created by Gary Jones

### Simple Icons (Feedly and Hatena Bookmark)
Source: https://github.com/simple-icons/simple-icons/tree/9.21.0\
License: CC0 1.0; see assets/icons/LICENSE.md.

## Changelog

1.10.1

* Removed outdated notices from the About Coldbox page
* Updated build and test dependencies

1.10.0

* Theme now requires WordPress 5.2 and PHP 7.4 or higher
* feat: Add Bluesky and Threads to Social Links
* feat: Add option to display Twitter as X on social links and share buttons
* feat: Open social links in a new tab by default, with an option to hide new-tab icons
* feat: Improve accessibility, keyboard navigation, focus styles, color contrast, and tooltips
* fix: Mobile menu cannot be reopened after closing
* fix: Custom site title font size overrides other Customizer styles
* Removed Skype from Social Links
* And some small bug fixes and improvements

1.9.5

* fix: Deprecated notices appeared in PHP 8.2 are now gone
* And small maintenances

1.9.4

* fix: Update dependency libraries (such as hightlight.js and Font Awesome) to latest

1.9.3

* fix: Adjust styling of in-post thumbnail

1.9.2

* feat: Support Max Mega Menu plugin 
* fix: Issue with the version name of upgrade notice is not shown correctly when using child theme
* fix: Back-to-top bottom is overlapping footer menu when footer menu is active

1.9.1

* feat: Added VK and Pinterest on the social link (Thanks [Asif](https://github.com/asifaziz1)!)

1.9.0

* feat: Better styling for Gutenberg Block Editor
* feat: New option for using "font-display: swap" on Google Fonts
  * This new option appears in the global settings
* feat: Show notifications when the theme has got updated or installed
* And some small bug fixes and improvements

1.8.4

* fix: Do not apply tablet/PC grid column setting to mobile

1.8.3

* fix: Do not enforce 100% grid width on mobile

1.8.2

* fix: Apply grid width for classes named post/page on mobile

1.8.1

* fix: Make the heading text for "Comments" translatable
* fix: Apply grid width for classes named post/page

1.8.0

* Theme now requires WP version 5.0 or higher
* fix: babel-polyfill is conflicting with Gutenberg or some other plugins

1.7.3

* feat: Don't open all the sub-menus when focused on menu item 
* fix: Menu items are not clickable when having more than two sub-menus in the same parent menu
* And small bug fixes


1.7.2

* fix: Center the feature photo in posts by default
* fix: Menu item is not closing when holding with mouse
* fix: Delete Google Plus things
* And small bug fixes

1.7.1

* Upgrade Slack icon to their new logo
* feat: Implement new social link for Telegram
* fix: JS notice when header menu doesn't exist
* And small bug fixes and performance improvements

1.7.0

* Added: New option to use custom font size for the site title
* Fixed: Alignment of footer sidebars
* Fixed: Alignment of social links widget on footer sidebars
* Updated: Font Awesome version 5.2 from 4
* Improved: Remove Icomoon icon fonts which included unused icons and replace with Simple Icons
* Improved: Replace icons in pseudo elements with span elements
* Improved: Use Webpack to compile theme stylesheet
* Improved: Bundle theme stylesheet, Font Awesome and Simple Icons into one CSS file for better performance

1.6.4

* Added: Footer widget areas
* Fixed: The user was able to navigate outside of modal even when it's active
* Fixed: Search form issue
* Fixed: JavaScript notice when no header menu present
* Fixed: Better HTML elements

1.6.3

* Fixed: Non-keyboard users friendly menu on mobile

1.6.2

* Added: New customizer option to change header menu color for mobile
* Added: Customizer validator to prevent PHP warnings
* Fixed: Aria-hidden attribute of nav toggle
* Fixed: Smooth scroll script intercepts any link with inline target
* Removed: Customizer option to use un-minified files

1.6.1

* Added: function to prevent the users from navigating outside of the search modal
* Fixed: the menu toggle is not working on mobile
* Fixed: HTML outline
* Improved: Not to use alt attribute inside of block link

1.6.0

* Added: Webpack modules
* Added: New customizer option to only hide the site title/description
* Improved: Replaced all jQuery codes with native JavaScript
* Improved: Accessibility items
  * Added: Corresponding form labels
  * Added: Skip to content link
  * Added: Close menu link at the end of menu on mobile
  * Added: Corresponding ARIA landmark
  * Added: Fallback text for icons
  * Fixed: HTML outline
  * Improved: Color Contrasts
  * Improved: Styling on :focus
* Improved: Redesign back to top icon
* Improved: Archive page design when no results found
* And includes many small bug fixes and improvements

*See [CHANGELOG.md](/CHANGELOG.md) to see all the releases*

## Maintenance

See [MAINTENANCE.md](MAINTENANCE.md) for current scope, build, tests and publication boundaries.

Simple Icons (Feedly and Hatena Bookmark)
Source: https://github.com/simple-icons/simple-icons/tree/9.21.0
License: CC0 1.0; see assets/icons/LICENSE.md.
