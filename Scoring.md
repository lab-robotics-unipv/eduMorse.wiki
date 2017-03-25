The evaluation of the performance of robots (score) is based on time and on collisions. Time represents how long scoring has to be taken into account. Collisions happens between robots and objects.

There are 3 processes, implemented as Python scripts, involved in the score management.

The following schema summarizes the scripts and processes.

![score](https://github.com/danieledema/eduMorse/blob/master/wikiImages/score.png)

### collision.py

This script counts collisions between robots and objects.

The function `addEduMorseDefaultCollisionToRobot(robot, s)` in `default.py` adds to each robot a collision sensor to make it sensible to impacts with objects. **No other sensors or actuators can have `eduMorse_default_collision_sensor` as name**.

The collision sensor surrounds the body of the robot. Its interface is socket. In the robot TOML configuration file, some parameters can be used to customize the collision sensor depending on the specific robot geometry and size, to fit the sensor at the body of the robot. While configuring the position of the collision sensor, be careful to set a height that is sufficiently high to elevate the sensor enough from the ground, otherwise the floor may generate spurious collisions. After the setting of the scale of collision sensor, run the simulation and see if the sensor covers the robot in the right way.

Collisions are accounted for all the robots in the simulation. The core of `collision.py` is the `count` class and its function `counter(self, data)`. For each robot an instance of the class is created. When a collision occurs, the `counter` function checks if the robot is colliding again with the same object of a recent collision or if the object is different. In case the object is the same, the function checks if the robot is still colliding against it or if the collision is a new one. This control is made possible by storing the timestamp of a collision; if the difference between the current timestamp and the timestamp of the previous collision is greater than sensor's period there is a new collision. The period (1/frequency) is multiplied by a constant factor to avoid errors on floating point operations.

Multiple collisions are allowed. Whenever a collision is detected, the event is communicated via socket to `controller.py`. Default host is _localhost_ and default port number is 50000 (they are environment variables, see [installation](https://github.com/danieledema/eduMorse/wiki/Installation) for more informations). The message sent to the controller is in JSON format and it is formed by the name of the robot that is interested by the collision, and by a list of the hit objects. An EOT (end of transmission) character is inserted at the end of the message.

### controller.py

The script calculates the scoring of each robot. A TOML file (`tutorial.toml`) configures which objects will take effect on the score if a robot collides against them. That configuration file also gives the score associate to each object, which can be positive or negative.

The script requires a mandatory parameter, which is the name of a simulation. In this way, `controller.py` can find the name of the folder where `tutorial.toml` is located. With `findSimuPath(simuName)` function, the script searches in the `config` file into `.morse` folder (this is an hidden folder in the user's home directory). This file contains the name of each simulation, created on the machine, and the path associated with the simulation, where `simulation.toml` is present. In `simulation.toml` there is the name of the file that specifies the rules (in this case `tutorial.toml`).

The script is connected via socket to `server.py`: after that the communication with the server is opened, `controller.py` sends its name to it, as the other clients. It begins to calculate the score of each robot after the 'Start' message of the server. These messages between `controller.py` and `server.py` are encoded in JSON format. The script records a timestamp immediately after the reply of the server to calculate the time for the simulation.

When `controller.py` receives a message from `collision.py`, it checks if the object is present within the configuration file. If so, it calculate the score of the robot that hits the object. If the received list of objects contains more than one object, `controller.py` counts the total score of all the objects in the list.
There is also the possibility to not take into account scores coming from `collision.py`. To do it, modify `tutorial.toml`: don't specify the _score_ section. In this way scoring is only based on the initial score and on a constant, that multiplies the time.

Useful parameters to customize the simulation include:

* time of the simulation to consider, expressed as an integer number and in seconds;
* score accounting options; it's a string value; the first option `stopWhenNoTime` allows to calculate scoring until time runs out, the second option `stopWhenZeroPoints` allows to calculate scoring until a robot reaches zero points.

The score is calculated by the formula:

    initial score + k * time + sum(n * p)

where

* k is a constant
* n is the number of collisions
* p is the penalty associated to the hit object.

The value of _k_ and the initial score can be set in the TOML file that defines the characteristics of a simulation, otherwise their default values are: k = 0, initial score = 0.

If a robot sends a special message because it wants to stop, `controller.py` through the server receives the message and deactivates all its components (sensors and actuators) with `stopRobot(simu, robot)` function. If a robot reaches zero points and a _stop_ flag is set to true, it's also stopped. The flag can be set in the TOML file as the constant _k_, its default value is false. When a robot is stopped the script keeps track of the time spent by the robot from the start of the simulation.

The script communicates to `viz.py` the list of the robots and their scores every time that `viz.py` requests them. These communications are via socket and encoded in JSON format. Also in this case the default host is _localhost_ and the default port number is 50001.

### viz.py

`viz.py` periodically polls the controller process by sending information requests and receiving the corresponding updates. The script prints in a formatted output robots' names, their score and the time spent from the beginning of its execution.

![output](https://github.com/danieledema/eduMorse/blob/master/wikiImages/output.JPG)