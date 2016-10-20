There are C and Java libraries to communicate at specific actuators or sensors of a robot in a simulation session. Find the libraries in _/opt/morseLab/libraries_. For Python there is an example script in _/opt/morseLab/test_toml_.  
Now only Infrared Proximity, Pose and Proximity are supported in the libraries, there is also the possibility to set the speed of the robot using as actuator MotionVW.

# C
SCons tool is used to create _libcBindings.a_ static library. If installation doesn't work well, SConstruct file is in _cBindings_ folder to generate the library (type in a terminal ```scons``` and then ```scons -c```). This library allows to use JSON format to interchange data with available sensors.

#### cJSON.c
[JSON parser](https://github.com/DaveGamble/cJSON) in c, it's part of a Github project  
> ```const char *cJSON_GetErrorPtr(void)``` for analysing failed parses, this returns a pointer to the parse error  
> ```static int cJSON_strcasecmp(const char *s1, const char *s2)``` compare two strings  
> ```static char *cJSON_strdup(const char *str)``` duplicate a string  
> ```void cJSON_InitHooks(cJSON_Hooks *hooks)``` supply malloc, realloc and free functions to cJSON  
> ```static cJSON *cJSON_New_Item(void)``` internal constructor  
> ```void cJSON_Delete(cJSON *c)``` delete a cJSON structure  
> ```static const char *parse_number(cJSON *item, const char *num)``` parse the input text to generate a number and populate the result into item  
> ```static char *print_number(cJSON *item, printbuffer *p)``` render the number nicely from the given item into a string  
> ```static unsigned parse_hex4(const char *str)``` parse a string into a hexadecimal value  
> ```static const char *parse_string(cJSON *item, const char *str)``` parse the input text into an unescaped cstring and populate item  
> ```static char *print_str_ptr(const char *str, printbuffer *p)``` render the cstring provided to an unescaped version that can be printed  
> ```static char *print_string(cJSON *item, printbuffer *p)``` invoke print_str_ptr (which is useful) on an item  
> ```static const char *skip(const char *in)``` utility to jump whitespace and cr/lf  
> ```cJSON *cJSON_ParseWithOpts(const char *value, const char **return_parse_end, int require_null_terminated)``` parse an object, create a new root and populate  
> ```cJSON *cJSON_Parse(const char *value)``` default options for cJSON_Parse  
> ```char *cJSON_Print(cJSON *item)``` render a cJSON entity to text for transfer/storage  
> ```char *cJSON_PrintUnformatted(cJSON *item)``` render a cJSON entity to text for transfer/storage without any formatting  
> ```char *cJSON_PrintBuffered(cJSON *item, int prebuffer, int fmt)``` render a cJSON entity to text using a buffered strategy, prebuffer is a guess at the final size, guessing well reduces reallocation, fmt=0 gives unformatted, fmt=1 gives formatted  
> ```static const char *parse_value(cJSON *item, const char *value)``` parse core, when encountering text process appropriately  
> ```static char *print_value(cJSON *item, int depth, int fmt, printbuffer *p)``` render a value to text  
> ```static const char *parse_array(cJSON *item, const char *value)``` build an array from input text  
> ```static char print_array(cJSON *item, int depth, int fmt, printbuffer *p)``` render an array to text  
> ```static const char *parse_object(cJSON *item, const char *value)``` build an object from the text  
> ```static char print_object(cJSON *item, int depth, int fmt, printbuffer *p)``` render an object to text  
> ```int cJSON_GetArraySize(cJSON *array)``` get array size/array item/object item    
> ```cJSON cJSON_GetArrayItem(cJSON *array, int item)```  
> ```cJSON *cJSON_GetObjectItem(cJSON *object, const char *string)```  
> ```static void suffix_object(cJSON *prev, *cJSON item)``` utility for array list handling  
> ```static cJSON *create_reference(cJSON *item)``` utility for handling references  
> ```void cJSON_AddItemToArray(cJSON *array, cJSON *item)``` add item to array/object  
> ```void cJSON_AddItemToObject(cJSON *object, const char *string, cJSON *item)```  
> ```void cJSON_AddItemToObjectCS(cJSON *object, const char *string, cJSON *item)```  
> ```void cJSON_AddItemReferenceToArray(cJSON *array, cJSON *item)```  
> ```void cJSON_AddItemReferenceToObject(cJSON *object, const char *string, cJSON *item)```  
> ```cJSON *cJSON_DetachItemFromArray(cJSON *array, int which)``` detach/delete item from array/object  
> ```void cJSON_DeleteItemFromArraycJSON *array, int which)```  
> ```cJSON *cJSON_DetachItemFromObject(cJSON *object, const char *string)```  
> ```void cJSON_DeleteItemFromObject(cJSON *object, const char *string)```  
> ```void cJSON_InsertItemInArray(cJSON *array, int which, cJSON *newitem)``` replace array/object items with new ones  
> ```void cJSON_ReplaceItemInArray(cJSON *array, int which, cJSON *newitem)```  
> ```void cJSON_ReplaceItemInObject(cJSON *object, const char *string, cJSON *newitem)```  
> ```cJSON *cJSON_Duplicate(cJSON *item, int recurse)``` duplication  
> ```void *cJSON_Minify(char *json)``` remove unnecessary characters  

#### morse.c
allows to collect data from supported actuators and sensors  
> ```int setSpeed(FILE *sock, char *parent, char *name, double v, double w)``` set speed of the robot, the actuator type is MotionVW  
sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
v -> linear speed  
w -> angular speed  
returns: 1 in case of success, -1 in case of errors  
> ```int getPose(FILE *sock, char *parent, char *name, Pose *pose)``` get pose sensor data  
sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
pose -> pose sensor, Pose struct instance  
returns: 1 if data are collect correctly, -1 in case of errors  
> ```void freePose(Pose *pose)``` free pointer to structure Pose  
> ```int getIR(FILE *sock, char *parent, char *name, irMeas *irM)``` get Infrared Proximity sensor data  
sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
irM -> IR sensor, irMeas struct instance  
returns: 1 if data are collect correctly, -1 in case of errors  
> ```void freeIR(irMeas *irM)``` free pointer to structure irMeas  
> ```int getProx(FILE *sock, char *parent, char *name, proxMeas *proxM)``` get Proximity sensor data  
sock -> FILE representing socket  
parent  -> name of robot  
name -> name of actuator  
proxM -> proximity sensor, proxMeas struct instance  
returns: 1 if data are collect correctly, -1 in case of errors  
> ```void freeProx(proxMeas *proxM)``` free pointer to structure proxMeas  
> ```int parsePoseJson(char *json, Pose *pose)``` parses Pose data  
json -> string to be parsed  
pose -> pose struct  
returns: 1 if data are parsed correctly, -1 in case of errors  
> ```int insertPose(char *type, double val, Pose *pose)``` fills struct fields  
type -> field of the struct  
val -> value to insert  
pose -> pose struct  
returns: 1 if data entry is ok, otherwise -1  
> ```int parseIrJson(char *json, irMeas *irM)``` parses IR data  
json -> string to be parsed  
irM -> irMeas struct  
returns: 1 if data are parsed correctly, -1 in case of errors  
> ```int insertIr(cJSON *JS, irMeas *irM)``` fills struct fields  
JS -> cJSON struct  
irM -> irMeas struct  
returns: 1 if data entry is ok, otherwise -1  
> ```int parseProxJson(char *json, proxMeas *proxM)``` parses Proximity data  
json -> string to be parsed  
proxM -> proxMeas struct  
returns: 1 if data are parsed correctly, -1 in case of errors  
> ```int insertProx(cJSON *JS, proxMeas *prox)``` fills struct fields  
JS -> cJSON struct  
prox -> proxMeas struct  
returns: 1 if data entry is ok, otherwise -1  
> ```proxObject *parseNear(cJSON *JS, int *n)``` utility for _insertProx_ function  
 
#### socket.c
allows to use socket connection  
> ```int server_doSock(int serverport, int n)``` opens a socket for listening incoming connections  
serverport -> port to bind  
n -> length of the queue of incoming connections  
returns: the created socket or -1 in case of errors  
> ```int client_doSock(char *address, int serverport)``` opens a socket to talk with a server  
address -> address of the server  
serverport -> server's port  
returns: the created socket or -1 in case of errors  

#### main.c (_/opt/morseLab/test_toml_)
main.c is an example of the use of C library. Set the address and the port for the socket communication, then open the communication with _client_doSock_ function.

# Java
Java library _sensorActuators.jar_ has been created using NetBeans IDE 8.1 with JDK 1.8.0_91.  

#### Actuator.java
interface that defines actuators' task  
> ```void act(Map map)```

#### DistanceSensor.java
this class represents Proximity sensor, it extends JsonSocketSensor  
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