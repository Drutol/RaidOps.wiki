## Desription

Chat bidding uses chat channels to collect players' bids.Can be accessed only by Right Clicking on Network Bidding button in Master Looter window.

#### How to use:

* Select an item in Master Looter widnow.
* Right Click on Network Bidding button.
* Select mode you want to start the auction in.
* Press start.
* Message will be broadcasted on selected chat channel.
* As bidders start bidding lists will populate with their names.
* You can click on list entry to select a winner.
* To end auction you can:
 * Press Assign button.
 * Press stop button.

#### Options

* Broadcast short messages
* Whisper responses instead of spamming /party or /guild

#### Modes

There are following modes:
* EPGP
* Pure Roll
* Modified Roll
 * X% of player's EP will be added to roll value.
* Open DKP
* Hidden DKP

EPGP and DKP auctions support offspecs.

___
##### EPGP

Available chat strings:
* !bid
 * Adds bid to the list , when typed again , bid will be removed.
* !off
 * When typed first it will create bid and add offspec flag , if bid already exists it will add or remove offspec flag from bid.

If bidder is bidding for offspec then his bid will be decreased by certain percentage that can be set in options.
___
##### Pure / Modified Roll

If player wants to participate they can just type /roll and their roll will be registered. Modified roll adds to roll value percentage of player's EP.

___
##### DKP

If player wants to place a bet , he needs to type the value of DKP they want to spend in chat channel.
By writing !off he adds offspec flag to his bid.

Open DKP means that bidding takes place in /party or /guild channel.
Hidden DKP bids are sent via /w to the Master Looter.
