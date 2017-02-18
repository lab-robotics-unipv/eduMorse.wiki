eduMorse has been successfully tested and installed on Debian-based Linux machines. The installer relies on the use of `apt-get` for installing the dependencies and setting the environment variables.

For informations about installation read [README.md](https://github.com/danieledema/eduMorse/blob/master/README.md).

# Creation of a new project

The `eduMorseCreate.sh` shell script allows to create a new eduMorse simulation.  
To create a new simulation, type in a terminal:

```
$ chmod +x edumorseCreate.sh
$ ./edumorseCreate.sh projectName
```

The script needs as argument the name of the project to create. The project folder has the same name of the project and inside it there are the same files of `/opt/eduMorse/project_template`. Characteristics of the simulation can be changed  by editing the configuration file `simulation.toml` in the project folder. The project folder is created in the same directory of the execution of the script.

# Running the simulation

The `eduMorseRunner.py` Python script allows to execute the utilities of the project, as the server and the score script. It works only if a simulation is previously started.  
To run it, type in a terminal:

```
$ chmod +x eduMorseRunner.py
$ ./eduMorseRunner.py projectName
```

The script executes `server.py`, `collision.py`, `layer.py`, in this order. Afterwards, it waits for an input from keyboard.

When all the clients (the robots) are connected to the server, **continue the execution of the script typing `start`**. After the start message, `eduMorseRunner` executes `score.py` and the simulation starts: collisions are detected and score is accounted for the robots.

When all the robots reach zero points or when the time of the simulation runs out, `score.py` terminates its execution. To stop the other scripts press `Ctrl+C`, then eduMorseRunner stops `collision.py`, `layer.py`, `score.py` and `server.py` at regular intervals of time of one second. If the starting message is wrong, `score.py` is not launched and the other scripts are turned off.

The script needs as parameter the name of the simulation to be used within `layer.py` and `score.py` to identify the project that will be considered.