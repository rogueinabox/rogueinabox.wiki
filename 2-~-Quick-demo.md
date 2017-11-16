Quick demo
----------- 
Pre-trained Theano weights are included in assets/weights.h5. Be aware that you can't use these weights with Tensorflow since they use different formats.

For a quick demonstration run:

```
. .env/bin/activate
./run.py -c configs/qlearner_run.cfg
deactivate
```

With this weights the agent is far from perfect but often (not always) it manages to explore multiple rooms, navigate corridors and even descend stairs.

pressing 'r' will reset the rogue instance  
pressing 'q' will exit

example of a good run:  
![rogue gif](https://raw.githubusercontent.com/rogueinabox/rogueinabox/master/rogueinabox/assets/img/good_rogue.gif)
