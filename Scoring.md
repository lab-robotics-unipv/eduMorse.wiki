the evaluation of the performance of robots (score) is based on time and on collisions. Time represents how long scoring has to be taken into account. Collisions happens between robots and objects.

There are 3 processes, implemented as Python scripts, involved in the score management.

The following schema summarizes the scripts and processes.

![score](https://github.com/danieledema/eduMorse/blob/master/wikiImages/score.png)

### collision.py

This script counts collisions between robots and objects.

The function ```addCollisionToRobot(robot, s)``` in _default.py_ adds to each robot a collision sensor to make it sensible to impacts with objects. No other sensors or actuators can have _collision_ as name.

The collision sensor surrounds the body of the robot. Its interface is socket. In the robot TOML configuration file, some parameters can be used to customize the collision sensor depending on the specific robot geometry and size, to fit the sensor at the body of the robot. Be careful to lift off the ground the sensor, since the floor can be sensible to collisions. After the setting of the scale of collision sensor, run the simulation and see if the sensor covers the robot in the right way.

Collisions are accounted for all the robots in the simulation. The core of _collision.py_ is the ```count``` class and its function ```counter(self, data)```. For each robot an instance of the class is created. When a collision occurs, the `counter` function checks if the robot is colliding again with the same object of a recent collision or if the object is different. In case the object is the same, the function checks if the robot is still colliding against it or if the collision is a new one. This control is made possible by storing the timestamp of a collision; if the difference between the current timestamp and the timestamp of the previous collision is greater than sensor's period there is a new collision. The period (1/frequency) is multiplied by a constant factor to avoid errors on floating point operations.

Multiple collisions are allowed. Whenever a collision is detected, the event is communicated via socket to _layer.py_. The message sent to the layer is formed by the name of the robot that is interested by the collision, and by a list of the hit objects. A dot separates the names, and an EOT (end of transmission) character is inserted at the of the message.

### layer.py

The script allows the communication between _collision.py_ and _score.py_. In particular _collision.py_ opens a socket towards _layer.py_, the layer does the same towards _score.py_. When a collision occurs, the score of the robot changes as a consequence. A TOML file (_l.toml_) configures which objects will take effect on the score if a robot collides against them. That configuration file also gives the scoring parameters associate to each object, which can be positive or negative.

The script requires a mandatory parameter, which is the name of a simulation. In this way, _layer.py_ can find the name of the folder where _l.toml_ is located. With ```findSimuPath(simuName)``` function, the layer searches in the _config_ file into _.morse_ folder (_.morse_ is in the home of machine, it's hidden). This file contains the name of each simulation, created on the machine, and the path associated with the simulation, where _g.toml_ and _l.toml_ are present.

When _layer.py_ receives a message from _collision.py_, it checks if the object is present within the configuration file. If so, the layer communicates to the score script the name of the robot, the scoring and the stop value associated with the object. If the received list of objects contains more than one object, _layer.py_ counts the total score and the stop value of all the objects in the list and sends to the scoring script only one message. The message contains robot's name, the score and the boolean value are separated by a dot; there is an EOT character at the end of each message.

There is also the possibility to use the layer without sending messages to _score.py_, even if a collision occurred. To do it, modify _l.toml_: leave only the first line ```[layer]``` and don't specify any object, otherwise leave blank the file. In this way scoring is only based on the initial score and on a constant, that multiplies the time, because layer doesn't communicate anything to _score.py_.

### score.py

_score.py_, as collision script, only works if a simulation is running. In fact, it obtains robots' names from the simulation and by default it gives an initial score of 100 points to each robot, if not otherwise specified in the simulation configuration file. The script also records a timestamp at the beginning of its execution, to take into account the time for the score. Collisions that affect the score of a robot are received from _layer.py_. The script is connected via socket to _server.py_: it begins its execution after the 'Start' message of the server. After that the communication with the server is opened, _score.py_ sends its name to it, as the other clients.

Parameters, except the first one, can be configured through the TOML file that configures the characteristics of a game (see _tutorial.toml_ for an example) or they can be set when the script is launched. If they are set in both ways, the second ones are that taken into account.

Useful parameters include:

* time of the simulation to consider, expressed as an integer number and in seconds;
* score accounting options; they are 2 boolean values; the first value allows to calculate scoring until time runs out, the second value allows to calculate scoring until a robot reaches zero points.

The first parameter can't be passed with the TOML file and it's the name of a simulation as in the layer. _score.py_ has the same function of _layer.py_ to find the path from the name of the simulation. To find the TOML file (its name represents the name of the game as _tutorial.toml_), _score.py_ needs the path of _g.toml_, where the name of the configuration file is set.

The score is calculated by the formula:

> initial score + k * time + sum(n * p)

where

* k is a constant
* n is the number of collisions
* p is the penalty associated to the hit object.

The value of _k_ and the initial score can be set in the TOML file that defines the characteristics of a simulation, otherwise their default values are: k = 0, initial score = 0.

If a robot collides with an object whose stop value set to true, all its components (sensors and actuators) are deactivated with ```stopRobot(simu, robot)``` function. If a robot reaches zero points and a _stop_ flag is set to true, it's also stopped. The flag can be set in the TOML file as the constant _k_, its default value is false. A stop flag set to true is useful to automatically terminate the simulation after the object is reached, which is usually a target object.

### Output of score.py

The script prints in a formatted output robots' names, their score and the time passed from the beginning of its execution.

![stampa](https://github.com/danieledema/eduMorse/blob/master/wikiImages/stampa.JPG)