Throughout this page **/auctionhouse** can be replaced with **/ah** and vise-versa.

# Permissions

## auctionhouse.ah
Access to the **/auctionhouse** command and the following sub-commands for those commands:
- about
- bid
- sell
This permission is given by default to all members.

## auctionhouse.admin
Access to the following sub-commands for **/auctionhouse**:
- admin
- ban
- pardon
- blacklist
- reload
- summon
- test

You can make your own permissions with the [permissions.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#permissionsyml) file for perks like more auction listings and increased bid and bin auction duration.

# Commands
- <> means the sub-command argument must be provided for the sub-command to work.
- [] means the sub-command argument is optional and the sub-command runs can run without it.

## /ah
Opens the auction house gui for players to browse auctions and manage their own actions. This command does nothing if run by the console.

## /ah about
Sends information about this plugin to the player that executed the command.

## /ah sell <price> [amount]
Sells the player's held item to the auction house as a bin auction with the price provided in <price>. If the **[amount]** value is provided then only the amount provided of the player is taken and sold from the players held item. **<price>** must be a number value and **[amount]** must be a integer. This command does nothing if run by the console.

## /ah bid <price> [amount]
Sells the player's held item to the auction house as a bid auction with the starting price provided in <price>. If the **[amount]** value is provided then only the amount provided of the player is taken and sold from the players held item. **<price>** must be a number value and **[amount]** must be a integer. This command does nothing if run by the console.

## /ah admin
This command opens the auction house gui with the ability to manually expire/take down auctions with a provided reason. This command does nothing if run by the console.

## /ah ban <player> <time in days> <reason>
This command prevents the provided player in **<player>** to not be able to create auctions for the time specified in <time in days> with the reason provided in <reason>. <player> must be a player, <time in days> must be an integer, and <reason> must be string.

## /ah pardon <player>
This command allows a previously banned player provided in **<player>** to be able to create auctions. <player> must be a player.

## /ah blacklist <add/undo> <type> <text>
This command can be used to add or undo a blacklisted item on the auction house. Blacklisted items cannot be posted on the auction house by players. Use **/ah blacklist add** to add a blacklisted item and use **/ah blacklist undo** to remove a blacklisted item. **<type>** can be **all**, **contains_lore**, **custom_model_data**, **exact**, **item_model**, **material**, or **name_contains**. **<text>** is the item information and is not required to be specified for **exact**, **material**, and **all** **<type>** values, if **<text>** is not provided the blacklisted item will be your held item. For other **<type>** values the **<text>** value must be a string that matches the item you want to blacklist or undo a blacklist based on the **<type>** value. The **<text>** value must be provided no matter the **<type>** value if you are using this command with the console or the command will not run. Using **all** as the **<type>** value will blacklist all items from being put on the auction house.

## /ah reload
This command reloads the plugin. Making changes to the plugin files requires this command to be run for the auction house to recognize them without restarting the server.

## /ah summon <display/npc> <ending-soon/highest-price>
_WIP_