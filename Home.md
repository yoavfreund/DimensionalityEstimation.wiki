Welcome to the DimensionalityEstimation wiki!

The current experiment is one where we are trying to estimate the dimensionality of image data that is the
face of the performer John Colbert.

The reason we need a real Spark cluster (as opposed to running Spark locally on your laptop) is that the data is large
there are somewhere between 500,000 - 1,000,000 frames, and each frame takes 300X300X2 bytes = 0.18MB which means that the total data is 90-180GB.

To create a Spark Cluster on AWS I use the scripts created by Julaiti Alafat, which can be cloned from here: https://github.com/arapat/spark-notebook

You will need AWS credentials to create a cluster.

Julaiti's scripts are based on the spark script: ec2/spark-ec2, which gives another way to start a cluster.

I (YF) have been having trouble loading the pkl files into a cluster, even if the cluster memory is 300GB and even if I
set the persistence level to MEMORY_AND_DISK.  I am currently stuck at this problem

