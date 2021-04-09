# Workflow 
Workflow should probably follow the order below:

## binsync configuration
First, the user should open a binary in their decompiler of choice. Once opened, they should use a binsync plugin to select a repo to use as the binsync repo. 

![](./sync_1.png)

This repo should be a git repo that you have write access to with SSH. 

![](./sync_2.png)

## Syncing Edits

Next, a user should select a function they care about and sync the changes:
(shown as "pull" in this prototype)

![](./sync_3.png)

You can pull your own edits, since it is not saved as an idb or adb, from the current repo. You can also pull edits from others on functions and see changes.

## Auto Syncing Edits

Next, a user should select a function they care about and **auto** sync changes. As discussed before, changes will be synced every 30 seconds until a local change occurs. This should be togglable on a function level:

![](./sync_4.png) 

(shown as "auto pull" in this prototype)

## Merging syncs

If a user syncs a function, and there are conflicts, the user should manually specify what not to delete. This has yet to be implemented.

## Auto Saving

Like Google Docs, the user should never have to explicitly "save", as the binsync plugin will update the GitHub repo instantly as you make changes and push every 30 seconds to the users branch. As a note, each user will have their own branch. When the user goes to close the program, a final push should be done. This has yet to be implemented. 