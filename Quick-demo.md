Quick demo
----------- 
Pre-trained weights are included in assets/weights.h5.

For a quick demonstration run:

```
. .env/bin/activate #activate the virtualenv
./run.py -c configs/qlearner_run.cfg
deactivate #(when done)
```

With this weights the agent is far from perfect but often (not always) it manages to explore multiple rooms, navigate corridors and even descend stairs.

pressing 'r' will reset the rogue instance  
pressing 'q' will exit

example of a good run:  
![rogue gif](https://raw.githubusercontent.com/rogueinabox/rogueinabox/master/assets/good_rogue.gif)
