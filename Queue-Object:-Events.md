There are several events that are present when a _Queue Object_ is created. This page will reference each of them and their usage.

### PlayerAdded( _Instance_ player )
* Fires when a player is added to the queue

### PlayerRemoved( _Instance_ player )
* Fires when a player is removed from the queue and/or the player leaves the game

### Initiated( )
* Fires when the queue is full or the countdown has finished

### TickStarted( )
* Fires when the _MinStart_ parameter has been satisfied and the countdown has begun

### TickStopped( )
* Fires when the countdown has been cancelled due to players leaving the queue

### CountTick( _Number_ number)
* Fires every time the countdown ticks (every second that _MinStart_ is satisfied)