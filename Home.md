Drafty.js is JavaScript to save and restore draft versions of HTML text input fields. The included AJAX backend-script (backdraft-mysql.ajax.php) allows for saving draft data to a MySQL database, but it's easy to roll your own AJAX backend for any storage in any language you want.

The Drafty.js functionality allows for yet unsaved webpage input like <textarea> to be transparently backed up to a remote server safeguarding user input against browser and OS crashes, user clumsiness, power failures, flooding and nuclear strikes.

Think Evernote Note History meets the draft feature in the Gmail web app.

(Note to GitHub admins reading this wiki-page: Your wiki-editor could use an autosave function and I can recommend Drafty.js for this purpose :-)

## Features ##

* Save drafts automatically every N seconds in the background
* Save drafts programmatically from JS by calling Drafty.save_draft()
* Let user save drafts manually with a button invoking save_draft()
* Support saving multiple HTML input fields as a single draft by specifying a CSS class name
* Each draft can have as many or as few generations as you need - Drafty can keep track of multiple draft versions
* User can restore any draft version from the existing drafts as needed and browse the version history
* Support for multiple website users - their drafts are kept seperate
* Decent error checking, so that you don't have to code it

## Future features ##

* Proven support for UTF-8 - only ISO-8859 is tested
* Autosave when user is idle/not typing in order to be more unobtrusive
* Using HTML5 localStorage[] as an alternative storage method to the AJAX backend script
* Better error checking

## Demonstration ##

An online demonstration is available to try out Drafty.js:

   http://mlgoth.gyzzz.eu/drafty-js/

This is demo-drafty.html and backdraft-mysql.ajax.php in action.

## Installation ##

To get the demonstration page up and running with Drafty.js on your own site:

* Copy the Drafty.js GitHub files to somewhere within your webservers document root
* Copy mysql-setup.php-dist to mysql-setup.php and edit database name, login and password
* Create the sample drafts table:
    $ mysql mydatabase <table-drafts.sql
* Open demo-drafty.html in your HTML5-able browser and watch the magic

If magic does not surface with reasonable ease, feel free to contact me.

## Details ##

Object properties and methods

* Drafty.saving_cb
* Drafty.backend_url

* Constructor
* save_draft()
* restore_draft(genno)
* refresh_genlist()
* kill_all()
* autosave_setup(secs)

HTML ids and classes used

* #drafty-logpane
