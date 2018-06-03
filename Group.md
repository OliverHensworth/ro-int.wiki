# Groups

***

Represents a group.
Can be called with:
`roblox.group(GROUP_ID_HERE)`

***

### Properties
`integer` id


Get's the group id. Example:
```lua
local roblox = require(1880383779)
local id = roblox.group(1234567).id --integer
```

***
`string` name

Get's the group name. Example:
```lua
local roblox = require(1880383779)
local name = roblox.group(1234567).name --string
```

***
`string` description

Get's the group description. Example:
```lua
local roblox = require(1880383779)
local desc = roblox.group(1234567).description --string
```

***
`array` owner

Get's the group owner. Example:
```lua
local roblox = require(1880383779)
local owner = roblox.group(1234567).owner --array
local userId = owner.userId --integer
local username = owner.username --string
```

***
`array` shout

Get's the group owner. Example:
```lua
local roblox = require(1880383779)
local shout = roblox.group(1234567).shout --array
local body = shout.body --string

local author = shout.poster --array
local userId = author.userId --integer
local username = author.username --string

local timeAndDateCreated = shout.created --string
```

***
`int` memberCount

Get's the group's member count. Example:
```lua
local roblox = require(1880383779)
local shout = roblox.group(1234567).memberCount --integer
```