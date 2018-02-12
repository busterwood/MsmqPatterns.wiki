A proxy for multicast queues with label based subscriptions, see [[LabelSubscription]] for the supported label matching and wildcard syntax.

Properties:
* `ClientRequestQueueFormatName` the format name of the non-transactional queue that client requests are sent to
* `MulticastInputQueueFormatName` the format name of the non-transactional queue that data arrives on, typically a multicast address

Methods:
* `StartAsync()` starts the proxy
* `StopAsync()` stops the proxy
* `Dispose()` also stops the proxy

### Why?

Often you multicast between a few servers, but don't want to multicast to hundreds of clients in case one slow client affects every client's multicast traffic.  This proxy would live on a server, and clients subscribe and unsubscribe from multicast traffic by sending messages to the server's input queue.
    
### How to subscribe

Send a message to the servers client request queue with:
* `AppSpecific` set to `PubSubProxyAction.Subscribe` (0)
* `Label` set to label you want to subscribe too, which may end with wildcards `*` or `**`
* `ResponseQueue` set to the format name of the client-specific queue to send messages with matching labels too

See [[QueueDispatcher]] for the supported label matching and wildcard syntax.

### How to unsubscribe

Send a message to the servers client request queue with:
* `AppSpecific` set to `PubSubProxyAction.Unsubscribe` (1)
* `Label` set to label you want to subscribe too, which may end with wildcards `*` or `**`
* `ResponseQueue` set to the format name of the client-specific queue to send messages with matching labels too

See [[QueueDispatcher]] for the supported label matching and wildcard syntax.

### How to cancel all subscriptions for a client

Send a message to the servers client request queue with:
* `AppSpecific` set to `PubSubProxyAction.UnsubscribeAll` (9)
* `ResponseQueue` set to the format name of the client-specific queue to send messages with matching labels too
