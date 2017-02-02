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

Now we need to edit the Makefile so that the compilation is performed with OpenCV, CUDA, and cuDNN.