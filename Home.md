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
A large data drive is present on an ECEFTL lab machine with space allocated for Creative Inquiry use.  This data drive is for use with code, datasets, resulting images, and any other relevant information that needs to be stored in a permanent location.  Each CI member will be given access to this data partition and will be given a directory solely dedicated for their own storage.  This should be where all data should be placed that needs to be stored long term or shared with the CI leaders, etc.  \textbf{DO NOT} go into other user's directories and remove or create any data.  Only manipulate the data that is in your directory.

The directories are created with a user `dlbd` for which you will use when issuing commands like `scp` or `sftp` to copy data to/from your local machine to Palmetto to this machine.  The following commands will allow you to copy files to/from your local machine to palmetto, to the lab machine, and to/from palmetto and the lab machine.

```
# Use these commands to copy files between your local machine and palmetto
scp <local-path-to-file> <cu-username>@user.palmetto.clemson.edu:<destination-directory>
scp <su-username>@user.palemtto.clemson.edu:<path-to-file> <local-destination-directory>

# Use these commands to copy files between your local machine and the lab machine
scp <local-path-to-file> dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/users/<cu-username>/<destination-directory>
scp dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/<cu-username>/<path-to-file> <local-destination-directory>

# Use these commands to copy files between your palmetto and the lab machine
scp <cu-username>@user.palmetto.clemson.edu:<path-to-file> dlbd@eceftl10.ces.clemson.edu:/data/ci-dlbd/users/<cu-username>/<destination-directory>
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
To be added.