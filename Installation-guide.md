## Installation Guide

### CUDA Toolkit installation
CUDA Toolkit is necessary if you want to utilize your NVIDIA GPU for tensors operations.
Check if you have a compatibel GPU here: https://developer.nvidia.com/cuda-gpus
CUDA Toolkit used when development on this project: CUDA 10.2
Other versions should work too but not assured.
Installation guide for Windows and Linux: https://docs.nvidia.com/cuda/index.html#installation-guides

### Pythorch installation
If pythorch is not installed, follow the guide found on the official Pythorch website for installing the correct version for your machine.
Different versions are available, both with support of different CUDA versions and only CPU support.
Pythorch packages version used when developing this project: "torch===1.7.0 torchvision===0.8.1 torchaudio===0.7.0"
Official starting guide: https://pytorch.org/get-started/locally/

### Install required packages
Run "pip install -r requirements.txt" for installing the lasts of the required packages for this project.

If you use a Python version older then  3.2, run this program for installing ulterior needed packages:
"pip install argparse pathlib".
