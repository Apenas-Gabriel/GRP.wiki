exportable functions:

`takePlayerItem(itemID, amount)`

This function remove a item for the player inventory.

Parameters:
itemID: item index registred in cfg/inventory_cfg.lua.
amount: amount you want to remove.

**Returns: no returns.**

`givePlayerItem(itemID, amount)`

This function add a item for the player inventory.

Parameters:
itemID: item index registred in cfg/inventory_cfg.lua.
amount: amount you want to add.

**Returns: no returns.**

`getPlayerWeight()`

This function return the inventory weight.

Parameters: no parameters.

**Returns: return de inventory weight.**

`getPlayerMaxWeight()`

This function return the inventory max weight.

Parameters: no parameters.

**Returns: return the inventory max weight.**

`getInventoryItems()`

This function return to you all items in the player inventory.

Parameters: no parameters.

**Returns: return a JSON table, you need use fromJSON to convert lua table.**

`setPlayerWeight(w)`

This function set the inventory weight.

Parameters:
w: weight you want to set.

**Returns: no returns.**

`addPlayerMaxWeight(mw)`

This function increment the inventory max weight.

Parameters:
mw: weight you want to increment.

**Returns: no returns.**

`setPlayerMaxWeight(mw)`

This function set inventory max weight.

Parameters:
mw: weight you want to set.

**Returns: no returns.**

`setTable(JSONtable)`

This function replaces, the inventory items table.

Parameters:
JSONtable: the JSON table you want to reset.

**Returns: no returns.**