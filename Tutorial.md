The aim of this page is to indicate details of the simulation obtained after the installation.  

To run a "tutorial" simulation use _edumorseCreate.sh_ script, create a new project and then type in a terminal ```morse run projectName```. In the tutorial there are one robot and three objects, TOML files are used to set all the characteristics of the simulation.
# 
In g.toml it's defined the name of the game, that is also the name of another TOML file (tutorial.toml). It's also defined the name of the robot and the TOML file that describes it (r.toml). In case of more robots, TOML file can be used more than one time but robot's name must be unique. Each TOML file must be indicated without extension. In g.toml fastmode and positions of a camera are also defined, the camera is on body of the robot specified by its name.
# 
tutorial.toml specifies the number of robots and objects allowed in the "tutorial" game. It also specifies the name of the blender map to use (tutorial.blend), the types of sensors and actuators that robots can use (_MotionVW_, _Keyboard_, _Pose_). In all the games _Collision_ and _VideoCamera_ sensors are already included in the simulation. In this configuration file it's indicated for each object its blender file, name, position and properties, and for each robot its position. The objects in this tutorial are balls and a goal. As robots, an object's name can be used only one time. Moreover the position of the camera, from which the simulation is seen by the user, can be set.
# 
In r.toml the robot used in this tutorial is defined. It's used an _ATRV_ robot, then as actuators there are two _MotionVW_ and a _Keyboard_ and as sensor there is a _Pose_. All actuators and sensors have a socket as interface. The last configuration of the file refers to the collision sensor: 3D positions allows to cover all the body of an _ATRV_ robot, so a collision can occur in any point of the body.
# 
In l.toml configuration of score is defined: if the robot collides a ball, it wins 10 points; if it collides the wall of the map, it loses 10 points. To count score, run _eduMorseRunner.py_ script (read how it works [here](https://github.com/danieledema/eduMorse/wiki/Installation)).
# 
This is how this simulation appears.  
![simulation](https://github.com/danieledema/eduMorse/blob/master/wikiImages/simulation.png)