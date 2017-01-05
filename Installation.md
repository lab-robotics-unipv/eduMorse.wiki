eduMorse has been successfully tested and installed on Debian-based Linux machines. The installer relies on the use of `apt-get` for installing the dependencies.

For informations about installation read [README.md](https://github.com/danieledema/eduMorse/blob/master/README.md).

# Creation of a new project

The `eduMorseCreate.sh` shell script allows to create a new MORSE simulation.  
To create a new simulation run _edumorseCreate.sh_, type in a terminal:

```$ chmod +x edumorseCreate.sh
$ ./edumorseCreate.sh projectName```

The script needs as argument the name of the project to create. The project folder has the same name of the project and inside it there are the same files of _/opt/morseLab/test_toml_. Characteristics of the simulation can be changed  by editing the configuration file _g.toml_ in the project folder. The project folder is created in the same directory of the execution of the script.

# Running the simulation

The `eduMorseRunner.py` Python script allows to execute the utilities of the project, as the server and the score script. It works only if a simulation is previously started.  
To run it, type in a terminal:

```$ chmod +x eduMorseRunner.py
$ ./eduMorseRunner.py projectName```  

The script executes in order _server.py_, _collision.py_, _layer.py_, then it waits for an input from keyboard. Only when all the clients (the robots) are connected to the server, continue the execution of the script typing "start". After the start message, eduMorseRunner executes _score.py_ and the game starts: collisions are detected and score is counted.  
When all the robots reaches zero points or when the time of the simulation runs out, _score.py_ ends its execution. To stop the other scripts press ctrl+C, then eduMorseRunner stops _collision.py_, _layer.py_, _score.py_ and _server.py_ at regular intervals of time of one second. If the starting message is wrong, _score.py_ is not launched and the other scripts are turned off.  
The script needs as parameter the name of the simulation to indicate in _layer.py_ and _score.py_ what is the project in execution.