## Description:

This is one of the bigger modules that RaidOps addon provides. Using addon channels it sends and gathers information about an auction.

It can be accessed by:
* /nb slash command.
* From Hub window.
* From Main window.
* Directly from Master Looter window.
 * It'll automatically add auction for item selected in ML window.

#### Loot council:

This can be used by Loot Council without much of an issue , there will be separate addon after drop 5 hits. All you have to do right now is to add all players from raid to the EPGP roster.

#### Raid members:

Raid members **are required** to download client addon that is RaidOps Member Module. Without it there will be nothing to interpret incoming messages.

#### How does it work:

Let's say that item X has just dropped , you are the master looter and want to distribute this item. In default ML window there's new button "Network Bidding" next to the "Assign" one. Select X and press it. Window with auction for this item will be created .  Upon start all raid members will have a window informing about auction length , and options from which they can choose. As responses start appearing , bidders are arranged in tiles and groupped by their choice. Select the winner , press assign button and you are done.

More elaborate description and setup can be found [here](network bidding setup).

#### Options:

* Auction length in seconds.
* Whitelist assistants.
 * Add/Remove assistants.
* Guild channel
* Close auction on assign
* Notify raid about auction start.
* Custom Labels
 * You can customize 3 out of 4 labels (4th is Pass).
  * Enable/Disable
  * Change text that will appear
* You can check who has the addon installed.

## Screenshots:
![](http://i.imgur.com/Xb9BuA7.png)