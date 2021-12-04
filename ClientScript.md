
# ClientScript

## What is it?

ClientScript is a feature of [EssentialClient](https://github.com/senseiwells/EssentialClient) what allows you to write
scripts for the client directly into Minecraft. It extends [Arucas](https://github.com/senseiwells/Arucas) which is
an interpreted language, with very similar syntax to Java using Java as it's host language,
[Arucas](https://github.com/senseiwells/Arucas), has the core functionality of a programming language and ClientScript
adds all the Minecraft functions.

The main purpose of this feature is to make automating the player easier without having to use any external programs or
macros, and without having to create a whole mod for simple tasks.

## How do you use it?

You must have [EssentialClient](https://github.com/senseiwells/EssentialClient) installed, then after you have booted the
game, you can navigate to the Essential Client Menu. Once you have opened this menu there will be an option to open your script file (in the bottom right), this will open a prompt asking you what program to open the file with, open it with any text editor (Visual Studio Code has syntax [highlighting support](https://cdn.discordapp.com/attachments/559400132710236160/902875232640061470/arucas.zip)). You can also
change the current Script file that you open, and run by changing the `clientScriptFilename` in the Client Rules Menu.
ClientScripts are stored in `.minecraft/config/EssentialClient/Scripts`.

In game, you can navigate to controls and bind `Client Script` to a keybind. Once you press this key in game the script will execute, if the script fails it will notify you in game, and will give you an error of why it failed making debugging convenient.

# What's available in the language?

To see what's avaiable in this language please visit the [Arucas Wiki](https://github.com/senseiwells/Arucas/wiki/Arucas), this contains all the information you need about the base language, variable types, keywords, and syntax, and built in functions. Here you will be able to find some example scripts, showing what you are able to do with the base language.

ClientScript then adds ontop of this language more functions that allow you to control Minecraft. The information about what ClientScript adds is listed below...  

## New Variable types:
ClientScript adds some new variable types for use in Minecraft.

`MinecraftClient` - The general MinecraftClient instance

`World` - The world that is/was loaded in Minecraft

`Entity` - An entity in Minecraft

`LivingEntity` - A living entity in Minecraft

`OtherPlayer` - A player that is not the main player

`Player` - The main player

`Block` - A block in Minecraft

`ItemStack` - An item in Minecraft

`Screen` - A screen instance

## General Minecraft Functions

These are functions that hook into the Minecraft client allowing you to create code for the game!

### `getMinecraftClient()`

- This will return the MinecraftClient instance, this is the basic function that allows you to get other things inside Minecraft
- Returns - MinecraftClient: the minecraft client
- Example: `getMinecraftClient();`

### `hold()`

- This stops the script from terminating when it finishes executing
- Example: `hold();`

### `schedule(milliseconds, function)`

- **This function is deprecated and you should use **`runThreaded(function, list)`**  instead**
	- an example of how to recreate schedule can be found in the example code section in the Arucas Wiki
- This schedules a function to be run after a set amount of time. 
- Parameters - Number, Function: The first is the number of milliseconds, second is the function you want to run

## MinecraftClient Member Functions

These are functions that are linked directly into Minecraft and allow you to manipulate and get information from the game.

### `MinecraftClient.getPlayer()`

- This gets the current player on the client
- Returns - Player: the main player
- Example: `getMinecraftClient().getPlayer();`

### `MinecraftClient.getWorld()`

- This gets the current world that the client is in
- Returns - World: the current world
- Example: `getMinecraftClient().getWorld();`

### `MinecraftClient.itemFromString(itemName)`

- This gets an ItemStack from a string name
- Parameter - String: the name of the item
- Returns - ItemStack: the itemstack representation of the string
- Throws: `"Invalid identifier name"`
- Example: `getMinecraftClient().itemFromString("diamond_pickaxe");`

### `MinecraftClient.blockFromString(blockName)`  

- This gets an Block from a string name
- Parameter - String: the name of the block
- Returns - Block: the block representation of the string
- Throws: `"Invalid identifier name"`
- Example: `getMinecraftClient().blockFromString("grass_block");`

### `MinecraftClient.entityFromString(entityName)`

- Tgus gets an Entity from a string name
- Parameter - String: the entity representation
- Returns - Entity: the entity representation of the string
- Throws: `"Invalid identifier name"`
- Example: `getMineraftClient().entityFromString("zombie_villager");`

### `MinecraftClient.addGameEvent(eventName, function)` 

- This allows you to add events with a function instead of declearing an event
- Parameters - String, Function - name of the game event, any function that you want to execute on the event, this function must also have the correct parameters, see [Events](#events) for more info 
- Returns - Number: the eventId for that eventName, this can be used to remove a game event
	- Examples: `3`, `14`, `54`
- Throws: `"The event name must be a predefined event"`
- Example: 
```kt
client = getMinecraftClient(); 
client.addGameEvent("onClientTick", fun() { 
	client.getPlayer().message("client tick"); 
});
```

### `MinecraftClient.removeGameEvent(eventName, eventId)`

- This allows you to remove a game event function from running
- Parameters - String, Number: name of the game event, the event id of the event to remove
- Throws: `"The event name must be a predefined event"`, `"Invalid eventId"`
- Example: `getMinecraftClient().removeGameEvent("onClientTick", 1);`

### `MinecraftClient.removeAllGameEvents()` 

- This removes all game events from running
- Example: `getMinecraftClient().removeAllGameEvents();`

### `MinecraftClient.addCommand(commandName, arguments)` 

- This allows you to register your own command in the game
- Parameters - String, List: the name of your command, a list of lists, the nested lists are the suggested arguments for that position
- Throws: `"You must pass in a list of lists as parameter 2 for addCommand()"`
- Example:
```kt
client = getMinecraftClient();
client.addCommand("mycommand", [
	["foo", "bar"],	// Argument 1
	["1", "2", "3"]	// Argument 2... etc.
]);
```

### `MinecraftClient.pressKey(key)` 

- This allows you to simulate a key press inside of Minecraft, this will only press the key down
- Parameter - String: the key you want to press
- Throws: `"Tried to press unknown key"`
- Example: `getMinecraftClient().pressKey("p");`

### `MinecraftClient.releaseKey(key)` 

- This allows you to simulate a key release inside Minecraft, this is useful for keys that only work on release. For example: `f3`
- Parameter - String: the key you want to press
- Throws: `"Tried to press unknown key"`
- Example: `getMinecraftClient().releaseKey("f3");`

### `MinecraftClient.holdKey(key, milliseconds)` 

- This allows you to simulate a key being held inside Minecraft, this will press, and release the key
- Parameters - String, Number: the key you want to hold, the number of milliseconds you want it held for
- Throws: `"Tried to press unknown key"`
- Example: `getMinecraftClient().holdKey("w", 2000);`

### `MinecraftClient.screenshot()`

- This allows you to take a screenshot of the game
- Example: `getMinecraftClient().screenshot();`

### `MinecraftClient.playSound(soundName, volume, pitch)`

- This allows you to play a sound around the player
- Parameters - String, Number, Number: the name of the sound you want to play (list of sounds [here]()), the volume of the sound, the pitch of the sound
- Throws: `"Invalid identifier name"`
- Example: `getMinecraftClient().playSound("entity.lightning_bolt.thunder");`

### `MinecraftClient.clearChat()`

- This allows you to clear the chat hud
- Example: `getMinecraftClient().clearChat();`

### `MinecraftClient.getLatestChatMessage()` 

- This returns the latest chat message
- Returns - String: the latest chat message
	- Example: `"<senseiwells> o/"`
- Example: `getMinecraftClient().getLatestChatMessage();`

### `MinecraftClient.isInSinglePlayer()`   

- Determines whether the players is in a singleplayer world
- Returns - Boolean: whether the player is in singleplayer
- Example: `getMinecraftClient().isInSinglePlayer();`

### `MinecraftClient.getServerName()`

- This gets the current connected server's name that is set in the multiplayer screen
- Returns - String: the server name
	- Example: `"Minecraft Server"`
- Throws: `"Failed to get server name"`
- Example: `getMinecraftClient().getServerName();`

### `MinecraftClient.getScriptsPath()`

- This gets the script path, where all other scripts are stored.
- Returns - String: the path of all scripts
	- Example: `"C:\Users\acer\AppData\Roaming\.minecraft\config\EssentialClient\Scripts"`
- Example: `getMinecraftClient().getScriptsPath();`

### `MinecraftClient.setEssentialClientRule(ruleName, value)`

- This sets the value of an EssentialClient Rule
- Parameters - String, Value: the name of the rule you want to set, the value you want to set it to
- Throws: `"Invalid ClientRule name"` and `"Cannot set that value"`
- Example: 
```kt
client = getMinecraftClient();
client.setEssentialClientRule("highlightLavaSources", false); // Can also do "false"
client.setEssentialClientRule("customClientCape", "Minecon 2011");
```

### `MinecraftClient.resetEssentialClientRule(ruleName)`

- This resets the value of an EssentialClient Rule
- Parameter - String: the name of the rule you want to reset
- Throws: `"Invalid ClientRule name"`
- Example: `getMinecraftClient().resetEssentialClientRule("disableBossBar");`

### `MinecraftClient.getEssentialClientValue(ruleName)` 

- This gets the value of an EssentialClient Rule
- Parameter - String: the name of the rule you want to get the value of
- Throws: `"Invalid ClientRule name"`
- Example: `getMinecraftClient().getEssentialClientValue("overrideCreativeWalkSpeed");`

## Entity Member Functions

These are functions that can be applied to all entitys

### `Entity.isSneaking()`

### `Entity.isSprinting()`

### `Entity.isFalling()` 

### `Entity.isOnGround()`

### `Entity.isTouchingWater()`   

### `Entity.isTouchingWaterOrRain()`

### `Entity.isSubmergedInWater()`

### `Entity.isInLava()`

### `Entity.isOnFire()`

### `Entity.getLookingAtBlock()`

### `Entity.getLookingAtPos(maxDistance)`

### `Entity.getEntityIdNumber()`

### `Entity.getX()`

### `Entity.getY()`

### `Entity.getZ()`

### `Entity.getYaw()`

### `Entity.getPitch()`

### `Entity.getDimension()`

### `Entity.getBiome()`

### `Entity.getEntityType()`

### `Entity.getAge()`

### `Entity.getCustomName()`

### `Entity.getEntityUuid()`

### `Entity.getDistanceTo(otherEntity)`

### `Entity.getSquaredDistanceTo(otherEntity)`

### `Entity.setGlowing(boolean)`

## LivingEntity Member Functions

These are functions that can be applied to all LivingEntities, LivingEntity extends Entity so LivingEntities can run all Entity functions too

### `LivingEntity.getStatusEffects()`

### `LivingEntity.getHealth()`

### `LivingEntity.isFlyFalling()`

## OtherPlayer

These are functions that can be applied to all OtherPlayers, OtherPlayer extends LivingEntity so OtherPlayer can run all LivingEntity (and Entity) functions too

### `OtherPlayer.getCurrentSlot()`

### `OtherPlayer.getHeldItem()`

### `OtherPlayer.isInventoryFull()`

### `OtherPlayer.getPlayerName()`

### `OtherPlayer.getGamemode()`

### `OtherPlayer.getTotalSlots()`

### `OtherPlayer.getItemForSlot(slotNum)`

### `OtherPlayer.getSlotFor(itemStack)`

### `OtherPlayer.getAllSlotsFor(itemStack)`

## Player

These are functions that can be applied to the main Player, Player extends OtherPlayer so Player can run all OtherPlayer (LivingEntity and Entity) functions too

### `Player.use(type)`

### `Player.attack(type)`

### `Player.setSelectedSlot(slotNum)`

### `Player.say(message)`

### `Player.message(message)`

### `Player.messageActionBar(message)`

### `Player.openInventory()`

### `Player.closeScreen()`

### `Player.setWalking(boolean)`

### `Player.setSneaking(boolean)`

### `Player.setSprinting(boolean)`

### `Player.dropItemInHand(boolean)`

### `Player.dropAll(itemStack)`

### `Player.look(yaw, pitch)`

### `Player.lookAtPos(x, y, z)`

### `Player.jump()`

### `Player.getLookingAtEntity()`

### `Player.swapSlots(slotNum1, slotNum2)`

### `Player.shiftClickSlot(slotNum)`

### `Player.dropSlot(slotNum)`

### `Player.getCurrentScreen()`

### `Player.craft(recipe)`

### `Player.stonecutter(itemInput, itemOutput)`

### `Player.anvil(item1, item2, predicate1, predicate2)`

### `Player.anvil(item, name, predicate)`

### `Player.logout(message)`

### `Player.interactWithEntity(entity)`

### `Player.tradeIndex(index)`

### `Player.getIndexOfTradeItem(itemStack)`

### `Player.getTradeItemForIndex(index)`

### `Player.doesVillageHaveTrade(itemStack)`

### `Player.isTradeDisabled(index)`

### `Player.getPriceForIndex(index)`

## World Member Functions

These are functions that can be applied to Worlds

### `World.getBlockAt(x, y, z)`

### `World.getAllEntities()`

### `World.getEntityFromId(entityId)`

### `World.getOtherPlayer(playerName)`

### `World.getAllOtherPlayers()`

### `World.getClosestPlayer(entity, maxDistance)`

### `World.getDimensionName()`

### `World.isRaining()`

### `World.isThundering()`

### `World.getTimeOfDay()`

### `World.renderParticle(particleName, x, y, z)`

### `World.setGhostBlock(block, x, y ,z)`

### `World.spawnGhostEntity(entity, x, y, z, yaw, pitch, bodyYaw)`

### `World.removeGhostEntity(entityId)`

## ItemStack Member Functions

These are functions that can be applied to all ItemStacks

### `ItemStack.getItemId()`

### `ItemStack.getCount()`

### `ItemStack.getDurability()`

### `ItemStack.getMaxDurability()`

### `ItemStack.getEnchantments()`

### `ItemStack.isBlockItem()`

### `ItemStack.asBlock()`

### `ItemStack.isStackable()`

### `ItemStack.getMaxCount()`

### `ItemStack.getItemName()`

### `ItemStack.isNbtEqual(otherItemStack)`

## Block Member Functions

These are functions that can be applied to all Blocks

### `Block.getBlockId()`

### `Block.isBlockEntity()`

### `Block.isTransparent()`

### `Block.asItemStack()`

### `Block.getBlockResistance()`

### `Block.getBlockProperties()`

## Screen Member Functions

These are functions that can be applied to Screens

### `Screen.getScreenName()`

### `Screen.getTitle()`


## Events

### `onClientTick`

### `onHealthUpdate`

### `onTotem`

### `onAttack`

### `onUse`

### `onPickBlock`

### `onCloseScreen`

### `onOpenScreen`

### `onCommand`

### `onKeyPress`

### `onKeyRelease`

### `onPickUpItem`

### `onDeath`

### `onRespawn`

### `onDropItem`

### `onEat`

### `onInteractItem`

### `onInteractBlock`

### `onInteractEntity`

### `onSendMessage`

### `onReceiveMessage`

### `onGamemodeChange`

### `onClickSlot`

### `onBlockBroken`

### `onDimensionChange`

### `onPlayerJoin`

### `onPlayerLeave`


## Example Code

WIP