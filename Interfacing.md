# Interfacing with Drafty.js #

# Drafty object constructor

# Object properties that can be overridden/changed

Drafty.saving_cb
Drafty.backend_url

# Object methods #

## save_draft()

## restore_draft(genno)

## refresh_genlist()

## kill_all()

## autosave_setup(secs)

## toggle_devmode()

# HTML id's #

## drafty-umsg

## drafty-genlist

## drafty-box

## drafty-logpane

# Classes #

## drafty-inputs

The default class to save drafts for, if no class or id is supplied to the constructor.
All HTML inputs to be saved as drafts should use this class.

## drafty-link

Styling for the restore-links in the genlist.
