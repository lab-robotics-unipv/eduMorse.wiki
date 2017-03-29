## How to communicate through the server

In _/opt/eduMorse/socket_ there are _server.py_ and 2 clients (as example). The server allows to communicate between robots, they can also run on different machines. Clients must comply with a protocol, on which communication is based. Server has a sequential structure: after that the connection with robots is opened, in an infinite loop server checks the presence of messages and sends them to the robots. _server.py_ needs as parameter the name of the simulation. To run the server, launch _eduMorseRunner.py_ script.

First of all a client must create a socket, in the example clients are written in Python but it's analogue in other languages, as C or Java. Server is identified by a host and a port number. If  server and client are running on the same machine host is _localhost_, otherwise host is IP number of the machine where server is running. Default port number is 4001. Host and port number of _server.py_ and of the sample clients are environment variables, in particular ```EDUMORSE_SERVER_HOST``` and ```EDUMORSE_SERVER_PORT``` are the values used from the server to open socket, while ```EDUMORSE_ROBOT_HOST``` and ```EDUMORSE_ROBOT_PORT``` are used to connect the client to the server.

### Communication protocol
All the messages between the clients and the server must comply to JSON format.  
After that the connection with server is opened, a client must communicate its name, that is the name of the robot. Other messages can be sent only after that server communicates to all the clients the initial message _Start_. Until all clients are not connected, communication can't start. Attention: _controller.py_ is also a client and its name is _CONTROLLER_.  
Messages must be made of 2 parts: the name of receiver, then the text of the message. For example if the receiver is _robot_ and the text is _Hello Robot_, the message is ```{'robot' : 'Hello Robot'}```.

In _robot.py_ and _robot2.py_ are used some functions to send and receive messages and to check if there are unread messages in the socket, if you program in Python language these functions can be simply imported and then used: at the top of the script of a new client type ```import socketComm``` and for example use ```socketComm.send(message, socket)``` to indicate _send(message, socket)_ function. These functions already encode or decode the message in JSON format.  
Each message has a final character, end of transmission (EOT) or in hexadecimal 04; this character is already added by _send_ function.

The function ```stopRobot(message, socket)```, in the library _socketComm.py_, allows to communicate to _controller.py_ that a robot wants to stop. A robot can request to stop in some conditions of multi-robot collaboration or when it reaches a target. After that it is stopped, its score is also stopped. The message contains the name of the robot, the name of the receiver and a text, for example ```{'CONTROLLER' : {'robot' : 'STOP'}}```. It is sent to the server and it's not subjected to bandwidth controls, because it is considered a special message. In case of another programming language is used, the receiver and the text must be the same of the example to communicate to _controller.py_ this message.

#### Server bandwidth
Messages have to respect time and length limitations.  
In particular time limitation means that messages must be sent with a frequency that respect the maximum one allowed by the server. For example, if the allowed frequency is 2 messages per second, each message has to be sent at least 0.5 s after the previous one.  
A message has also to respect the maximum length in bytes allowed by the server. In the previous sample message the text is the string ```'Hello Robot'```, only this part is taken into account. In other words, the name of the robot and the EOT character are not count.  
If a message doesn't comply with these limitations, it is discarded and it is not send to the receiver.

#### Functions that can be imported
>```receive(conn)``` and ```messageInSocket(s)``` need as parameter the socket connection  
>```send(message, socket)``` needs as parameter the message and the socket connection  
>```stopRobot(robot, socket)``` needs as parameter the name of the robot and the socket connection

### Server schema
![server.png](https://github.com/danieledema/eduMorse/blob/master/wikiImages/server.png)