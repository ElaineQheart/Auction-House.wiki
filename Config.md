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
The tax set is the amount of currency the player putting up the auction will not get when their auction is bought based on the price it is bought for.Example: If a player buys an item off the auction house for $1000 the player that put up the auction will get $990 if this value is set to **0.01**. Set this to **0** if you want to disable tax. This value must be a number. 

### auction-setup-time
This value is the time it takes after putting up an auction with /ah until it actually appears on the auction house in seconds. Set this to **0** if you want auctions to appear instantly when posted. This value must be a number.

### filler-item
This is the item used for the background of the **/ah** gui. You can see which slots of the **/ah** gui count as a background by doing **/ah** and the slots with black stained glass pains count as backgrounds if the item has not been changed. Set this to **AIR** if you want the background item to be air. This value must be valid Bukkit Material. See https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html for a list of valid items.

**Page WIP**