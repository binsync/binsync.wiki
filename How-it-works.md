# How it works
## Background
binsync's purpose is based around two fundamental ideas:
1. Databases produced by decompilers should be shareable across all decompilers for shared reversing
2. Collaborating on reversing a target should be non-obtrusive: only share what you want!

## Underlying Mechanics
To address `1`, we record changes in a readable format, `toml`, and track changes to high-level things with low-level correspondence. Currently, that is:
* stack variable names & types
* comments
* function names
* struct data

We will refer to the above as **sync-objects** from now on. Each sync-object is tied to a function address; the exception being structs. Within each function, each variable is tied to a stack offset as is the comments tied to a function offset address. In this way, we can easily call decompiler specific api to update the high-level constructs described through sync-objects. We call specific apis in each decompiler through [plugins](#plugins).

To make things non-obtrusive, we implement `2` through git. The idea here is you only sync changes to the above sync-objects if you want them from other users. Things are not automatic unless you mark them for auto-syncing. In this way, you are never forced to have the changes other users may have made to their database unless you think it's good. 

Under the hood, we use git to make a branch for each user working on the protect and pull changes on the branches periodically (currently 30 seconds). If the user wants to sync a specific function from a specific user, then we perform a merge on the two branches and store it in the current user's branch. More on merging next. 

## Merging [yet to be implemented]
On the idea of merging, we also consider what to do when there are conflicts of changes on a function. Say, for instance, a user has changes on a function but also wants to pull changes from another user without destroying _everything_ they did in their function. This constitutes a need for **manual** merging. 

Like git, the user trying to merge will need to identify which sync-objects they want to keep and which they want to get rid of. 

## Auto Syncing [yet to be implemented]
Auto syncing goes hand-in-hand with merging. Many users will want to auto-sync, or get the changes every so many seconds, from a specific user. To deal with this, we will sync over the data from the specified user every 30 seconds *until* the first local change to the auto-sync set function. After the first local edit, auto-syncing will be turned off until a merge is done and the auto-syncing is re-toggled. 

## Plugins
To fully accomplish `1`, we need to implement specific syncing updates and UI through decompiler plugins. Currently we support:
* angr-management
* IDA Pro
* Binary Ninja

But we would also love to support `Ghidra`. For a plugin to be successful it needs to give the user:
1. access to selecting function addresses through UI
2. api to update stack variable names and types
3. api to update comments in functions
4. api to update function names

See the [binsync/plugins](https://github.com/angr/binsync/tree/master/plugins) folder to get a better idea of how these are implemented. 
