The aim of this page is to indicate details of the simulation obtained after the installation.

![simulation](https://github.com/danieledema/eduMorse/blob/master/wikiImages/simulation.png)

After the installation, restart the terminal before running `edumorseCreate` in order to update the environment variables.  
To run a "tutorial" simulation use `edumorseCreate` script to create a new project with:

    eduMorseCreate projectName

and then run it with:

    morse run projectName

In the tutorial there are one robot and three objects, TOML configuration files are used to set all the characteristics of the simulation.

The `simulation.toml` file defines the name of the simulation, that is also the name of another TOML file (`tutorial.toml`). It's also defined the name of the only robot that is included in the simulation, and the corresponding TOML file containing the description of the robot (`robot.toml`). To realize a simulation with more than one robot, the same TOML configuration file can be referred multiple times, but robot names must be unique. Each TOML file must be indicated without extension. In `simulation.toml`, the `fastmode` parameter and the positions of a camera are also defined, the camera is on body of the robot specified by its name.
 
`tutorial.toml` specifies the number of robots and objects allowed in the simulation. It also specifies the name of the blender map to use (`simple_square.blend`), the types of sensors and actuators that robots can use (`MotionVW`, `Keyboard`, `Pose`, `Infrared`). In all games, `Collision` and `VideoCamera` sensors are already included in the simulation. 
The configuration file also indicates the blender file, name, position and properties of each object.
For each robot, the initial position is specified.

The objects in this tutorial are balls and a goal. As for robots, an object's name can be used only once. Moreover, the position of the external camera can be set. This camera corresponds to the user's viewpoint during the simulation.

`tutorial.toml` also defines the configuration of the score: if the robot collides with a ball, it obtains +10 points; on the other hand, if it collides with the wall of the map, it loses 10 points. To run the scoring procedure, run the `eduMorseRunner.py` script (more info [here](https://github.com/danieledema/eduMorse/wiki/Installation)).

The robot used in the tutorial is defined in `robot.toml`. It's type is `ATRV`, corresponding to [this robot model](http://www.openrobots.org/morse/doc/1.2/user/robots/atrv.html) provided by MORSE.
Actuators are _MotionVW_ and a _Keyboard_, and there is a _Pose_ sensor. All actuators and sensors use a socket as interface. The last section of the configuration file refers to the collision sensor: 3D positions allows to cover all the body of an _ATRV_ robot, so a collision can occur in any point of the body.