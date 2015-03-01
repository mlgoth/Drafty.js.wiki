Drafty.js is JavaScript to save and restore draft versions of HTML text input fields. The included AJAX backend-script (backdraft-mysql.ajax.php) allows for saving draft data to a MySQL database, but it's easy to roll your own AJAX backend for any storage in any language you want.

The Drafty.js functionality allows for text input by the user to be transparently backed up on a remote server guarding the input against browser and OS crashes, user clumsiness, power failures, flooding and nuclear strikes.

Think Evernote Note History meets the draft feature in the Gmail web app.

Online Drafty.js demo is almost up - http://www.gyzzz.eu/drafty-js/ - if it doesn't work, try again after the weekend after I put some finishing touches to it :-)

This is the included demo-drafty.html page in action.

## Features ##

* Save drafts automatically every N seconds in the background
* Save drafts programmatically from JS by calling Drafty.save_draft()
* Let user save drafts manually with a button invoking save_draft()
* Each draft can have as many or as few generations as you need - Drafty can keep track of multiple draft versions
* User can restore any draft version from the existing drafts any time
* Support for multiple website users - their drafts are kept seperate

## Future features ##

* Support saving multiple HTML input fields as a single draft (forms)
* Support for drafts for other types of input fields, such as select-lists and radio buttons
* Autosave when user is idle/not typing in order to be more unobtrusive
* Support for UTF-8 - only ISO-8859 is known to work currently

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
