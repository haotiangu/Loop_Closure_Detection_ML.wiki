Welcome to the Loop_Closure_Detection_ML wiki!
This blog is about how to configure Environment on deep learning.
Environment configuration
(Ubuntu16.04 + cuda + cudnn + nccl + tensorflow)

Nvidia_Linux_x86_64-450.80.02
* cuda9.0
* gcc-4.8
* cudnn7.0
* Bazel0.10.0
* Nccl2.2

# 1:set up nvidia-450.80.02
Enter command line interface by typing `Ctrl-Alt+F1`
`sudo chmod a+x NVIDIA-Linux-x86_64-375.20.run`
`sudo ./NVIDIA-Linux-x86_64-375.20.run –no-opengl-files –no-x-check –no-nouveau-check`
keep on typing no when confronting with yes or no choices.
`sudo reboot`
# 2： set up cuda
It is not necessary to downgrade the gcc version.
Downgrade GCC version from 5 or higher to 4.8.
check gcc version by typing `gcc --version`
`cd /usr/bin`
`sudo rm gcc`
`sudo ln -s gcc-5 gcc`
`sudo rm g++`
`sudo ln -s g++-5 g++`
then check gcc version again
start to set up cuda and configure environment
`sudo ./cuda_8.0.44_linux.run` replace older one with your cuda version.
Keep on typing enter key. 
`Do you accept the previously read EULA?`
`accept/decline/quit: accept`

`Install NVIDIA Accelerated Graphics Driver for Linux-x86_64 367.48?`
`(y)es/(n)o/(q)uit: n`

`Install the CUDA 8.0 Toolkit?`
`(y)es/(n)o/(q)uit: y`

`Enter Toolkit Location`
`[ default is /usr/local/cuda-8.0 ]:`

`Do you want to install a symbolic link at /usr/local/cuda?`
`(y)es/(n)o/(q)uit: y`

`Install the CUDA 8.0 Samples?`
`(y)es/(n)o/(q)uit: y`

Declare environment variables
`sudo getit ~/.bashrc`
`export CUDA_HOME=/usr/local/cuda`
`export PATH=$PATH:$CUDA_HOME/bin`
`export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}`
and then `source ~/.bashrc`
# 3: set up cuDNN
If you want to use gpu to accelerate tensorflow, in addition to installing CUDA, cuDNN must also be installed. Like cuda, go to the official website of nvidia to download the cuDNN installation package. You could not download it directly. You need to register first, and then do a questionnaire, which is a little troublesome. I am following the version of cuDNN v7.0 Library for Linux.

`tar -xvf cudnn-8.0-linux-x64-v5.1.tgz`

The installation of cuDNN is relatively simple, after decompression, copy the corresponding files to the corresponding CUDA directory.
`sudo cp cuda/include/cudnn.h /usr/local/cuda/include/`
`sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64/`
`sudo chmod a+r /usr/local/cuda/include/cudnn.h`
`sudo chmod a+r /usr/local/cuda/lib64/libcudnn*`
# 4: install nccl
Install nccl refer to [this artical](https://tech.amikelive.com/node-735/how-to-install-nvidia-collective-communications-library-nccl-2-for-tensorflow-on-ubuntu-16-04/)for installation steps.[NCCL github](https://github.com/cupy/cupy-release-tools)has several open source nccl available which can not access from NVIDIA website.
`tar -xvf nccl_2.1.15-1+cuda9.1_x86_64.txz`

`$ sudo mkdir -p /usr/local/nccl-2.1`
`$ sudo cp -vRf nccl_2.1.15-1+cuda9.1_x86_64/* /usr/local/nccl-2.1`

`sudo gedit ~/.profile` 
LD_LIBRARY_PATH=“/usr/local/nccl-2.1:/usr/local/cuda-9.1${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"
And then Create symbolic link for NCCL header file.
`sudo ln -s /usr/local/nccl-2.1/include/nccl.h /usr/include/nccl.h`