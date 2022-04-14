## CMClientEventListener
The CMClientEventListener is the event listener for the CMClients. If the EventListener is added to a client, the client calls the method CMClientEventListener#onEvent(CMClientEvent) in case of an event.

Example:

![image](https://user-images.githubusercontent.com/34031551/163404281-9143f312-5bd8-4f8c-b536-73562b4e2928.png)

## CMSServerEventListener
The CMSServerEventListener works in the same way as the CMClientEventListener. Once it is added to a server, the server calls the CMSServerEventListener#onEvent(CMSServerEvent) method.

Example:

![image](https://user-images.githubusercontent.com/34031551/163405196-8c31832b-4a1c-43e5-be60-385f2290c796.png)

## CMListenerAdapter
The CMListenerAdapter works both as a CMClientEventListener and as a CMSServerEventListener.

Example:

![image](https://user-images.githubusercontent.com/34031551/163407739-bc0e396b-905b-4c72-9305-7300bd452889.png)
