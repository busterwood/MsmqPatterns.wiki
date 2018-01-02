A replacement for `System.Messaging` with features from MSMQ 3.0+, i.e. [subqueues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx) and [poison message handling](https://msdn.microsoft.com/en-us/library/ms703179(v=vs.85).aspx) for transactional queues.

* static methods on the [[Queue]] class are used to create and delete queues
* [[QueueReader]] is used to peek or read messages from a queue.
* [[QueueWriter]] is used to send messages to a queue.
* [[SubQueue]] is used to peek or read message, and to move messages to [subqueues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx) via [[Queue.MoveMessage]] static method.
* [[QueueCursor]] is used to peek or receive messages using a MSMQ cursor.
* [[QueueTransaction]] used to commit or abort queue transactions, via `new` or the static fields `QueueTransaction.None`, `QueueTransaction.Single` or `QueueTransaction.Dtc`.

[Poison message handling for transactional queues](https://msdn.microsoft.com/en-us/library/ms703179(v=vs.85).aspx) via the `TransactionAbortCount` and `TransactionMoveCount`properties and the `MarkRejected` method that sends notification to the message sender that the message was rejected.