Below you will find instructions on how to install Darknet and set all dependencies and modules correctly for use on the Palmetto Cluster.

  * <a href="#explanation">What is Darknet</a>
  * <a href="#module-add">Already installed Darknet on Palmetto</a>
  * <a href="#installation">First time setup of Darknet on Palmetto</a>
  * <a href="#testing">Testing Darknet</a>

<a name="explanation" />
# What is Darknet?
Darknet is an open source neural network framework written in C and CUDA.  It is easy to install and supports CPU and GPU computation.  Some of the important features of Darknet include YOLO (Real-time object detection), Nightmare, and RNNs.  For this creative inquiry, we will be focusing solely on the YOLO piece of the framework; however, if you have interest to explore the others, you are more than welcome to at [Darknet](http://pjreddie.com/darknet/).

Since its inception, YOLO has been built upon leading to YOLOv2 which at the time of this writing is a state-of-the-art, real-time object detection system capable of processing 40-90 FPS with mAP on VOC 2007 of 78.6%.

### How It Works
Apply a single neural network to the full image which divides the image into regions and predicts bounding boxes and probabilities for each region.  Bounding boxes are then weighted by predicted probabilities.

![](http://pjreddie.com/media/image/model2.png)

<a name="module-add" />
# Module Setup
If you have already installed Darknet in your home directory, you may simply need to gain access to a GPGPU node and load the correct modules to get started with using it.  Below is the command to add all the appropriate modules the Darknet was built with.
If you have not yet installed Darknet, continue to <a href="#installation">Installation</a>.

```
# Request a K20 Node
qsub -X -I -v cores=8 -l select=1:ncpus=8:mem=10gb:ngpus=1:gpu_model=k20,walltime=6:00:00
# Request a K40 Node
qsub -X -I -v cores=8 -l select=1:ncpus=8:mem=10gb:ngpus=1:gpu_model=k40,walltime=6:00:00
```
```
module purge
module add gcc/4.8.1 anaconda/4.2.0
module add opencv/2.4.9 ffmpeg/2.4
module add cuda-toolkit/8.0.44 cuDNN/8.0v5.1
```

<a name="installation" />
# Installation (only needs to occur once)
Before trying to install Darknet on Palmetto, make sure to go through the short tutorial on accessing Palmetto which can be found at [[Palmetto Cluster]].  After reading this short documentation you are ready to install.

First, a node with a GPU is required to compile Darknet correctly.  Use the following command to create an interactive job on a node with a GPGPU:

```
# Request a K20 Node
qsub -I -v cores=8 -l select=1:ncpus=8:mem=10gb:ngpus=1:gpu_model=k20,walltime=6:00:00
# Request a K40 Node
qsub -I -v cores=8 -l select=1:ncpus=8:mem=10gb:ngpus=1:gpu_model=k40,walltime=6:00:00
```

Now you will need to add the appropriate modules for dependencies of Darknet.
NOTE: OpenCV and CUDa are optional; however, the framework runs much more efficiently with them installed.
```
module purge
module add gcc/4.8.1 anaconda/4.2.0
module add opencv/2.4.9 ffmpeg/2.4
module add cuda-toolkit/8.0.44 cuDNN/8.0v5.1
```

## Setup Darknet
First clone the Darknet git repository.
```
git clone https://github.com/pjreddie/darknet.git
```

Next, `cd` into the newly created directory:
```
cd darknet
```

Now we need to edit the Makefile so that the compilation is performed with OpenCV, CUDA, and cuDNN.  Use your favorite text editor (hopefully vim) to open the Makefile and make the following changes.

Set GPU, CUDNN, and OPENCV flags to 1
```
GPU=1
CUDNN=1
OPENCV=1
DEBUG=0
```

Add compute architecture for newest architecture
```
ARCH=	-gencode arch=compute_30,code=sm_30 \
		-gencode arch=compute_35,code=sm_35 \
		-gencode arch=compute_50,code=compute_50 \
		-gencode arch=compute_52,code=compute_52 \
		-gencode arch=compute_61,code=compute_61
```

Set paths to palmetto installations of OpenCV, CUDA, and cuDNN
```
ifeq ($(OPENCV), 1)
COMMON+= -DOPENCV
CFLAGS+= -DOPENCV
LDFLAGS+= -L/software/opencv/2.4.9/lib `pkg-config --libs opencv`
COMMON+= -I/software/opencv/2.4.9/include `pkg-config --cflags opencv`
endif

ifeq ($(GPU), 1)
COMMON+= -DGPU -I/software/cuda-toolkit/8.0.44/include/
CFLAGS+= -DGPU
LDFLAGS+= -L/software/cuda-toolkit/8.0.44/lib64 -lcuda -lcudart -lcublas -lcurand
endif

ifeq ($(CUDNN), 1)
COMMON+= -DCUDNN -I/software/cuda-toolkit/cuDNN-8.0v5.1/include/
CFLAGS+= -DCUDNN
LDFLAGS+= -L/software/cuda-toolkit/cuDNN-8.0v5.1/lib64 -lcudnn
endif
```

## Building Darknet
After loading all appropriate modules (this will need to be done every time you log onto Palmetto, cloning the repository and editing the Makefile, the software can then be compiled.  Simply type `make` in the directory with the Makefile.  This process may take a few minutes since we are building with support for OpenCV, CUDA, and cuDNN.

<a name="testing" />
# Testing and Execution of Darknet
Once you have successfully created you environment on a GPGPU node with the correct modules you can test your installation by issuing the following command from the Darknet home directory:

```
./darknet
# Output
usage ./darknet <function>
```

### Run a few examples
Darknet does not come pre-installed with any weights or models that can be used for inference; therefore before running any examples, a set of weights and a model file must be downloaded and placed in the correct directory.  We will be using the yolo.weights file to run the examples.  To download the weights to the correct location (after cloning the Darknet repository and building it) run the following set of commands:

```
# Create a directory for the weights and change to that directory
mkdir /home/${USER}/darknet/weights
cd /home/${USER}/darknet/weights

# Download the weights from pjreddie's website
wget http://pjreddie.com/media/files/yolo.weights
```

With the weights file downloaded (and model file already available in `cfg` directory), can we now run a few tests and make sure that it works correctly.  To use the pretrained network to run a simple object detection, use the following command:

```
# Change to the darknet directory
cd /home/${USER}/darknet

# Run the detector
./darknet yolo test cfg/yolo.cfg weights/yolo.weights data/dog.jpg
```

![](http://pjreddie.com/media/image/Screen_Shot_2016-11-17_at_11.14.54_AM.png)