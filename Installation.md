eduMorse has been successfully tested and installed on Debian-based Linux machines. The installer relies on the use of `apt-get` for installing the dependencies and setting the environment variables.

Useful environment variables are _host_ and _port number_ of each script that communicates through a socket (`server.py`, `robot.py`, `robot2.py`, `collision.py`, `controller.py`, `viz.py`). These variables are set in the file `.bashrc`, located in the _home_ of your machine; they are called ```EDUMORSE_SCRIPTNAME_VAR```, for example ```EDUMORSE_COLLISION_HOST``` or ```EDUMORSE_COLLISION_PORT```. If you want to change default values, there are two ways to do it. The first one is to modify `.bashrc`, setting the proper values for your case. The other method is to write in a terminal ```export VARIABLE_NAME=VALUE```; this variable is temporary and overwrites the value in `.bashrc`, until the terminal is open. After that the variable returns to its original value. Pay attention to use the same terminal to set the temporary variable and to launch the script that uses it. 

For other informations about installation read [README.md](https://github.com/danieledema/eduMorse/blob/master/README.md).

# Creation of a new project

The `eduMorseCreate.sh` shell script allows to create a new eduMorse simulation.  
To create a new simulation, type in a terminal:

```
$ chmod +x edumorseCreate.sh
$ ./edumorseCreate.sh projectName
```

The script needs as argument the name of the project to create. The project folder has the same name of the project and inside it there are the same files of `/opt/eduMorse/project_template`. Characteristics of the simulation can be changed  by editing the configuration file `simulation.toml` in the project folder. The project folder is created in the same directory of the execution of the script.

# Running the simulation

The `eduMorseRunner.py` Python script allows to execute the utilities of the project, as the server and the script that calculates the score. It works only if a simulation is previously started.  
To run it, type in a terminal:

```
$ chmod +x eduMorseRunner.py
$ ./eduMorseRunner.py projectName
```

The script executes `server.py`, `collision.py` in this order. Afterwards, it waits for an input from keyboard.

When all the clients (the robots) are connected to the server, **continue the execution of the script typing `start`**. After the start message, `eduMorseRunner` executes `controller.py` and `viz.py` then the simulation starts: collisions are detected and score is accounted for the robots.

When all the robots reach zero points or when the time of the simulation runs out, `controller.py` terminates its execution. To stop the other scripts press `Ctrl+C`, then eduMorseRunner stops `collision.py`, `controller.py`, `viz.py` and `server.py` at regular intervals of time of one second. If the starting message is wrong, `controller.py`  and `viz.py` are not launched and the other scripts are turned off.

The runner needs as parameter the name of the simulation to be used within `server.py` and `controller.py` to identify the project that will be considered.