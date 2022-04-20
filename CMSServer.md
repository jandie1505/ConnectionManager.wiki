The CMSServer is responsible for the administration of the CMSClients on the server side. The CMSServer manages a ServerSocket.

## Creating
When creating the CMSServer, you simply need to specify the port on which the CMSServer should listen.

## Client Management
The CMSServer manages CMSClients. One CMSClient is created per connection to the server. Closed CMSClients are removed automatically. A list of all CMSClients can be obtained with `CMSServer#getClientList()`. Clients are automatically assigned a unique ID by the server. With `CMSServer#getClientById(UUID)` you get a client with a specific UUID.

## Connection behavior
With ConnectionManager you have the possibility to accept or reject incoming connections. When a client connects to the server, a `CMSServerConnectionAttemptEvent` is fired.
By default, the connection is rejected after one second if it is not accepted otherwise. The connection can be accepted (or rejected) in the event with `CMSServerConnectionAttemptEvent#getClient()#setState(PendingClientState)`.
In addition, it is possible to customize in the server whether the connections should be rejected or accepted by default. This can be done with `CMSServer#setDefaultConnectionBehavior(ConnectionBehavior)`.
The response time can also be customized. This can be done with `CMSServer#setConnectionReactionTime(long)` (0-512000, in ms).

## EventListeners
Just as with the CMClient, there is also an EventListener for the CMSServer. You can add EventListener with `CMSServer#addEventListener()`. With `CMSServer#removeEventListener()` and `CMSServer#getListeners()` they can be removed and listed again. The EventListeners for the CMSServer are of type CMSServerEventListener. ConnectionManager also has the CMListenerAdapter, which simplifies the creation of an EventListener.

## Global EventListeners
The Global EventListeners are CMClientEventListeners that are added to each CMSClient created by the server. So there is no need to add an EventListener for each client individually. The Global EventListeners can be managed with the methods `CMSServer#addGlobalListener()`, `CMSServer#removeGlobalListener()` and `CMSServer#getGlobalListeners()`.

## Closing
With `CMSServer#closeAll()` all connections (CMSClients) but not the CMSServer are closed. To close the CMSServer, `CMSServer#close()` is used. This also closes all CMSClients, closes the ServerSocket and stops all threads of the server.