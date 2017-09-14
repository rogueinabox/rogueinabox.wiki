The script is configurable with a config file.   
You can specify wich config file to use with the -c cli option (defaults to configs/rboxrc)

This is the structure of a config file, with comments:

```
[General]
# rogue executable path
rogue = rogue
# rogomatic executable path
rogomatic = rogomatic
# the mode; can be play or learn
mode = play
# the agent; must be a classname from agents.py
agent = UserAgent
# the user interface; can be tk or curses
userinterface = tk
# verbosity level
verbose = 3
# enable remote debug
remote_debug = True
# enable the ui (tk or curses)
gui = True
# the delay between each action in gui mode (in ms)
gui_delay = 100

[State]
# the state generator; must be a classname from states.py
state_generator = M_P_D_S_Sn_StateGenerator

[Model]
# the model manager; must be a classname from models.py
model_manager = T_5L_Ml_Nr_ModelManager

[Reward]
# the reward generator; must be a classname from rewards.py
reward_generator = E_D_Ps_Pp_W_RewardGenerator
 
[History] 
# the history manager; must be a classname from history.py 
history_manager = FIFORandomPickHM 
# enable history saving (uses more ram) 
save_history = False 
# history size at wich the training starts 
minhist = 5000 
# maximum history size 
histsize = 100000 
 
 
[Training] 
# training parameters 
initial_epsilon = 1 
final_epsilon = 0.001 
epsilon = 1 
explore_steps = 500000 
batchsize = 32 
gamma = 0.99 
# disable illegal actions 
#(walking against walls and descending without stairs beneath) 
only_legal_actions = False 
``` 
If a field is omitted the default value will be used. 
 
These are the config files provided, with a brief explanation: 
 
* **rboxrc**   
The default config file, with comments. Starts in user mode. 
 
* **escaperoom.cfg**   
Try to escape the first room
 
* **explore.cfg**   
Try to explore the first floor as much as possible 
 
* **descend.cfg**   
Try to explore and descend as much as possible 
 
* **judged.cfg**   
Same as descend.cfg, but saving scores 
 
* **qlearner_run.cfg**   
Load a trained model and use it 
 
* **plotter_run.cfg**   
Plot the agent behaviour as an heatmap 
Works only with 3 layers states 
Makes sense only with non reshaped, no memory states 
 
* **build_history.cfg**   
Save a raw history without training and convert 
it later to the desired state representation 
 
* **stalkomatic.cfg**   
Build an history for supervised learning using 
Rogomatic as the expert player 
 
 
At the moment most of the parameters are customizable from a config file,    
if you want further customization you will need to edit the code.