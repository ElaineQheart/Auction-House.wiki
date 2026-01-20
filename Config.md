Configuring the Auction House plugin is relatively simple. Each aspect of the plugin you can configure will be listed here with short descriptions of what each configuration does. 
# config.yml

_[Raw default config.yml file:](https://raw.githubusercontent.com/ElaineQheart/Auction-House/refs/heads/master/src/main/resources/config.yml)_
```
tax: 0.01                                   # 1% tax
auction-setup-time: 30                      # the time it takes to put an item on auction
filler-item: "BLACK_STAINED_GLASS_PANE"
default-max-auctions: 10
sold-message: true                          # send a message to the player when one of their auctions is sold
auto-collect: false                         # automatically gives the money to the player when an auction is bought and removes it from the ah
partial-selling: false                      # allows players to select the amount of items they want to buy of an auction
admin-permission: "auctionhouse.moderator"
display-update: 20                          # 20 ticks = 1 second, how frequently the item displays are updated; can be set to 1 for instant updates
auction-announcements: true                 # announce when someone puts an item on auction (players can toggle this with /ah announce)
bin-auctions: true                          # BIN = Buy It Now [/ah sell <amount>]
bin-auction-duration: 172800                # the time an auction lasts in seconds (60*60*48 = 172800)
min-bin: 1                                  # the minimum sell price
bid-auctions: true                          # enables actual auctions by typing [/ah bid <amount>]
bid-auction-duration: 7200                  # the time a bidding auction lasts in seconds (60*60*2 = 7200)
min-bid: 1                                  # the minimum bid price
last-bid-extra-time: 60                     # if the auction time is less than this when a bid is placed, it's set to this
bid-increase-percent: 25                    # how much each bid has to increase at least
```
### tax
The tax set is the amount of currency the player putting up the auction will not get when their auction is bought based on the price it is bought for. Example: If a player buys an item off the auction house for $1000 the player that put up the auction will get $990 if this value is set to **0.01**. Set this to **0** if you want to disable tax. This value must be a number. 

### auction-setup-time
This value is the time it takes after putting up an auction with /ah until it actually appears on the auction house in seconds. Set this to **0** if you want auctions to appear instantly. This value must be a number.

### filler-item
This is the item used for the background of the **/ah** gui. You can see which slots of the **/ah** gui count as a background by doing **/ah** and the slots with black stained glass pains count as backgrounds if the item has not been changed. Set this to **AIR** if you want the background item to be air. This value must be valid Bukkit Material. See https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html for a list of valid items.

### default-max-auctions
This value is the default max auctions a play my have up at a time if they do not have any permissions that gives them more. (See [permissions.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#permissionsyml)) This value must be a integer number.

### sold-message
Whether or not to send messages to the player that put up the auction when their auction gets sold. This value must be true or false. True means a sold message will be sent, false means it will not be and for players to know if their auction is sold they will have to check their auctions.

### auto-collect
If set to true then players will automatically get their money from sold auctions automatically, if false they will have to claim it from the sold message or by viewing their auctions. This value must be true or false.

### partial-selling
If set to true players will be able to buy certain amount of an item from bin auctions. If set to false players can only buy the entire stack of the auction. This value must be true or false.

### admin-permission
The permission name for admin commands. (See Commands & Permissions). This value must be a string.

### display-update
The interval in ticks between item display updates. This value must be a integer. Set to 1 for instant display but this can affect server performance. Value of 20 recommended.

### auction-announcements
Set to true to enable a message that is sent to all players when an auction is posted. Players can toggle this with /ah announce if they don't want to see the message only when the value is set to true. This value must be true or false.

### bin-auctions
Set to true to enable bin auctions which can be made with /ah sell <price>. Set to false to not allow bin auctions on your server. If bid and bin auctions are disabled players can not put items on the auction house. This value must be true or false.

### bin-auction-duration
The default duration in seconds of bin auctions if the player posting the auction has no other permission to increase this value. (See [permissions.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#permissionsyml)) This value must be an integer.

### min-bin
The minimum price a player can sell/bin an item on the auction house for. This value must be a number.

### bin-auctions
Set to true to enable bid auctions which can be made with /ah bid <price>. Set to false to not allow bid auctions on your server. If bid and bin auctions are disabled players can not put items on the auction house. This value must be true or false.

### bin-auction-duration
The default duration in seconds of bid auctions if the player posting the auction has no other permission to increase this value. (See [permissions.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#permissionsyml)) This value must be an integer.

### min-bin
The minimum starting price a player can post a bid auction for an item on the auction house for. This value must be a number.

### last-bid-extra-time
The time in seconds the remaining time a bid auction is set to if a player bids on the auction when the remaining time in less than this value. Example: If a player bids on a auction with 30 seconds left and this value is set to **60**, the remaining time of the auction will be set to 60 seconds. This value must be an integer.

### bid-increase-percent
The minimum a player can bid on auctions as a percentage based on the current bid price. Example: If the current bid of a bid action is $1000 and this value is set to **25**, a player must bid at least $1250 on the auction for it to be a valid bid. This value must be an integer.

### plugin-version
Don't change this value if it is in your config.yml file.

### currency-symbol
Old value for config.yml files generated on versions before [1.3.8](https://github.com/ElaineQheart/Auction-House/wiki/Update-Changelogs-History#138). Does nothing because this value was moved to messages.yml, can be deleted if you want.

# permissions.yml

_[Raw default permissions.yml file:](https://raw.githubusercontent.com/ElaineQheart/Auction-House/refs/heads/master/src/main/resources/permissions.yml)_
```
auction-slots:
bin-auction-duration:
bid-auction-duration:

#  auction-slots:
#    vip: 12
#    mvp: 15
#    custom.example.permission: 50
#  bin-auction-duration:
#    vip: 259200 # 3 days = 259200 seconds
#    mvp: 345600 # 4 days
#    custom.example.permission: 432000 # 5 days
#  bid-auction-duration:
#    vip: 10800 # 3 hours
#    mvp: 10800 # 3 hours
#    custom.example.permission: 86400 # 24 hours
```
The sudo text(lines starting with #) is an example of of a working permissions.yml file. The format for this file is as follows:
```
auction-slots:
  yourPermission: #
  yourPermission: #
  yourPermission: #
bin-auction-duration:
  yourPermission: #
  yourPermission: #
  yourPermission: #
bid-auction-duration:
  yourPermission: #
  yourPermission: #
  yourPermission: #
```
The permission name is the permission that you will use in your permissions plugin to give players. The permission is not "**auctionhouse.yourPermission**" unless that's what you set **yourPermission** too. The **#** must be a number for each value. For **auction-slots** the **#** represents the max number of auctions a player with this permission can have up at one time. For **bin-auction-duration** the **#** represents the number is seconds of a posted bid auction duration for players with that permission. For **bid-auction-duration** the **#** represents the number is seconds of a posted bid auction duration for players with that permission. If a player has none of these permissions they will use the values defined in [config.yml](https://github.com/ElaineQheart/Auction-House/wiki/Config#configyml).

# messages.yml
___WIP___

# layout.yml
___WIP___