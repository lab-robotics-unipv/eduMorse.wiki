To configure an eduMorse simulation, some configuration files using the [TOML](https://github.com/toml-lang/toml) format are used to define necessary parameters.

# Configuration of the simulation

It's in the project folder.

The simulation has the following parameters:

* `name` : a string representing the name of the TOML file that defines the rules of the simulation; the name must be specified without extension (which must be `.toml`); the file can be in the same directory of the project or in `opt/morseLab/games`;
* `fastmode` : defines the rendering method used by MORSE; if it is `true`, MORSE switches to a simpler rendering method (called _wireframe_) which leads to much faster performance;

For each robot involved in the simulation, the following parameters are required (repeat for each robot):

* `name` : an unique name associated to the robot;
* `file` : filename of the TOML configuration file that contains the specifications of the robot; it must be specified without file extension; the file can be in the project directory or into `opt/morseLab/games/robots`

The `camera_position` parameter specifies which robot holds the camera; only one camera is allowed in each simulation. The camera shows images within a box. Its pararameters are:

* `robot` : name of the robot that holds the camera;
* `x_cam`, `y_cam`, `z_cam` : 3D position of the camera, positioned on the body of a robot;
* `p_cam`, `q_cam`, `r_cam` : rotational position of the camera, positioned on the body of a robot.

# Configuration of the rules

> **game**
* numrobot -> number of robots allowed in the simulation
* numobject -> number of objects allowed in the simulation
* map -> name of blend file of the map, without extension; the file can be in the same directory of the project or in _/opt/morseLab/games/maps_
* actuators -> types of actuators allowed in the simulation
* sensors ->  types of sensors allowed in the simulation  
> **game.objects** (repeat for each object)
* file -> name of the blend file of the object; type it without extension; the file can be in the same directory of the project or in _/opt/morseLab/games/objects_
* name -> name given to an object, it must be unique
* x, y, z -> 3D position of the object in the map  
**game.objects.properties** (optional)
* Label -> the name of the object
* Object -> if it's true, the object is set to be interactive  
> **game.camera_position**
* x_cam, y_cam, z_cam -> 3D position of the camera that frames simulation
* p_cam, q_cam, r_cam ->  rotational position of the camera that frames simulation  
> **game.robot_position** (repeat for each robot)
* x, y, z -> 3D position of the robot in the map
* p, q, r -> rotational position of the robot in the map  
> **game.time** (configuration of score script)
* timeSimu -> time of the simulation taken into account by score.py
* scoreZero -> continue to calculate scoring until a robot reaches zero points
* endTime -> continue to calculate scoring until time runs out  
> **game.initScore** (optional informations about score calculation)
* k -> constant multiplied by the time in score count; it can be zero, positive or negative and its default value is zero
* initialScore -> initial score of the robots, its default value is 0
* stopFlag -> if it's set to true the lowest score for the robots is zero and a robot with zero points is stopped, its default value is false

# Configuration of each robot

The parameters that can be specified for each robot are the following:

* `type` : a string that specifies the type of the robot, selected among a list of possible types

For each actuator:

* `id` : unique name of the actuator as a string; can not contain the special character `.` (dot) in the name
* `type` : type of the actuator  
> **robot.actuators.properties** (optional)
* optional field: it depends on which actuator is used  
for example if the type is _MotionVW_, it can be set the option _ControlType_: kind of control, it can be _Velocity_ or _Position_  
> **robot.actuators.interface** (optional)
* type -> type of interface added to the actuator  
**robot.actuators.interface.properties** (optional)
* optional field: it depends on which interface is used  
for example if the interface is _ROS_, it can be set the option _topic_: it defines the name of the topic exported by the component


For each sensor, the following parameters can be set:

* see `actuators`: fields have the same names and meaning

The collision sensor is defined by the following parameters:

* `x`, `y`, `z` : dimensions of collision sensor (it's already added at the robot), set them to surround the body of the robot
* `zTran` : z axis position of the sensor, use it to translate the sensor up or down along the robot  

# Configuration of the objects involved in collisions

This configuration file has to be present in the project folder.

For each object, the following parameters can be specified:

* `obj` : name of the object;
* `score` : score assigned to the object;
* `stop` : if a robot collides an object with the stop value set to true, it can't move in the map.