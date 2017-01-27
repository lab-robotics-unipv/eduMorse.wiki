There is the possibility to run the environment and the robot programs on different machines in client-server organization. To manage a distributed organization of the simulation, the following tools are available:

* telnet
* middleware supported by MORSE simulator

### Server

The server allows the robot to communicate each other, even if they are running on different machines. A client must set host and port number to open a connection with the server. The host is the IP number of the machine where server is running and port number is fixed 4001.

For more informations read [here](https://github.com/danieledema/eduMorse/wiki/Socket-communication).  

### Telnet

Telnet is a communication protocol and corresponding program based on a TCP connection. It can be used to control a simulation or a robot.

To open a connection type in a terminal

```telnet localhost 4000```

if the machine is the same one of the simulation, otherwise substitute _localhost_ with the IP address of the machine where simulation is running.

For more information on how to use Telnet to interact with a MORSE simulation, check on [MORSE site](http://www.openrobots.org/morse/doc/1.4/user/beginner_tutorials/tutorial.html#control-the-simulation-with-services).

### Middleware

MORSE supports several middlewares for streaming data during a simulation. They are _socket_, _ROS_, _YARP_, _Pocolibs_.

These interface can be set for each actuator and sensor in the TOML file relating to robots' configuration (_robot.toml_).

Consult [official documentation](https://www.openrobots.org/morse/doc/stable/user/integration.html) for more information about it.