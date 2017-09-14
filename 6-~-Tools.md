Rogueinabox comes with some userful tools that we wrote during development/research
They are located in the tools/ folder.
Most of them should be launched in the assets/ directory and/or edited with the path of
the file you want to target.

* **gputest.py**  
Check if you are currently using the GPU for training  
this test is taken from Theano documentation

* **TrainOnHistory.py**  
Train on a saved history file  
edit with the desired model before use

* **history_composition.py**  
Analyze the composition of a saved history file

* **loss_plot.py**  
Parse the log file and plot how the loss varies

* **plot_scores_means.py**  
Parse the score files and plot how the loss varies

* **save.py**  
Archive the current training results

* **watch_script**  
Check the current training progress  
use `watch -n 0.5 ./watch_script`

* **progress_flask.py**  
Mini web server to host the watch script  
the html template is in templates/
