There are C and Java libraries to communicate at specific actuators or sensors of a robot in a simulation session. Find the libraries in _/opt/morseLab/libraries_. For Python there is an example script in _/opt/morseLab/test_toml_.  
Now only Infrared Proximity, Pose and Proximity are supported in the libraries, there is also the possibility to set the speed of the robot using as actuator MotionVW.

# C

SCons tool is used to create _libcBindings.a_ static library. If installation doesn't work well, SConstruct file is in _cBindings_ folder to generate the library (type in a terminal ```scons``` and then ```scons -c```). This library allows to use JSON format to interchange data with available sensors.

### cJSON.c

[JSON parser](https://github.com/DaveGamble/cJSON) in c, it's part of a Github project.  

A list of functions that can be used to parse JSON data is provided [here](https://github.com/danieledema/eduMorse/wiki/cJSON-function-list).


### morse.c

Allows to collect data from supported actuators and sensors.

* `int setSpeed(FILE *sock, char *parent, char *name, double v, double w)`

Set speed of the robot, the actuator type is MotionVW.  

sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
v -> linear speed  
w -> angular speed  
**returns:** 1 in case of success, -1 in case of errors  

* `int getPose(FILE *sock, char *parent, char *name, Pose *pose)`

Get pose sensor data.  
  
sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
pose -> pose sensor, Pose struct instance  
**returns:** 1 if data are collect correctly, -1 in case of errors  

* `void freePose(Pose *pose)`

Free pointer to structure Pose.  
  
* `int getIR(FILE *sock, char *parent, char *name, irMeas *irM)`

Get Infrared Proximity sensor data  
sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
irM -> IR sensor, irMeas struct instance  
**returns:** 1 if data are collect correctly, -1 in case of errors  

* `void freeIR(irMeas *irM)`

Free pointer to structure irMeas.  

* `int getProx(FILE *sock, char *parent, char *name, proxMeas *proxM)`

Get Proximity sensor data.  

sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
proxM -> proximity sensor, proxMeas struct instance  
**returns:** 1 if data are collect correctly, -1 in case of errors  

* `void freeProx(proxMeas *proxM)`

Free pointer to structure proxMeas.  

* `int parsePoseJson(char *json, Pose *pose)`

Parses Pose data.  

json -> string to be parsed  
pose -> pose struct  
**returns:** 1 if data are parsed correctly, -1 in case of errors  

* `int insertPose(char *type, double val, Pose *pose)`

Fills struct fields.  

type -> field of the struct  
val -> value to insert  
pose -> pose struct  
**returns:** 1 if data entry is ok, otherwise -1  

* `int parseIrJson(char *json, irMeas *irM)`

Parses IR data.  

json -> string to be parsed  
irM -> irMeas struct  
**returns:** 1 if data are parsed correctly, -1 in case of errors  

* `int insertIr(cJSON *JS, irMeas *irM)`

Fills struct fields.  

JS -> cJSON struct  
irM -> irMeas struct  
**returns:** 1 if data entry is ok, otherwise -1  

* `int parseProxJson(char *json, proxMeas *proxM)`

Parses Proximity data.  

json -> string to be parsed  
proxM -> proxMeas struct  
**returns:** 1 if data are parsed correctly, -1 in case of errors  

* `int insertProx(cJSON *JS, proxMeas *prox)`

Fills struct fields.  

JS -> cJSON struct  
prox -> proxMeas struct  
**returns:** 1 if data entry is ok, otherwise -1  

* `proxObject *parseNear(cJSON *JS, int *n)`

Utility for _insertProx_ function.  
 
### socket.c

Allows to use socket connection.  

* `int server_doSock(int serverport, int n)`

Opens a socket for listening incoming connections.  

serverport -> port to bind  
n -> length of the queue of incoming connections  
**returns:** the created socket or -1 in case of errors  

* `int client_doSock(char *address, int serverport)`

Opens a socket to talk with a server.  

address -> address of the server  
serverport -> server's port  
**returns:** the created socket or -1 in case of errors  

### main.c (_/opt/morseLab/test_toml_)

`main.c` is an example of the use of C library. Set the address and the port for the socket communication, then open the communication with _client_doSock_ function.

# Java

Java library _sensorActuators.jar_ has been created using NetBeans IDE 8.1 with JDK 1.8.0_91.  

#### Actuator.java

Interface that defines actuators' task  

> ```void act(Map map)```

#### DistanceSensor.java

This class represents Proximity sensor, it extends JsonSocketSensor.  

>``` public DistanceSensor(String parent, String name, String address, int port)``` constructor  
parent  -> name of robot  
name -> name of actuator  
address -> address of the server  
port -> server's port  
> ```public void sense()``` manages data from sensor  

#### IrSensor.java
this class represents Infrared Proximity sensor, it extends JsonSocketSensor  
> ```public IrSensor(String parent, String name, String address, int port)``` constructor  
parent  -> name of robot  
name -> name of actuator  
address -> address of the server  
port -> server's port  
> ```public void sense()``` manages data from sensor  

#### JsonSocketSensor.java
abstract class that extends SocketSensor, it allows to parse data in JSON format  
> ```public void sense()``` transforms sensor's answer in a JSON object  
> ```private boolean messageIsValid(JSONObject JS)``` checks if message is valid or not  
JS -> json object instance  

#### PoseSensor.java
this class represents Infrared Pose sensor, it extends JsonSocketSensor  
> ```public PoseSensor(String parent, String name, String address, int port)``` constructor  
parent  -> name of robot  
name -> name of actuator  
address -> address of the server  
port -> server's port  
> ```public void sense()``` manages data from sensor  

#### Sensor.java
abstract class that represents a sensor  
> ```public abstract void sense()```  
> ```public void setSensorListener(SensorListener sl)```  

#### SensorListener.java
interface that defines methods to collect data  
> ```void onSense(int meas)```  
> ```void onSense(double meas)```  
> ```void onSense(double[] meas)```  
> ```void onSense(String s, HashMap<String, Double> map)```  

#### SocketActuator.java
abstract class, it implements Actuator and allows to communicate through socket with an actuator  
> ```public SocketActuator(String parent, String name, String address, int port)``` constructor  
parent  -> name of robot  
name -> name of actuator  
address -> address of the server  
port -> server's port  
> ```protected String sendRequest(String request)```sends a request to an actuator  
request -> request to the actuator  
returns: a string or an IOException  
> ```protected int isValid(String resp, String req)```checks if answer from the actuator is valid or not  
resp -> actuator's answer  
req -> request to the actuator  
returns: a positive number if it's valid or -1 in case of errors  
> ```protected boolean messageIsValid(Map map)``` checks if map's keys are correct  
map -> key-value pair where key is the parameter to be controlled and value it's a numerical quantity, for example "linVel", 1  

#### SocketSensor.java
abstract class, it extends Sensor and allows to communicate through socket with a sensor  
> ```public SocketSensor(String address, int port)``` constructor  
address -> address of the server  
port -> server's port  
> ```protected String sendRequest(String request)``` sends a request to a sensor  
request -> request to the sensor  
returns: a string or an IOException  
> ```protected int isValid(String resp, String req)``` checks if answer from the sensor is valid or not  
resp -> sensor's answer  
req -> request to the sensor  
returns: a positive number if it's valid or -1 in case of errors  

#### SpeedActuator.java
it extends SocketActuator and allows to set speed of a robot  
> ```public SpeedActuator(String parent, String name, String address, int port)``` constructor  
parent  -> name of robot  
name -> name of actuator  
address -> address of the server  
port -> server's port  
> ```public void act(Map map)``` checks if map is valid and then sends request at the robot  

The following classes doesn't take part of library, there are in _/opt/morseLab/test_toml/robotsimulation_.
#### Robot.java
it represents a robot, its attributes are sensors and actuators  
> ```public Robot(String _name)``` constructor, check if _address_ and _port_ are correct in sensors' and actuators' parameters  
_name -> robot's name  
> ```public void run()``` initializes sensors and actuators  
> ```class PoseSensorListener``` inner class, it implements SensorListener  
> ```class IrSensorListener``` inner class, it implements SensorListener  
> ```class DistanceSensorListener``` inner class, it implements SensorListener  

#### RobotSimulation.java
it contains main method  
> ```public RobotSimulation()``` constructor, it creates a robot instance  
> ```public void run()``` it starts robot's activity  
> ```public static void main(String[] args)``` it starts a new simulation  
args -> command line arguments  

# Python
#### robotController.py
This simple example shows how to control a robot  from Python, it uses _pymorse_ module and allows to get sensor measurements and control an actuator. If the simulation and this script are run on different machines, remember to set IP address and port number of the machine where the simulation is running, for example ```with Morse('192.168.1.3', 4000) as simu:```.  
Find more informations about _pymorse_ [here](https://www.openrobots.org/morse/doc/latest/pymorse.html).