## QueueService:Create( _Number_ maxPlayers, _Number_ minStart, _Number_ countTime, _Number_ placeId )
* Creates a new queue
* Return _Object_ queue

## Parameter breakdown

### maxPlayers
* The maximum amount of players that can be in the queue, the queue will be initiated without a countdown once this parameter is satisfied

### minStart
* The minimum amount of players that can be in the queue before a countdown is started

### countTime
* The amount of time the module will wait to initiate the queue if _minStart_ is satisfied

### placeId (optional)
* The place to which the players will be teleported when the queue is initiated