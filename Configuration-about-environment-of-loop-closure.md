Welcome to the Loop_Closure_Detection_ML wiki!
This blog is about how to configure Environment on Ubuntu16.04 for deep learning.We prepare to learn to close a loop. We will see what happens.
Environment configuration
(Ubuntu16.04 + cuda + cudnn + nccl + tensorflow)

Nvidia_Linux_x86_64-450.80.02 Check matched nvidia through accessing [this link.](https://www.nvidia.com/Download/index.aspx?lang=en-us)
* cuda9.0
* gcc-5.4
* cudnn7.0
* Bazel0.10.0
* Nccl2.2

# 1: Set up nvidia-450.80.02
Enter command line interface by typing `Ctrl-Alt+F1`

`sudo chmod a+x NVIDIA-Linux-x86_64-375.20.run`

`sudo ./NVIDIA-Linux-x86_64-375.20.run –no-opengl-files –no-x-check –no-nouveau-check`

keep on typing no when confronting with yes or no choices.
`sudo reboot`
# 2: Set up cuda
It is not necessary to downgrade the gcc version.
Downgrade GCC version from 5 or higher to 4.8.
check gcc version by typing 

`gcc --version`

`cd /usr/bin`

`sudo rm gcc`

`sudo ln -s gcc-5 gcc`

`sudo rm g++`

`sudo ln -s g++-5 g++`

then check gcc version again
start to set up cuda and configure environment
`sudo chmod a+x cuda_9.0.176_384.81_linux.run`
`sudo ./cuda_9.0.176_384.81_linux.run` replace older one with your cuda version.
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
`sudo gedit ~/.bashrc`

`export CUDA_HOME=/usr/local/cuda`

`export PATH=$PATH:$CUDA_HOME/bin`

`export LD_LIBRARY_PATH=/usr/local/cuda-9.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}`

and then `source ~/.bashrc`
# 3: Install cuDNN
If you want to use gpu to accelerate tensorflow, in addition to installing CUDA, cuDNN must also be installed. Like cuda, go to the official website of nvidia to download the cuDNN installation package. You could not download it directly. You need to register first, and then do a questionnaire, which is a little troublesome. I am following the version of cuDNN v7.0 Library for Linux.

`tar -xvf cudnn-8.0-linux-x64-v5.1.tgz`

The installation of cuDNN is relatively simple, after decompression, copy the corresponding files to the corresponding CUDA directory.


`sudo cp cuda/include/cudnn.h /usr/local/cuda/include/`

`sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64/`

`sudo chmod a+r /usr/local/cuda/include/cudnn.h`

`sudo chmod a+r /usr/local/cuda/lib64/libcudnn*`

After finishing configuration of cuda and cudnn, go to check the version in terminal.

`nvcc --version`

`cat /usr/local/cuda/version.txt`

`cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2`

# 4: Install nccl
Install nccl refer to [this artical](https://tech.amikelive.com/node-735/how-to-install-nvidia-collective-communications-library-nccl-2-for-tensorflow-on-ubuntu-16-04/) for installation steps.Download NCCL source package from [NCCL github](https://link.zhihu.com/?target=https%3A//developer.nvidia.com/compute/machine-learning/nccl/secure/v2.1/prod/nccl_2.1.15-1cuda9.1_x86_64), which has several open source nccl available which can not access from NVIDIA website.And put into the installer directory.
## 4.1: Extract the tar file

`tar -xvf nccl_2.1.15-1+cuda9.1_x86_64.txz`
## 4.2: Copy the extracted directory to /usr/local

`$ sudo mkdir -p /usr/local/nccl-2.2`

`$ sudo cp -vRf nccl_2.1.15-1+cuda9.1_x86_64/* /usr/local/nccl-2.2`
## 4.3: Add NCCL library into LD_LIBRARY_PATH
`sudo gedit ~/.profile` 

`LD_LIBRARY_PATH=“/usr/local/nccl-2.1:/usr/local/cuda-9.1${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"` 

## 4.4: And then Create symbolic link for NCCL header file

`sudo ln -s /usr/local/nccl-2.1/include/nccl.h /usr/include/nccl.h`

And so far we complete all the package we need. Let's start to configure tensorflow1.8.0 by Pre-compilling from source.
# 5: Configure Tensorflow from source:
## 5.1: Download bazel(version 0.10.0):

* `cd ~/`

* `wget https://github.com/bazelbuild/bazel/releases/download/0.10.0/bazel-0.10.0-installer-linux-x86_64.sh`

* `chmod +x bazel-0.10.0-installer-linux-x86_64.sh`

* `./bazel-0.10.0-installer-linux-x86_64.sh --user`

* `echo 'export PATH="$PATH:$HOME/bin"' >> ~/.bashrc`

Reload environment variables 

* `source ~/.bashrc`

* `sudo ldconfig`

## 5.2: Start the process of building TensorFlow by downloading latest tensorflow 1.8.0.
* `cd ~/`
* `git clone https://github.com/tensorflow/tensorflow.git`
* `cd tensorflow`
* `git pull`
* `git checkout r1.8`
* `./configure`

`Please input the desired Python library path to use.  Default is [/usr/local/lib/python2.7/dist-packages] `

`Do you wish to build TensorFlow with jemalloc as malloc support? [Y/n]: Y`

`Do you wish to build TensorFlow with Google Cloud Platform support? [Y/n]: Y`

`Do you wish to build TensorFlow with Hadoop File System support? [Y/n]: Y`

`Do you wish to build TensorFlow with Amazon S3 File System support? [Y/n]: Y`

`Do you wish to build TensorFlow with Apache Kafka Platform support? [Y/n]: Y`

`Do you wish to build TensorFlow with XLA JIT support? [y/N]: N`

`Do you wish to build TensorFlow with GDR support? [y/N]: N`

`Do you wish to build TensorFlow with VERBS support? [y/N]: N`

`Do you wish to build TensorFlow with OpenCL SYCL support? [y/N]: N`

`Do you wish to build TensorFlow with CUDA support? [y/N]: Y`

`Please specify the CUDA SDK version you want to use, e.g. 7.0. [Leave empty to default to CUDA 9.0]: 9.1`

`Please specify the location where CUDA 9.1 toolkit is installed. Refer to README.md for more details. [Default is /usr/local/cuda]: /usr/local/cuda-9.1`

`Please specify the cuDNN version you want to use. [Leave empty to default to cuDNN 7.0]: 7.1.3`

`Please specify the location where cuDNN 7 library is installed. Refer to README.md for more details. [Default is /usr/local/cuda-9.1]:/usr/lib/x86_64-linux-gnu`

`Do you wish to build TensorFlow with TensorRT support? [y/N]: N`

`Please specify the NCCL version you want to use. [Leave empty to default to NCCL 1.3]:2.1.15`

`Please specify the location where NCCL 2 library is installed. Refer to README.md for more details. [Default is /usr/local/cuda-9.1]: /usr/local/nccl-2.1`

`Please specify a list of comma-separated Cuda compute capabilities you want to build with.`

`You can find the compute capability of your device at: https://developer.nvidia.com/cuda-gpus.`

`Please note that each additional compute capability significantly increases your build time and binary size. [Default is: 3.7,3.7]3.7`

`Do you want to use clang as CUDA compiler? [y/N]: N`

`Please specify which gcc should be used by nvcc as the host compiler. [Default is /usr/bin/gcc]: /usr/bin/gcc`

`Do you wish to build TensorFlow with MPI support? [y/N]: N`

`Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -march=native]: -march=native`

`Would you like to interactively configure ./WORKSPACE for Android builds? [y/N]: N`

## 5.3: Build TensorFlow with GPU support

Since the GCC version is >= 5.0
`bazel build --config=opt --define framework_shared_object=true tensorflow:libtensorflow_cc.so`

## 5.4: Configure other environment
`sudo apt-get install autoconf automake libtool`
`git clone https://github.com/doxygen/doxygen.git`
`cd doxygen`
`mkdir build`
`cd build`
`cmake ..`
`make -j4`
`sudo make install`

## 5.5: Install Protocal Buffers-3.5
http:://github.com/protocolbuffers/protobuf/tag/v3.5.0

`./configure`
`make`
`make install`
`protoc --version`

## 5.4: Create the .whl file from the bazel build (We create a directory named tensorflow-pkg)
* `$ mkdir tensorflow-pkg`
* `$ ./bazel-bin/tensorflow/tools/pip_package/build_pip_package tensorflow-pkg`
# 6: Create virtualenv environment for tensorflow (Virtualenv location: ~/virtualenv/tensorflow)
* `$ virtualenv ~/segmappyenv`
* `$ source ~/segmappyenv/bin/activate`
* `(segmappyenv)$ pip install --upgrade pip`
* `(segmappyenv)$ pip install catkin_pkg empy pyyaml`


* `source ~/segmappyenv/bin/activate`
* `cd tensorflow-pkg && ls -al`
* `pip install setuptools==44.0.0`
* `pip install tensorflow-1.8.0-cp27-cp27mu-linux_x86_64.whl`


* `mkdir tensorflow-pkg`
* `./bazel-bin/tensorflow/tools/pip_package/build_pip_package tensorflow-pkg`
## 6.1: 
Compiling tensorflow_ros_cpp
`cd ~/segmap_ws`
`catkin build tensorflow_ros_cpp`

If the error is about failure of finding path of tensorflow

#`set(TF_BAZEL_LIBRARY “CATKIN_DEVEL_PREFIX/…/libtensorflow_cc.so” CACHE STRING “Path to the bazel-compiled Tensorflow C++ library”)`
#`set(TF_BAZEL_SRC_DIR “${CATKIN_DEVEL_PREFIX}/…/tensorflow-include-base” CACHE STRING “Path to the Tensorflow sources directory”)`
Change compliling path in CMakeLists.txt in tensorflow_ros_cpp package. The sample is lised below.
#set(TF_BAZEL_LIBRARY "/home/haotian/installers/tensorflow/tensorflow-1.8.0/bazel-bin/tensorflow/libtensorflow_cc.so" CACHE STRING "Path to the bazel-compiled Tensorflow C++ library")
#set(TF_BAZEL_SRC_DIR "/home/haotian/installers/tensorflow/tensorflow-1.8.0" CACHE STRING "Path to the Tensorflow sources directory")


we need to source environment again
* `source ~/segmappyenv/bin/activate`
* `cd tensorflow-pkg && ls -al`
* `pip install setuptools==44.0.0`
* `pip install tensorflow-1.8.0-cp27-cp27mu-linux_x86_64.whl`

## 6.2:
copy ~/tensorflow/bazel-bin/tensorflow/libtensorflow_framework.so to ~/segmap_ws/devel/lib

//pay attention on error when we import tensorflow from tf,
* `ImportError: libcusolver.so.9.0: cannot open shared object file: No such file or directory`


* `Failed to load the native TensorFlow runtime.`
we can solve that error by `sudo ldconfig /usr/local/cuda-9.0/lib64`


_REFERENCE_
[install reference link1](https://tech.amikelive.com/node-746/guide-installing-tensor-flow-1-8-with-gpu-support-against-cuda-9-1-and-cudnn-7-1-on-ubuntu-16-04/)
[install reference link2](https://medium.com/@Oysiyl/install-tensorflow-1-8-0-with-gpu-from-source-on-ubuntu-18-04-bionic-beaver-35cfa9df3600)