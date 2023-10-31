Drafty.js is JavaScript to save and restore draft versions of HTML text input fields.

The included AJAX backend-script (backdraft-mysql.ajax.php) allows for saving draft data to a MySQL database, but it's easy to roll your own AJAX backend for any storage in any language that you want.

Drafty.js allows webpage input fields like `<textarea>` to be transparently backed up to a remote server safeguarding unsaved user input against browser, tab and OS crashes, user clumsiness, power failures, et al.

Think Evernote note history meets the draft feature in the Gmail web app.

## Features ##

* Timed autosaves: Save a new draft automatically every N seconds in the background.
* Save drafts programmatically from JavaScript by calling Drafty.save_draft() or attach save_draft() to a button for manual user saves.
* Save multiple related HTML input fields as a single draft by specifying a CSS class name.
* Each draft can have as many or as few generations as wanted - Drafty.js can keep track of multiple draft versions.
* Users can restore any draft version from the existing drafts as wanted or browse the version list.
* Support for multiple website users - their drafts are kept separate.
* Decent error checking, so that you don't have to code it.

## Future features ##

* Proven support for UTF-8 - only Latin-1 (ISO-8859) is tested.
* Aim for autosaving when user is idle (not typing, window or tab backgrounded) in order to be more unobtrusive.
* Alternative storage: HTML5 localStorage[] for a less secure local storage media, but which does not rely on a backend script.
* Better error checking. Always a priority.

## Demonstration

An online demonstration is available to try out Drafty.js:

   http://drafty.line.pm/drafty-js/

This is demo-drafty.html and backdraft-mysql.ajax.php in action.

## Installation

To get the demonstration page up and running with Drafty.js on your own site:

* Copy the Drafty.js files from GitHub to somewhere within your webservers document root.
* Copy mysql-setup.php-dist to mysql-setup.php and edit database name, login and password.
* Create the sample drafts table:
    $ mysql mydatabase <table-drafts.sql
* To verify that MySQL access is working, you can run the backend script from the shell:
    $ php backdraft-mysql.ajax.php
  This will do some tests and output error messages, if anything is wrongly setup.
* Open demo-drafty.html in your HTML5-able browser and watch the magic.

If magic does not surface with reasonable ease, feel free to contact me.

## Details

[Interfacing with Drafty.js](Interfacing)

See demo-drafty.html for working HTML, CSS and JavaScript code providing a fairly full featured implementation of using Drafty.js.