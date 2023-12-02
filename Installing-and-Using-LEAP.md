## Dependencies
To use LEAP, you must install the following packages

[pybind11](https://pybind11.readthedocs.io/en/stable/installing.html)

[PyTorch](https://pytorch.org/get-started/locally/)


## Installation
To install LEAP package, use pip command: 

$ pip install .    

It is strongly recommended to run "pip uninstall leapct" if you have installed the previous version.  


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
Please see our example code in "demo" directory: test_library.py and test_recon.py   

below is an example run (assuming that FORBILD_head_64.npy exists in "sample_data" directory)  

$ python test_recon_NN.py --proj-fn sample_data/FORBILD_head_64_sino.npy --param-fn sample_data/FORBILD_head_64_param.cfg 

 
## Resource
The python binding uses pybind11.  Information about this python-c++ binding can be found below.
https://realpython.com/python-bindings-overview/  
https://pytorch.org/tutorials/advanced/cpp_extension.html  
