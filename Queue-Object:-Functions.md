When a _Queue Object_ is created there are several functions that come with it.
This page will reference each of them and their usage.

### AddPlayer( _Instance_ player )
* Adds a player to the queue
* Return: nil

### RemovePlayer( _Instance_ player )
* Removes a player from the queue
* Return: nil
* Note: QueueService handles players who leave the game automatically, using _RemovePlayer_ to do this is unnecessary

### BindToCount( _Function_ function
