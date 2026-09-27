## 1.5.5
- added a bunch of scheduler fixes for Folia servers that shouldn't have any affect on other server loaders. If you still encounter any bugs on Folia or if there are any error messages in the console, don't hesitate to report them to me.
- added the option to play a sound when a player creates an auction (found in layout.yml)
- added '/ah sell 7b' for billions of coins

## 1.5.4
- fixed an issue that was posed on github where sometimes when collecting a sold bid auction, it would throw an error and you would not receive any money
- put a space before the [CLICK] in the message in chat
- ended bid auctions (bid auctions that somebody bought) now show a message that they are ended at the bottom (as it has always been supposed to be)
- adventureAPIMessages now load correctly without a second server restart when updating the version of the plugin 

## 1.5.3
- removed a System.out.println() from debugging
- fixed the latest issue on Github about the arrows to switch pages in the ah
(java.lang.IllegalArgumentException: fromIndex(105) > toIndex(0)) 

## 1.5.2
- added a warning message when the tax is below 0% or equal to 100% and above
- when no vault provider is found, it doesn't throw a huge error anymore
- changes in the config.yml are now reloaded before everything else when /ah reload is used (use-adventure-text-minimessages for example changes the behaviour of other messages)
- relocating dependencies (this should have been done right from the start)

## 1.5.1 (2)
- forgot some chat messages where the item name would be coloured or the text after an item would take on the colour of the item 

## 1.5.1
- fixed LayoutGenerator again. The BIN filter was missing. Made it so it automatically updates the layout.yml file when installing this or any future version of the plugin.
- added search support through chat for older minecraft versions. (The MenuType class was added in 1.21.1, which makes it possible to create an anvil GUI without using NMS)
- previously, if an item had a custom name that is not italic, it would still appear italic on item displays; fixed that.
- created a fallback method for getting an item name. This new method is used when the item name returns "Stone". This happens for example when using the RoseStacker plugin. 

## 1.5
- added full Folia server support
- fixed a small mistake in the LayoutGenerator.java: The golden carrot for your bids wasn't included in the my-ah-layout (letter 'd'). If you installed the last version of this plugin as the first one on your server, make sure to delete the layout.yml file so it can update itself.
- changed the item display system to be more robust. (updating item displays immediately on reload or when a new one is spawned; removing the item immediately when one is removed; automatically converting any old displays to the new data system; deal with displays in unloaded chunks) If you encounter any issues, please report them.
- removed task loops when opening the ah. Switched to a delayed task that keeps calling itself until no player views the inventory anymore
- when inspecting a shulker or a bundle in the cancel auction menu, it should now take you back from where you came if you go back (i.e. your auctions or the main ah)

## 1.4.10
- [technical] switched base 64 encoder to java, because SnakeYAML removed its Base64Coder class since version 2.3 

## 1.4.9
- added more stuff to be included in the log files other than item transactions:
  - setting up an auction
  - cancelling an auction
  - collecting an expired auction
  - collecting an admin expired auction
  - collecting an admin deleted auction

- a new log file is created when /ah reload is used; much like when the server is reloaded
- added actual item names to /ah search (for example "redstone repeater" instead of the item type which is "repeater")
- the item is now updating the time also in the cancelItemInventory
- tasks (updating items in real-time in the ah) now cancel themselves when no player is present. - In addition to when the inventory is closed (double check, because a task going on forever is fatal) 

## 1.4.8
- added /ah search
- you can now have a list of aliases for /ah instead of just one
- Changed the sound system to the new NamespacedKey system for future minecraft versions
- fixed console errors for minecraft versions 1.21 and 1.21.1 

## 1.4.7
- made it possible to reset the search without the need to right-click (when using geyser and bedrock version of minecraft). Just click on the paper on the left side of the anvil gui menu without typing anything

## 1.4.6
- fixed partial selling. It broke in version 1.4.4
- added maximum bid and bin price
- fixed issue with interacting with a paper item that is on the 3rd slot on the ah (when the layout was changed)
- fixed display item names being in capital letters bruh
- restructured parts of the codebase relating to operations that have to be saved persistently
- fixed a critical bug that led you duplicate items with partial selling

## 1.4.5
- bugfix: numbers over 1b were showed as 1e9 instead of 1,000,000,000
- the ah now stays open when buying an item
- added a slightly different message as auction announcement to distinguish between BIN and BID auctions.
- fixed a small bug when updating from an old version of the plugin: it would always put the currency symbol before the number instead of copying the old setting of the config over to the messages.yml file 

## 1.4.4
- fixed a typo in "ban-usage": It's supposed to be a § sign and not a $ sign.
- added PlaceholderAPI support (%auctionhouse_announcements% > "enabled" or "disabled" and %auctionhouse_active_auctions% > number of active auctions for the player)
- huge performance improvement by keeping the items that are on the ah in memory instead of deserializing them every time again
- made the item displays customizable (the tuff block, the signs and the glass)
- you can now put the currency symbol before the number in item displays
- the config.yml file now generates with comments, but only if the file doesn't exist yet
- added bundles view. Players can now look into bundles just like they can look into into shulkers
- fixed console showing an error message when reloading about the log file
- item displays are now only breakable when having the permission, being in creative mode and sneaking. A break-instruction message appears if you try to break the display while having the permission.

## 1.4.3
- added simple transaction logging [date, buyer, seller, item-name, amount, price, is-BID-auction]
- added [/ah help]
- auction master npc can't be picked up by using the [ClickVillagers plugin](https://modrinth.com/plugin/clickvillagers) anymore
- NPCs can't be removed by players who are only in creative mode anymore. You also need the moderator permission to do that.
- to summon a display, the surrounding blocks must now be air
- made the item displays more customizable in messages.yml
- added %price-trim% as a placeholder in the messages.yml file if you want to display "3.2K coins" instead of "3,200 coins"
- fixed an update problem from early versions of the plugin

## 1.4.2
- fixed miniMessages not working in item lore
- the maximum collect-sold-item value isn't capped at 21474836.47 coins anymore
- you can sell items now for more than 1 billion coins
- added support for multi-language item search through Locale-API ([https://www.spigotmc.org/resources/api-locale-api.105038//api-locale-api.105038/](https://www.spigotmc.org/resources/api-locale-api.105038/)). If installed, people can search item materials/enchantments in their own language that they have selected in their minecraft settings. Subject to change as I noticed that the plugin isn't updated anymore

## 1.4.1
- the plugin should now also work in versions prior to 1.21.5 

## 1.4
- added BID Auctions [/ah bid <amount>]
- minimum bin/bid price
- [/ah about]
- item_model and custom_model_data as further options to the blacklist
- you can now use %price% or %number% in the messages.yml file to specify if the currency symbol should be used in a message (please report messages I overlooked)
- the "Value with taxes: <number>" on the collect sold auction inventory now actually takes taxes into account
- optimized imports and removed unused dependencies
- made it possible to click your own items in the ah and cancel the auction that way
- restructured data files into a directory (dw, it automatically updates and moves the files)
- made the whole GUI data driven - customizable layout (change it in layout.yml)
- [/ah test saveitemtolayout.yml] to save the item in your main hand to the file, so you can have custom items (even with custom textures) in the auction house as buttons
- you can specify a decimal point now when you create an auction if you put a suffix like k or m: [/ah sell 1.2m]
- made all the sounds customizable in layout.yml
- the auction sort, order and BIN filter never reset, even if you close your inventory or the server reloads
- the pages number in the ah now starts from 1 and not 0

## 1.3.9
- added support for MiniMessages and Hex color coding. (adventure API) Notice that you can't have both the legacy color codes (§e) and the miniMessages (<yellow>text</yellow>) in the exact same string under messages.yml
- added auction announcements (can be disabled in the config) to send a message to all players who have it enabled when a new auction is set up (toggleable with "/ah announce")
- when an auction is sold while the player is offline and then rejoins (with auto collect enabled in the config) the player in the message in chat was the player itself and not the buyer's name; fixed that
- added a small delay to the sold message when a player joins, so the join messages comes after custom join messages
- made the color of the %price% configurable in messages.yml by moving the "currency:" option from the config.yml into there
- also moved "currency-before-number:", "format-numbers:" and "format-time-characters" from the config.yml into the messages.yml under "placeholders"

## 1.3.8
- fixed a duping glitch (how it worked: go to cancel an item, but stop on the confirmation inventory. Then another player buys that item. After that you cancel the auction and get the item too; same went for partially sold items)
- added the option to auto-collect purchased items - in the config.yml
- the arrows allowed to go to one more empty page if the first page was filled with items; fixed that
- made it possible to open a shulker box also when being in the inventory of your own auctions and int the item view inventory before the confirmation inventory
- when clicking in your inventory with the auction inventory open, the plugin doesn't think anymore that you're pressing the things in the auction
- small tweaks (like not playing a sound when clicking the arrows when the page isn't changed, adding the display-update in ticks to be customizable) 

## 1.3.7
- added a setting in the config.yml to enable to choose the amount you want to buy ("partial-selling")
- fixed canceling or deleting an auction by a moderator with /ah admin (Why did nobody notice that it broke 6 updates ago??!)
- admins can expire or delete their own auctions now with /ah admin
- made the cancel button in the item-buy-confirm inventory take the player back to the ah instead of closing their inventory
- pressing cancel instead of confirm when buying an item takes the player back to the ah instead of closing their inventory
- the sorting, search and page are conserved when clicking on an item or going to your own auctions and going back; not reset anymore

## 1.3.6
- added a shulker box sound when viewing a shulker box in the ah
- if you search for items, also shulker boxes that contain that item will be listed
- made an option in config.yml to put the currency symbol before the number (it's now possible to make it $4 instead of 4$)
- /ah sell <price> <amount>
- added a blacklist (/ah blacklist add <contains_lore|exact|material|name_contains>)
- made the item in the displays update not only when the material changes, but when anything of the displayed item is different

## 1.3.5
- fixed a small typo in messages.yml (it will only update if you delete the file; then it's recreated) (npc-usage: "/ah summon npc facing <direcction>")

**Older changelogs can be found at https://www.spigotmc.org/resources/auction-house.125238/updates.**