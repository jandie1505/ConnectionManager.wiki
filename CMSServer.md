The CMSServer is responsible for the administration of the CMSClients on the server side. The CMSServer manages a ServerSocket.

## Creating
When creating the CMSServer, you simply need to specify the port on which the CMSServer should listen.

## Client Management
The CMSServer manages CMSClients. One CMSClient is created per connection to the server. Closed CMSClients are removed automatically. A list of all CMSClients can be obtained with `CMSServer#getClientList()`. Clients are automatically assigned a unique ID by the server. With `CMSServer#getClientById(UUID)` you get a client with a specific UUID.

## Listening for connections
The CMSServer does not listen for connections by default. `CMSServer#startListen()` enables listening for incoming connections. A CMSClient is then created for each incoming connection. With `CMSServer#stopListen()` listening for connections can be stopped again. This does not change already existing connections.

## EventListeners
Just as with the CMClient, there is also an EventListener for the CMSServer. You can add EventListener with `CMSServer#addEventListener()`. With `CMSServer#removeEventListener()` and `CMSServer#getListeners()` they can be removed and listed again. The EventListeners for the CMSServer are of type CMSServerEventListener. ConnectionManager also has the CMListenerAdapter, which simplifies the creation of an EventListener.

## Global EventListeners
The Global EventListeners are CMClientEventListeners that are added to each CMSClient created by the server. So there is no need to add an EventListener for each client individually. The Global EventListeners can be managed with the methods `CMSServer#addGlobalListener()`, `CMSServer#removeGlobalListener()` and `CMSServer#getGlobalListeners()`.

## Closing
With `CMSServer#closeAll()` all connections (CMSClients) but not the CMSServer are closed. To close the CMSServer, `CMSServer#close()` is used. This also closes all CMSClients, closes the ServerSocket and stops all threads of the server.