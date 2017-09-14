Save/Load
-------

The qlearner agents periodically (defaults every 100000 steps) saves its progress in the assets/ folder.   
Saved progress includes:
- **history.pkl**  
The history deque object pickled
- **weights.h5**  
The model weights
- **parameters.csv**  
Some run time parameter (such as current epsilon and iteration number)
- **very_long_logfile.log**  
The same log printed to the terminal (if enabled)

The following files will be loaded at the start of every new instance of the qlearner agent.
If you want to start from scratch or from a partially/pre-trained model you need to
replace/remove the files in the assets/ folder

Note: for replaying an already trained model you will only need the weights.h5 file.

