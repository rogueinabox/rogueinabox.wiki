* **History**  
The history object in memory and consequently the history.pkl
file is big (some GBs depending on the history size) 
so it might cause memory issue or slow down when saving.  
Also when saving, double the amount of memory is required.  
To get around this you might want to reduce the history size
and/or disable saving/loading of the history in the config file.
