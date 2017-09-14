* **State representation**   
This module manages the state representation that will be fed to the agent.   
States class naming: 
 
``` 
M = Map 
P = Player 
S = Stairs 
D = Doors 
H = Heatmap 
Sn = Snake 
each layer is separated by an underscore 
each classname is terminated by _StateGenerator 
example: M_P_SD_H_StateGenerator 
``` 
   
* **Reward functions**   
This module manages the reward function that will give a score to every agent transition.   
Reward class naming: 
 
``` 
what is considered in the reward computation 
A = All the infos from get_infos are considered 
E = Exploring a new part of the map 
D = Descending the stairs 
Ps = Player standing Still 
Pp = Past player Positions 
 
other stuff 
W/nW = Weighted/not Weighted 
C = Clipped 
R = a Reset condition is present 
``` 
    
* **Network models**   
This module manages the structure of the neural network that will form the mind of the agent.   
Network class naming:

```
ModelReshapers
 Sl = Single layer
 Ml = Multi layer
 R = Reshape
 Nr = No reshape
 St = Stacking
 F = Flatten

ModelBuilders
 A = Atari DeepMind model structure
 De = Dense model structure
 T = Three Towers model structure
 lT = Three Towers with line vision model structure

ModelManagers
 nL = number of layers (e.g. 5L)

 each feature is separated by an underscore
 each classname is terminated by _ModelReshaper or _ModelBuilder
 example: Ml_R_F_ModelReshaper
 your ModelManager should inherit from both a ModelReshaper and a ModelBuilder
```

* **Experience memory**  
This module manages the agent memory of his past state transitions, which includes actions taken and rewards received.

* **Agents**  
This module manages the different implementations of the agent.

* **Logging**  
This module manages the logging of the agent actions. Logs can be printed to various streams (std-out, file...) and
filtered by verbosity levels. This module also provides a way to trace the execution time of section of code; its most notably
use is monitoring the speed and performance of the model updates during training.

* **UI**  
This module manages the user interface for Rogueinabox. Since the screen updates require time it is recommended to train with
UI turned off and just parse the logfile to retrieve information about the current state of a training. Nevertheless sometimes it might
be useful to watch what the agent is doing to hunt down bugs or just to see the result of a training in action.
We provide two different implementation of the UI, one is a TKInter GUI (for desktop uses) and one is a Curses UI (for remote headless server uses).



