In order to start a Morse simulation, [TOML](https://github.com/toml-lang/toml) format is used to define necessary informations.  
This is a schema of configuration files used in the project.  
![toml](https://github.com/danieledema/eduMorse/blob/master/wikiImages/toml.png)

Below there are details about TOML files.
### g.toml (it defines what are the game and the robots)
It's in the project folder.
> **game**
* name -> name of TOML file that defines the type of game; type it without file extension; the file can be in the same directory of the project or in _/opt/morseLab/games_
* fastmode -> if it's true MORSE switches to a simpler rendering method (wireframe) which leads to much faster performances; if it's false simulation has the normal display  
> **game.robot** (repeat for each robot)
* file -> name of TOML file that defines the robot; type it without file extension; the file can be in the same directory of the project or in _/opt/morseLab/games/robots_
* name -> name given to a robot, it must be unique  
> **game.camera_position** (this camera shows its pictures in a box)
* robot -> name of the robot that has the camera
* x_cam, y_cam, z_cam -> 3D position of the camera, positioned on the body of a robot
* p_cam, q_cam, r_cam -> rotational position of the camera, positioned on the body of a robot

### tutorial.toml (it configures the characteristics of the game)
> **game**
* numrobot -> number of robots allowed in the simulation
* numobject -> number of objects allowed in the simulation
* map -> name of blend file of the map; type it without extension; the file can be in the same directory of the project or in _/opt/morseLab/games/maps_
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

### r.toml (configuration of a robot)
> **robot**
* type -> type of the robot  
> **robot.actuators** (repeat for each actuator)
* id -> name of the actuator, it must be unique, don't use the dot in the name  
* type -> type of the actuator  
> **robot.actuators.properties** (optional)
* optional field: it depends on which actuator is used  
for example if the type is _MotionVW_, it can be set the option _ControlType_: kind of control, it can be _Velocity_ or _Position_  
> **robot.actuators.interface** (optional)
* type -> type of interface added to the actuator  
**robot.actuators.interface.properties** (optional)
* optional field: it depends on which interface is used  
for example if the interface is _ROS_, it can be set the option _topic_: it defines the name of the topic exported by the component  
> **robot.sensors** (repeat for each sensor)  
view robot.actuators, fields have the same names and functions  
> **robot.collision**
* zTran -> z axis position of the sensor, use it to translate the sensor up or down along the robot  
* x, y, z -> dimensions of collision sensor (it's already added at the robot), set them to surround the body of the robot

### l.toml (it defines which objects can be involved in collisions)
It's in the project folder.
> **layer**  
> **layer.score** (optional, repeat for each object)
* obj -> name of the object
* score -> score assigned to the object
* stop -> if a robot collides an object with the stop value set to true, it can't move in the map