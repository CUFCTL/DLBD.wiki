Below you will find instructions on how to install Darknet and set all dependencies and modules correctly for use on the Palmetto Cluster.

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
module add gcc/6.1.0 anaconda/4.2.0
module add opencv/2.4.9 ffmpeg/2.4
module add cuda-toolkit/8.0.44 cuDNN/8.0v5.1
```

## Installation of Darknet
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
LDFLAGS+= -L/software/cuda-toolkit/7.5.18/lib64 -lcuda -lcudart -lcublas -lcurand
endif

ifeq ($(CUDNN), 1)
COMMON+= -DCUDNN -I/scratch2/${USER}/DeepROAD/cuDNNv5.1_CUDAv7.5/include/
CFLAGS+= -DCUDNN
LDFLAGS+= -L/scratch2/${USER}/DeepROAD/cuDNNv5.1_CUDAv7.5/lib64/ -lcudnn
endif
```