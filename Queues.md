Static Methods:
* `Exists()` returns TRUE of the queue path exists
* `TryCreate()` tries to create a queue, returning the format name of the new or existing queue
* `TryDelete()` deletes a queue, if the queue exists
* `PathToFormatName()` gets the format name for a queue path
* `MoveMessage()` moves a message between [subqueues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx)
* `NewTempQueuePath()` creates a unique queue path name
* `DeleteOldTempQueues()` removes all temporary queues created by processes that are no longer running
