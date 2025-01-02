```diff
+ No compatibility issues when upgrading from V1
+ 3 New Events added, which may be used to replace deprecated Events.
```
**All Code examples (snippets) are for client-side scripts, but with some modification it is also possible to use them in server-side scripts.**

***


### sh59_KeySystem:giveawayVehicle
- *Transfers Vehicle ownership to an other player (target).*
- **args:** targetID + plate

**Code Example:**
```lua
local plate = "ABC 123"
local closestPlayer, closestPlayerDistance = ESX.Game.GetClosestPlayer()

TriggerServerEvent('sh59_KeySystem:giveawayVehicle', GetPlayerServerId(closestPlayer), plate) -- Transfers Vehicle Ownership to next player
```


***

### sh59_KeySystem:TransferKey
- *Transfers a single (secondary) Key from a player to another player.*
- **args:** targetID + plate

**Code Example:**
```lua
local plate = "ABC 123"
local closestPlayer, closestPlayerDistance = ESX.Game.GetClosestPlayer()

TriggerServerEvent('sh59_KeySystem:TransferKey', GetPlayerServerId(closestPlayer), plate) -- Transfers an secondary key to the next player
```

***

### sh59_KeySystem:ReplaceLocks
- *Replaces the locks of a vehicle. (Deletes/Invalidates all secondary keys for that vehicle.)*
- **args:** plate

**Code Example:**
```lua
local plate = "ABC 123"

TriggerServerEvent('sh59_KeySystem:ReplaceLocks', plate) -- Replaces the locks of the Vehicle with the Plate ABC 123
```

***

### sh59_KeySystem:BuyKey
- *Removes money from the player and gives them a (secondary) key.*
- **args:** plate

**Code Example:**
```lua
local plate = "ABC 123"

TriggerServerEvent('sh59_KeySystem:BuyKey', plate) -- Gives the player an (secondary) key.
```


***