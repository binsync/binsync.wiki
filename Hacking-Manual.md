# Hacking Manual 
In this manual, I go over some of the larger infrastructures of BinSync. If you have not yet read the user Manual for BinSync, then you should go read it now to have a high-level understanding of how to even use BinSync and what it offers. 

## Architecture Overview
You can consider that BinSync is split into three pieces:
1. [BinSync Core](https://github.com/angr/binsync/tree/master/binsync), which deals with Git operations, storing user changes, and filesystem operations
2. [BinSync Common](https://github.com/angr/binsync/tree/master/binsync/common), which deals with UI and Core Interfaces reused in most Plugins
3. [BinSync Plugins](https://github.com/angr/binsync/tree/master/plugins), this is where decompiler-specific artifact getting/setting is done. Note: UI is done in BinSync Common

To make things easy to understand, let's talk about how changes are detected and reflected in the remote BinSync repo.
Each plugin comes with a [Controller](https://github.com/angr/binsync/blob/37aee8b6c891973944d983c7cd138d6e6ff742af/binsync/common/controller.py#L121) class that is a child of the Controller class in BinSync Common.

The Controller in each plugin is usually running three threads:
1. Updater Thread (daemon): git pull/push every S seconds; updates UI data shown; does jobs 
2. UI Thread: contains the Control Panel UI and sends signals back to the updater for a new job 
3. Decompiler Main Thread: thread where the actual decompiler UI is running, never want to stall this




