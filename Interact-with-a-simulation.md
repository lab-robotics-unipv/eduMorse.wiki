There is the possibility to use different machines for environment and robots. To do it these tools are available:
* client-server architecture
* telnet
* middlewares supported by MORSE simulator

#### Server
Server allows each robot to talk to another one, though they are running on different machines. A client must set host and port number to open a connection with the server: host is the IP number of the machine where server is running and port number is 4001. For more informations read [here](https://github.com/danieledema/eduMorse/wiki/Socket-communication).  

#### Telnet
Telnet is a communication protocol and uses a TCP connection. It allows to control a simulation or a robot.  
To open a connection type in a terminal ```telnet localhost 4000``` if the machine is the same one of the simulation, otherwise substitute _localhost_ with IP number of the machine where simulation is running. For other informations check on [MORSE site](http://www.openrobots.org/morse/doc/1.4/user/beginner_tutorials/tutorial.html#control-the-simulation-with-services).

#### Middlewares
MORSE supports some middlewares for datastream with a simulation, they are _socket_, _ROS_, _YARP_, _Pocolibs_. Set the interface for each actuator and sensor in the TOML file relating to robots' configuration (_r.toml_). Consult [official documentation](https://www.openrobots.org/morse/doc/stable/user/integration.html) for informations about it.