Throughout this page `/auctionhouse` can be replaced with `/ah` and vise-versa.

# Permissions

## `auctionhouse.ah`
Access to the `/auctionhouse` command and the following sub-commands for those commands:
- `about`
- `bid`
- `sell`
This permission is given by default to all members.

## `auctionhouse.admin`
Access to the following sub-commands for `/auctionhouse`:
- `admin`
- `ban`
- `pardon`
- `blacklist`
- `reload`
- `summon npc facing`
- `summon display`
- `test saveitemtolayout.yml`

You can make your own permissions with the [permissions.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#permissionsyml) file for perks like more auction listings and increased bid and bin auction duration.

# Commands
- <> means the sub-command argument must be provided for the sub-command to work.
- [] means the sub-command argument is optional and the sub-command runs can run without it.

## `/ah`
Opens the auction house gui for players to browse auctions and manage their own actions. This command does nothing if run by the console.

## `/ah about`
Sends information about this plugin to the player that executed the command.

## `/ah sell <price> [amount]`
Sells the player's held item to the auction house as a bin auction with the price provided in <price>. If the `[amount]` value is provided then only the amount provided of the player is taken and sold from the players held item. `<price>` must be a whole number greater than 0 and `[amount]` must be a integer greater than 0. For the `<price>` you can also use K or M: `/ah sell 4.2k`. This command does nothing if run by the console.

## `/ah bid <price> [amount]`
Sells the player's held item to the auction house as a bid auction with the starting price provided in <price>. If the `[amount]` value is provided then only the amount provided of the player is taken and sold from the players held item. `<price>` must be a number value and `[amount]` must be a integer. This command does nothing if run by the console.

## `/ah admin`
This command opens the auction house gui with the ability to manually expire/take down auctions with a provided reason. This command does nothing if run by the console.

## `/ah ban <player> <time in days> <reason>`
This command prevents the provided player in `<player>` to not be able to create auctions for the time specified in `<time in days>` with the reason provided in `<reason>`. `<player>` must be a player, `<time in days>` must be an integer, and `<reason>` must be string.

## `/ah pardon <player>`
This command allows a previously banned player provided in `<player>` to be able to create auctions. `<player>` must be a player.

## `/ah blacklist <add/undo> <type> [text]`
This command can be used to add or undo a blacklisted item on the auction house. Blacklisted items cannot be posted on the auction house by players. Use `/ah blacklist add` to add a blacklisted item and use `/ah blacklist undo` to remove a blacklisted item. `<type>` can be `all`, `contains_lore`, `custom_model_data`, `exact`, `item_model`, `material`, or `name_contains`. `[text]` is the item information and is not required to be specified for `exact`, `material`, and `all` `<type>` values, if `[text]` is not provided the blacklisted item will be your held item. For other `<type>` values the `[text]` value must be a string that matches the item you want to blacklist or undo a blacklist based on the `<type>` value. The `[text]` value must be provided no matter the `<type>` value if you are using this command with the console or the command will not run. Using `all` as the `<type>` value will blacklist all items from being put on the auction house.

## `/ah reload`
This command reloads the plugin. Making changes to the plugin files requires this command to be run for the auction house to recognize them without restarting the server.

## `/ah summon npc facing <direction>`
This command summons an non-moving invincible villager that when right clicked opens the action house GUI. The `<direction>` value is the direction the NPC will face, this value must be `east`, `north`, `south`, or `west`. The NPC can be removed by left clicking on it in creative. This villager can not be summoned in areas where mob spawning is disabled with plugins like WorldGuard or EssentialsX Protect because it is a villager.

## `/ah summon display <type> <item rank>`
This command summons a auction display as seen in the image bellow that allows players to directly purchase or bid on the auction directly from the display by right-clicking the item. The `<type>` value must be `ending-soon` or `highest-price`. The `ending-soon` type will display the auction that is closest to expiring if the `<item rank>` value is set to 1. The `highest-price` value will display the most expensive auction if the `<item rank>` value is set to `1`. The `<item rank>` value for the `highest-price` `<type>` value will decide what rank of the highest price is displayed. For example if `2` is the value for `<item rank>` then the 2nd most expensive item on the auction house will be displayed if the `<type>` value is `highest-price`. For the `ending-soon` `<type>` value, `<item rank>` means the which rank of the closest to expiring on the auction house will be displayed. For example if `3` is the value for `<item rank>` then the 3rd closest item to expiring on the auction house will be displayed if the `<type>` value is `ending-soon`. The `<item rank>` value must be an integer. To delete this display, break any part of the display in creative with the `auctionhouse.admin` permission. The example bellow was made with the command `/ah summon display highest-price 2`.

<img width="355" height="355" alt="image" src="https://github.com/user-attachments/assets/5dcc4271-9d74-4e88-8174-02f528f6b51d" />

## `/ah test saveitemtolayout.yml`
This command will save your held item to the **layout.yml** file. This is useful if you want an item in the `/ah` gui to be a custom item. See [layout.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#layoutyml).