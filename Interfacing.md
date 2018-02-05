# Interfacing with Drafty.js #

## Drafty object constructor

var Drafty = function(draft_ident, html_id) {

Required arguments:
   draft_ident :+1: 

Uniquely identifies this particular draft - used as key in SQL db and localStorage[] to keep the drafts saved on this page separate from drafts on other pages.

Optional arguments:
   html_id     : HTML id or class of input field(s) to save as drafts


## Object properties that can be overridden/changed

### Drafty.saving_cb

### Drafty.backend_url

If using a backend script to save drafts, this is the URL for it. Defaults to 'backdraft-mysql.ajax.php' - replace as needed after object construction.

### umsgs

English texts for the messages that Drafy.js outputs to #drafty-umsgs. Override these to support other languages.

## Object methods

### set_userid(userid)

If your code supports multiple users, then you need to let Draft.js know about it by calling this after object creation with a numeric or alphanumeric userid.

### save_draft()

Save draft version of the input field(s) specified when constructing the Drafty.js object.

### restore_draft(genno)

### refresh_genlist()

### kill_all()

### autosave_setup(secs)

### toggle_devmode()

# HTML id's #

## drafty-box

This element contains draft-genlist and can be hidden initially. A header may be defined before drafty-genlist.

## drafty-genlist

Drafty.js updates this element with HTML to show the user the current list of saved drafts.

## drafty-umsg

## drafty-logpane

# Classes #

## drafty-inputs

The default class to save drafts for, if no class or id is supplied to the constructor.
All HTML inputs to be saved as drafts should use this class.

## drafty-box

## drafty-link

Styling for the restore-links in the genlist.
