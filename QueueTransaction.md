Create a new `QueueTransaction` when reading from transactional queues or writing messages to transactional queues.

Note that use can use one of the following static fields:
* `None` (or null) for non-transactional queues
* `Single` for [single message transactions](https://msdn.microsoft.com/en-us/library/ms699820(v=vs.85).aspx)
* `Dtc` to use the ambient `System.Transactions.TransactionScope` transaction

Methods:
* `Commit()` to commit the transaction
* `Abort()` to rollback the transaction
* `Dispose()` to abort the transaction if it has not been committed.