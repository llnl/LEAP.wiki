## Dependencies
To use LEAP, you must install the following packages

[PyTorch](https://pytorch.org/get-started/locally/)

[cmake version 3.0 or newer](https://cmake.org/download/)

[CUDA toolkit 11.7 or newer](https://developer.nvidia.com/cuda-downloads)

Linux: gcc compiler

Windows: [Visual Studio 2019](https://my.visualstudio.com/Downloads?q=visual%20studio%202019&wt.mc_id=o~msft~vscom~older-downloads)
(be sure to check the box that says "Desktop development with C++")



## Installation
To install LEAP package, use pip command: 

$ pip install .    

It is strongly recommended to run "pip uninstall leapct" if you have installed the previous version.  If you run into an installation error, please re-run the install with the "-v" argument, i.e.,

$ pip install -v .

If this doesn't help resolve your issue, please open an issue and we'll see if we can help.

## Installation on Livermore Computing (Intel/Linux)

To install LEAP on Livermore Computing, proper modules should be loaded first. To enable GPU features, the installation should be performed under the compute node where nvidia-smi is available. For example,  

$ salloc --partition=pbatch --time=1:00:00  
$ module load gcc/8.3.0  
$ module load cuda/11.7.0   
$ pip install .  


## Installation on Livermore Computing (IBM PowerAI)

$ bsub -G mlct -W 1:00 -Is bash  
$ module load gcc/8.3.0  
$ module load cuda/11.7.0   
$ pip install .  


## Usage
Please see our example scripts in the "demo_leaptorch" directory: test_recon_NN.py, test_project_and_FBP.py, and test_recon_TV.py

below is an example run

$ python test_recon_NN.py

We also highly recommend looking at the example scripts in the "demo_leapctype" directory.  These contain examples of specifying other geometries and other use cases.


