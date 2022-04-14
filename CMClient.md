# CMClient
The CMClient is either created on the server side as CMSClient by the server or created as CMCClient on the client side by the user.
A CMClient manages a socket, fires events to its EventListener and manages the input and output streams of the socket.

## Socket
The CMClient manages one socket. You can get the socket with `CMClient#getSocket`. However, it is not recommended to use the methods of the socket, because this is not supported. Especially using the InputStream and OutputStream of the socket will lead to errors, because they are already used in the CMClient. If you need an InputStream or OutputStream, you can use `CMClient#getInputStream` and `CMClient#getOutputStream`, which are a copy of the socket's Input and OutputStreams.

## EventListeners
The CMClient fires events to its EventListener. An EventListener can be added with `CMClient#addEventListener`. With `CMClient#removeEventListener` they can be removed again and with `CMClient#.getListeners` a list with the EventListeners is returned. EventListeners are of type `CMClientEventListener`. ConnectionManager also has the `CMListenerAdapter`, which simplifies the creation of an EventListener.

## Threads
By default, the CMClient has 2 threads, the ManagerThread and the EventQueueThread. In addition, the InputStream has another thread, and the MultiStreamHandler also creates another thread if it is activated. These threads are automatically managed and terminated as soon as the client is closed with` CMClient#close`.

## InputStream
The InputStream of the CMClient is a copy of the InputStream of the socket. It works in the same way as the InputStream of the socket. By calling `CMInputStream#read` the current thread waits until a byte is received and then returns it as int (0-255).

## OutputStream
The OutputStream is a copy of the socket's OutputStream and works the same way. `CMOutputStream#write` sends a byte as int (0-255).

## MultiStreamHandler
If more than one InputStream/OutputStream is needed, the MultiStreamHandler can be used to create an unlimited number of InputStreams and OutputStreams (WARNING: creating too many streams will affect the performance of the MultiStreamHandler's streams). The MultiStreamHandler must first be enabled with CMClient#enableMultiStreamHandler, and cannot be disabled afterwards (except by closing the socket). The streams of the MultiStreamHandler can be managed with `CMMultiStreamHandler#addInputStream`, `CMMultiStreamHandler#removeInputStream` and `CMMultiStreamHandler#getInputStreams` (and the same for OutputStreams).´

## Closing
The client can be closed with `CMClient#close`. This closes the socket and all threads will be interrupted.