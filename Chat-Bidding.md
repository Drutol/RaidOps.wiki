# Chat Bidding

###The first part of bidding module, and obviously it depends on chat.

![](http://i.imgur.com/H3Phd5P.png)

___
#### Settings:
##### Minimum Bid - Every Bid made has to be higher than this value. Can be set automatically if you have enabled [Set BidMin Values](https://github.com/Mordonus/RaidOps/wiki/DKP-EPGP-Manager-Settings#set-bidmin-values---whenever-you-start-a-chat-bidding-for-certain-item-type-a-bidmin-value-of-this-auction-will-be-automatically-set-to-the-one-filled-herepress-the-wrench-button-to-configure-fixed-prices)
##### Final Countdown - Value in seconds which describes the time until the auction will end after stopping the auction.
##### Minimum OverBid - Every Bid made has to be higher than the last highest bid + this value.
##### Spend one more - The winner will pay the value of the 2nd highest + 1.
___
#### Modes:
##### DKP bidding comes in two variations : hidden which takes place through whispers and open on party channel.
##### Roll bidding also has two options : pure which just takes the roll value from (1-100) range and modified which adds on top of the roll X% of players DKP.
##### EPGP bidding is the most simplistic one; players just whisper !bid or !off and they are sorted by their PR value. More advanced implementation can be found in [Network Bidding](https://github.com/Mordonus/RaidOps/wiki/Network-Bidding).
___
#### Bidding:
##### DKP Bidding:
###### Player who wants the item simply writes to you the amount of DKP he is willing to spend. If he wants this item for offspec (and offspec is enabled) he writes !off.
##### Roll:
###### Player just types /roll.
##### EPGP Bidding:
###### Player type !bid or !off for offspec.
