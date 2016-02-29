### What
The darknet framework provides a classifier interface called **imagenet** ( `./darknet imagenet` ). You can train a few provided configurations explained below to do representation learning with convolutional neural nets. Joseph has a [**really nice guide**](http://pjreddie.com/darknet/imagenet/) for training [ImageNet data](http://image-net.org) typically from the various [ILSVRC challenges](http://image-net.org/challenges/LSVRC/). You can pull data from ImageNet if you would like for data to train on, [make an account first](http://image-net.org/signup). Vic has ISVRC2012 data @ Nevis (~150GB) that he can point you to if you don't want to suffer the slower download speeds from ImageNet. 

### Options (ones Vic has tried...)
* `alexnet.cfg`
 * 5 convolutional layers, followed by 3 fully connected layers segmented with dropout
 * Trained successfully 3 ImageNet samples (fish,shawl,clock) almost trivially. AlexNet converges fast.
 * Trained successfully 3/4/5 samples so far of uB single particle

* `darknet.cfg`
 * 7 convolutional layers with comparable accuracy to AlexNet
 * Train **this** model and use **yolo-tiny** for the detection layer. Before that you have to remove a few of the final layers with the partial command.
 * Sucessful with 4 to 7 classes of uB.

* `extraction.cfg`
 * The full YOLO classification model before training detection layers
 * Have yet to sucessfully train imagenet or uB classes with this model both with and without pre-training.

### How
 * Always change the number of connected layer output to the number of trained classes.
 * Manually edit the source of `imagenet.c` to reflect the number of classes train. You must provide a label file in addition to a file which contains a list of paths to the images. The software will match the file to the label for you by searching the substring of the file from the label, don't worry.
 * ??

### Run
 * `./darknet imagenet train cfg/[config] (optional pre-trained weights)`