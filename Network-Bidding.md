#Network Bidding

#### Network Bidding is gui based loot distribution method where raid members are given an auction window with a few choices, their choices are sent back to the Master Looter groupped by player's choice and sorted by PR value and Votes.Master Looter will see what the player's current item is and the last item that player won.

#### Raid members have to install this [addon](https://github.com/Mordonus/RaidOps/wiki/RaidOps-Member-Module).

#### I strongly recommend testing this before a raid to get a hang of it.

#### Main gui can be accessed via main Hub or by clicking with RMB on the special button added to ML addon.

![](http://i.imgur.com/7wc5Vut.png)
___
#### Possible choices:
![](http://i.imgur.com/JMc825H.png)

___
Right now the first part of this module is released ; that means One ML per raid configuration , the configuration where you can add multiple MLs(who can vote for players) is coming soon.
___

##### Step By Step Explaination
## Make sure that both you and other players are on teh same [channel](https://github.com/Mordonus/RaidOps/wiki/Network-Bidding-Settings#channel-name-is-crucial-part-hereyou-can-type-here-whatever-you-want--just-make-sure-that-all-you-raid-members-in-raidops-member-module-have-the-same-thing-as-you)!
###### 1.Item Drops
Given the ML window you need to press with Right Mouse Button (an item needs to be selected) on the button "Chat Bidding/Network Bidding" under default assign button.
###### 2.Gui Appears
For each auction another tab is prepared so multiple auctions can be running at the same time.All you need to do is to press button "Start"
###### 3.Auction starts
Now ,addon sends to every raid member request to make choice whether they _Need , Greed , Pass_ an item  or _they think that this is a slight upgrade_.Upon making their mind the return message is sent back to ML.
###### 4.Receiving responses
As soon as responses start flowing the big empty window will populate with tiles containing player's choice class and name.Please note that player has to be in database.
#![](http://i.imgur.com/qnK7YuZ.png)
###### 5.Selecting Tile
If you click on tile The window on the right will populate and present player's PR currently equipped item and last item won.Now you can assign an item to the player.
###### 6.Assigning
If you decided who will get this item just press assign button under detailed inf container.Now two things can happen: Either it will be sent to player or the ML window will popup with selected both item and player waiting to press "Assign" , depending on what you have opted for in [settings].

___
#### Can be configured via wrench button that leads to the [Network Bidding Settings](https://github.com/Mordonus/RaidOps/wiki/Network-Bidding-Settings)