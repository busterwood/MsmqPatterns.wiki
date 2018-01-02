Create a `SubQueueRouter` to move messages to [subqueues](https://msdn.microsoft.com/en-us/library/ms711414(v=vs.85).aspx).

Properties:
* `PeekProperties` the properties used when peeking for messages
* `UnroutableSubQueue` the subqueue to move messages to on error or if the `router` function returns `null`.

Methods:
* `StartAsync()` starts the router
* `StopAsync()` stops the router
* `Dipose()` also stops the router

The `SubQueueRouter` constructor takes an `router` argument of type `Func<Message, SubQueue>` that is used to determine where to move the message to.

Note that you may like to use a [[QueueCache]] when moving messages to large numbers of [[SubQueue]]s.