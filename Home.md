Welcome to the Deep Learning/Big Data wiki!

1. <a href="#what">What is DLBD-CI?</a>
1. <a href="#prelim">Preliminary Actions</a>
1. <a href="#cispace">Creative Inquiry Data Space</a>
1. <a href="#professional">Professional Development</a>
1. <a href="#activities">Student Involvement</a>
1. <a href="#related">Related Research</a>

<a name="what" />

## What is DLBD-CI?

Deep Learning is currently a very popular paradigm of machine learning research used for applications like image processing, natural language processing, and vehicle control (just to name a few).  Deep Learning has become so successful in recent years due in part to the availability of modern high-performance computing resources such as GPGPUs, but also because of the sudden influx of massive amounts of data for training huge neural networks.  The goal of this Creative Inquiry is to expose students to Deep Learning, gain an understanding of how networks operate, understand how network creation and performance is directly affected by the training set as well best practices for designing training sets to meet specific goals.  Students should expect exposure to high-performance computing hardware, cutting-edge machine learning software, and sensors used in dataset creation.

<a name="prelim" />

## Preliminary Actions
1. Obtain a Palmetto Account.  This can be done by going to [Palmetto Cluster](https://www.palmetto.clemson.edu/palmetto/) and click 'New Account' in the green box.  In the advisor box, enter 'Melissa Smith' and in research abstract enter 'Deep Learning Creative Inquiry student'.  This may take a few days to take effect, so be patient.  Once you have an account, [[Palmetto Cluster]] can provide some basic information about the Palmetto cluster along with information about installing and using software in the cluster environment.
2. Begin research in your free time about deep learning, dataset creation/manipulation, computer vision, or any topic related to the aforementioned.  Any knowledge gained will help during this creative inquiry.  A few references to get started with deep learning are:

    * [Deep Learning Book](http://www.deeplearningbook.org)
    * [Deep Learning Tutorial](http://deeplearning.net/tutorial/deeplearning.pdf)
    * [A beginner's introduction to deep learning](http://hyperverge.co/a-beginners-introduction-to-deep-learning/)
    * Deep learning lectures are widely available on Youtube.  Exceptional talks are available from the following: Yoshua Bengio, Andrew Ng, etc.

3. If you have never used Git, or need a small refresher, you can read through the material provided in [[Github Introduction]]

<a name="cispace" />

## Creative Inquiry Data Space
A large data drive is present on an ECEFTL lab machine with space allocated for Creative Inquiry use.  This data drive is for use with code, datasets, resulting images, and any other relevant information that needs to be stored in a permanent location.  Each CI member will be given access to this data partition and will be given a directory solely dedicated for their own storage.  This should be where all data should be placed that needs to be stored long term or shared with the CI leaders, etc.  **DO NOT** go into other user's directories and remove or create any data.  Only manipulate the data that is in your directory.

The directories are created with a user `dlbd` for which you will use when issuing commands like `scp` or `sftp` to copy data to/from your local machine to Palmetto to this machine.  The following commands will allow you to copy files to/from your local machine to palmetto, to the lab machine, and to/from palmetto and the lab machine.  Make sure that if you are copying files to/from the lab machine that you are either on campus or logged intot eh VPN as it won't work otherwise.  (NOTE: use the -r flag to copy an entire directory from one location to another, instead of file by file)

```
# Local to Palmetto
scp <path-to-file> <cu-username>@user.palmetto.clemson.edu:<destination-directory>
# Palmetto to Local
scp <cu-username>@user.palemtto.clemson.edu:<path-to-file> <destination-directory>

# Local to FCTL Machine
scp <path-to-file> dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/users/<cu-username>/<destination-directory>
# FCTL Machine to Local
scp dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/users/<cu-username>/<path-to-file> <destination-directory>

# Palmetto to FCTL Machine
scp <cu-username>@user.palmetto.clemson.edu:<path-to-file> dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/users/<cu-username>/<destination-directory>
# FCTL Machine to Palmetto
scp dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/users/<cu-username>/<path-to-file> <cu-username>@user.palmetto.clemson.edu:<destination-directory>
```

<a name="professional" />

## Professional Development
[[LaTeX Introduction]]

<a name="activities" />

## Student Involvement
During the semester, students involved in this CI will be exposed to deep learning fundamentals, aide in dataset creation/manipulation for deep learning applications, testing and validation of deep learning models, and investigation of computer vision techniques for enhancing datasets for more optimal training.

<a name="related" />

## Related Research
To be added...
<!---
## Related Research
This creative inquiry will work along side a few graduate students that have done extensive
work in the field of deep learning.  In particular, the research that has been done is 
geared toward autonomous driving, however, other applications can and will be explored as
an effect of the research conducted by this group.  The following are a few images illustrating
the work that has been done in utilizing readily available datasets to train networks for 
the very specific use case of autonomous driving.

**Object Detection**:
The following image illustrates a technique known as bounding box regression being performed
utilizing a deep learning network.  The network first decides what type of objects are
located in the frame and then locates and places a bounding box around them.

![objDetect](https://github.com/CUFCTDLBD/Welcome/blob/master/images/objDetect.png)

You can see that the network has been trained to not only locate vehicles, but pedestrians
as well.  With a much more diverse dataset, the network could identify other object
including stop lights, traffic signs, etc.  The positions of each of the objects is also
given in a pixel-wise notation.  These values will be translated in the future (along with
depth information) to give a 3D representation of the surroundings of the vehicle.

**Segmentation**:
A slightly different type of network was designed and is able to segment the image (color 
the image) based on the objects that it sees.  This network has not been perfected as much
as the object detection, but here are some preliminary results, just to illustrate the motion
of the research.

![segDetect](https://github.com/CUFCTDLBD/Welcome/blob/master/images/segDetect.png)

Notice that the car is colored a different color than the trees which are all colored
differently than the roadway and the pedestrians in the frame.
--->