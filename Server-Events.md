```diff
! Compatibility Issues when upgrading from V1:

! All of these Server events are no longer NetEvents: They can only be triggered by server-side scripts.
- Deprecation of sh59_KeySystem:RemoveMoney event
```
**All Code examples are for server-side scripts!**

***

### sh59_KeySystem:GiveKey
- *Gives a Key to a Player.*
- **args:** playerID + plate

**Code Example:**
```lua
local plate = "ABC 123"

TriggerEvent("sh59_KeySystem:GiveKey", playerID, plate) -- Gives a key to a player (make sure to privide an Player ID!)
```

***

### sh59_KeySystem:RemoveKey
- *Removes a Key from a Player.*
- **args:** playerID + plate

**Code Example:**
```lua
local plate = "ABC 123"
TriggerEvent("sh59_KeySystem:RemoveKey", playerID, plate) -- Removes a key from a player (make sure to privide an Player ID!)
```

***


### sh59_KeySystem:RemoveMoney
```diff
- This Event is no longer supported due to security reasons!
```

***

### sh59_KeySystem:RemoveAllKeys
- *Removes/invalidates all (secondary) keys of a Vehicle. (does not affect the master key)*
- **args:** plate

**Code Example:**
```lua
local plate = "ABC 123"
TriggerEvent("sh59_KeySystem:RemoveAllKeys", plate)
```


***
