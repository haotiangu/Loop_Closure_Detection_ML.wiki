Welcome to the Loop_Closure_Detection_ML wiki!
This blog is about how to configure Environment on deep learning.
Ubuntu16.04+cuda+cudnn+nccl+tensorflow

Nvidia_Linux_x86_64-450.80.02
cuda9.0
gcc-4.8
cudnn7.0
Bazel0.10.0
Nccl2.2

# 1:set up nvidia-450.80.02
Enter command line interface by typing `Ctrl-Alt+F1`
`sudo chmod a+x NVIDIA-Linux-x86_64-375.20.run`
`sudo ./NVIDIA-Linux-x86_64-375.20.run –no-opengl-files –no-x-check –no-nouveau-check`
keep on typing no when confronting with two choices.
`sudo reboot`
# 2： set up cuda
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
