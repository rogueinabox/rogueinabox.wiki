1. Install system wide dependencies:   
    * python3    
    * python3-dev    
    * virtualenv    
    * python3-tk/curses (only if you want an ui)    
    * [Cuda](http://docs.nvidia.com/cuda/cuda-installation-guide-linux) and [cuDNN](https://developer.nvidia.com/cudnn) (if you want to use a gpu for training) 
    * [libgpuarray](http://deeplearning.net/software/libgpuarray/installation.html) (if you want to use Theano with a gpu [suggested])   
You don't need to install pygpu, it will be installed automatically by make. 
 
 
2. Go to the main project dir:    
    * `cd rogueinabox`    
 
3. Create the virtualenv and the others python requirements inside of it:    
    * `make install`    
 
4. Configure Keras and Theano (or Tensorflow if you prefer):    
 
    Example config files: 
* ~/.keras/keras.json 
```
{ 
  "image_data_format": "channels_first",
  "floatx": "float32",
  "backend": "theano",
  "epsilon": 1e-07                              
}                                                                   
```

* ~/.theanorc 

``` 
[global]
device = cuda  # if you want to use gpu, otherwise set this to cpu
floatX = float32

[cuda]
root = /usr/local/cuda  # update this with your path

[lib]
cnmem = 1                                                                   
```
6. Rogue binaries:  
You will need a copy of Rogue binaries, check out the relevant [Wiki Section](https://github.com/rogueinabox/rogueinabox/wiki/7-~-Binaries).
Be aware that `make run` expect to find a rogue binary in the same folder of `run.py`.

6. Run rogueinabox:
* Automatic:
```
make run #will activate the virtualenv for you and use the default options
```
* Manual:
```
. .env/bin/activate #activate the virtualenv
./run.py -c configs/configfile.cfg
deactivate #(when done)
```