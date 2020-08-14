# Basic Usage

QueueService is created with simplicity in mind, let's go over a short amount of code to see how it's used!

This code will accomplish the following:
* Create a queue object
* Add players to the queue when they join the game
* Print when the queue has initiated
* Print when a player has been added/removed
* Teleport players in queue to given PlaceId on initiation




```lua
local Players = game:GetService("Players")
local Server = game:GetService("ServerScriptService")
    
--Queue Settings--
local MaxPlayers = 20 --The maximum players that can be added to the queue
local MinStart = 15 --The minimum amount of people that can trigger the queue countdown
local CountTime = 20 --The amount of time until the queue is initiated after MinStart is achieved
local PlaceId = 111111111 --The place to teleport the players to on completion (OPTIONAL)
    
local QueueService = require(Server.MainModule)
local MyQueue = QueueService:Create(MaxPlayers,MinStart,CountTime)

MyQueue:Start() --Starts the main loop
    
Players.PlayerAdded:Connect(function(player)
    MyQueue:AddPlayer(player)
end)
    
MyQueue.PlayerAdded:Connect(function(player)
    print(player.Name.." has been added to the MyQueue")
end)
    
MyQueue.PlayerRemoved:Connect(function(player)
    print(player.Name.." has been removed from MyQueue")
end)
    
MyQueue.Initiated:Connect(function()
    print("Queue was initiated")
end)
```
