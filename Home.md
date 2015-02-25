Drafty.js is JavaScript, PHP and HTML/CSS to save and restore draft versions of HTML text input fields. The included AJAX backend-script (backdraft-mysql.ajax.php) allows for saving and restoring the draft data in a MySQL database, but it's easy to roll your own AJAX backend for any database in any language you want.

## Features ##

* Save drafts automatically every N seconds in the background
* Save drafts programmatically from JS by invoking Drafty.save_draft()
* Let user save drafts manually with a button invoking save_draft()
* Each draft can have as many or as few generations as you need
* User can restore any draft version from the existing drafts any time
* Support for multiple website users - their drafts are kept seperate!

## Future features ##

* Save/handle forms - multiple HTML input fields - as a single draft
* Support for drafts for other types of input fields, such as <select> and radio buttons
* Autosaving when user idles in order to be more unobtrusive
* Support for UTF-8 (only ISO 8859 is known to work currently)

## Details ##

Object properties and methods

Drafty.saving_cb
Drafty.ajax_url

constructor()
save_draft()
restore_draft()

* 