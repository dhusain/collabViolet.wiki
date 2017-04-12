## Design Documentation

###Client-server protocol: 
for this project we tried to keep the server as simple as possible, with the majority of the work happening on the violet end .Essentially the server does two main things:
 1. Generates session ID and user IDs
 2. stores strings (The encoded commands)
On the violet side whenever any changes are made such as adding, removing, modifying, etc The command is serialized and base 64 encoded and sent to the server as a string.

Server routes:
* http://localhost:9000/new   creates a new session ID, adds it to the HashMap with empty event list and displays the ID
* http://localhost:9000/add?id=SESSIONID&name=EVENTNAME    will fetch the session with id SESSIONID and create new event with name EVENTNAME and add it to the event list, then updates the event list inside the hashmap. 
(SESSIONID and EVENTNAME are supposed to be your actual values)
* http://localhost:9000/list   will display a list of all sessions created and their event count. I made this just to show that we actually created a new session and added events.
* http://localhost:9000/connect/SESSIONID   will display a stream of all events added to the specific session.

###Server Details: 
we tried to keep the server as simple as possible, we did this by making the server only display serialized, base 64 encoded objects as strings. A knew session is created by navigating to local host/new then to view the commands that have been sent to the session you simply navigate to local host/connect/the session ID Aun this page you will see all the commands that have occurred since the beginning of the session

###Server Controllers:

*Event.java*

* Represents any change made to a class diagram
* Instance variables `private int x, y, xTo, yTo;
	             private String name, attributes, methods, content;
	             private String startLabel, middleLabel, endLabel;
	             private int bendStyle;` represent attributes of the object changed
* Getters and setters for modifying/obtaining attributes when sending/receiving data
*URL to send/recieve dat in the form `x+"__"+y+"__"+xTo+"__"+yTo+"__"+name+"__"+attributes+"__"+methods+"__"+content+"__"+startLabel+"__"+middleLabel+"__"+endLabel+"__"+bendStyle;`

*Application.java*

* Handles user sessions
* Creates random six-digit user ID by `for (int i = 0; i < 6; i++) {
			sessionID += Math.round(Math.random() * 9);`
* Individual sessions are stored in 'private HashMap<Integer, ArrayList<Event>> sessions = new HashMap<>();'
* Events are stored in `ArrayList<Event> events = new ArrayList<>();`
* The server interactions are controlled by `private Socket clientSocket;
	private ServerSocket server;`

###Violet Details:
The idea behind the changes made to Violet was to use the observer pattern in order to catch the changes made and then send them to the server. In order to use the observer pattern 2 classes were created:

*CommandEvent.Java*

This class Extends event object, This is it's constructor
* public CommandEvent(Object source, Point2D point2D1, Point2D point2D2, Commands command, Node n1, Node n2, Edge e)

Each of the different things or user can do are captured by this class and then sent to the server.

*CommandListener.java*

This is an interface used to represent A listener with a single method:
* public void graphMod(EventObject event);

In the end the listener wasn't needed.

###Key new classes (Violet):

*ServerSync.java* 

This class handles sending and receiving objects through the server.  It has two methods of note: 
* notifyServer-receives an event object as a parameter it then serializes and base 64 encodes The object and then sends it as a string to the server.
* receive-returns an array list of all the commands that are listed on the server for the users session

###Key changes made to existing classes (Violet):

*PropertySheet.java* 

there are two main changes that were made:
 1. When a property of a node is changed fire state changed is no longer called with null as a parameter, instead of property change event is sent. The property change event contains the bean that was modified, the ID of the bean, The name of the property that was changed, and the New value of the property.
 2. If the node that is being modified is on The class diagram then an ID is assigned to it

*Graph.java* 

a couple methods were added to this class. A majority of the methods that were added are simply modifications of add a node, remove a node, Connect two nodes, and remove an edge. The only thing the new methods do differently is they track nodes based on a node's ID. An important method that was added is modifyNode.
* modifyNode- this method handles changing a nodes properties once a property change event is received from the server. It receives a property change event as a parameter.

*GraphPanel.Java*

this is the where most of the changes were made. Here is a list of the changes:
 1. A button was added "ConnectToServer?". Once it is pressed it asks the user if the user would like to create a new session or join and existing session. If the user selects create a new session then the server generate a new ID and the ID is displayed on the screen as well as a user ID that the server also generates. If the user decides to join an existing session and he just has to enter that sessions ID and the server will generate a unique user ID for the user and display it as well. Once a user completes either creating a new session or joining a new session a timer is created that launch is every two seconds. The task the timer executes is receiving and executing all the changes from the server.
 2. At all the locations where the changes made to the graph such as graph.add/graph.remove a notifyserver(CommandEvent) call was made on the graphs serverSync object. This is how the commands are sent up to the server.

An ID instance variable was added to class node, Interface node, package note, note node as well as all of the various types of edges. this was done in order to differentiate between the different objects that different users add to the same graph. The ID scheme is simply userId_usernodecount. 