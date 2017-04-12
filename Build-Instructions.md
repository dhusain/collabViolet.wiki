## Build/Run Instructions

currently Collab Violet only works for Class nodes/all the edges need to add the other nodes ie. Interface etc.

### Launching the server:
1. Open the simpleserver directory
2. Run "activator run"

###Launching the client:
1. Open the violet directory
2. Run Ant
3. Launch clients by running "java -jar violet-0.16c.jar" 
4. On the violet clients select file>new>class diagram
5. Click ConnectToServer button and make your choice
5. Copy Session ID that is displayed on screen
6. In the other violet clients click the ConnectToServer and join with sessionId
7. Make Changes in clients they will be automatically updated every 2 seconds

# Working Features
* Works for Class diagrams
* Server can connect to clients
* Clients can send changes to the server
* Clients can receive changes from the server