When a _Queue Object_ is created there are several functions that come with it.
This page will reference each of them and their usage.

### AddPlayer( _Instance_ player )
* Adds a player to the queue
* Return: nil

### RemovePlayer( _Instance_ player )
* Removes a player from the queue
* Return: nil
* Note: QueueService handles players who leave the game automatically, using _RemovePlayer_ to do this is unnecessary

### BindToCount( _String_ name, _Function_ function )
* Fires the given function every time the countdown ticks with the tick number as an argument
* Return: nil
```lua
--Example Usage--

local function printTick(num)
    print("Game starts in "..num.." seconds"
end

MyQueue:BindToCount("MyBind",printTick)
```
### UnbindFromCount( _String_ name )
* Unbinds the function given when _BindToCount_ was called
* Return: nil

### Teleport( )
* Manually teleports players to the _PlaceId_ given when the queue was created (If it was given)
* Return: nil

### Start( )
* Starts the main loop, the queue will not function until this is called
* Return: nil

### Cancel( )
* Breaks every loop; deleting all queue data in the process
* Return: nil

