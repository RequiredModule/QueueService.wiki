# Getting the Module

Before you can start creating your queue system with QueueService you must get the module. 

You can do this by getting the module [from the Roblox site](https://www.roblox.com/library/5555378923/QueueService) or saving the [QueueService lua file](https://github.com/RequiredModule/QueueService) and pasting the saved code into a blank module in your place. It is recommended that you place the module in _ServerScriptService_ or _ServerStorage_. You may place the module in _ReplicatedStorage_ but this is not recommended as this code should only be used on the Server.

### Alternative option

The module may also be required using it's _AssetId_ as opposed to adding a new module to your place, steps for this method will be shown below.

# Accessing the module

_The following steps assume the module has been placed in ServerScriptService_

As for all modules QueueService must be required for your code to be able to reference the module. To do this you must add the following line to the beginning of each script that references the module:

    local ServerScriptService = game:GetService("ServerScriptService")
    local QueueService = require(ServerScriptService .MainModule) 

If you choose to reference the module using it's _AssetId_ you must add the following line to each script that references the module as opposed to the code shown above:

    local QueueService = require(5555378923)
    

