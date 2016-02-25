Darkness is an "open source neural network framework written in C and CUDA. It is fast, easy to install, and supports CPU and GPU computation" developed by [Joseph Redmon](http://pjreddie.com/static/Redmon%20Resume.pdf) @ [U. Washington](http://www.washington.edu).

***


* **Darknet**  
 * [Installation reference](http://pjreddie.com/darknet/install/), and [source code] (https://github.com/drinkingkazu/darknet). You will _need_ [OpenCV](http://opencv.org/downloads.html) to process images fast and _probably_ a NVIDIA GPU with [CUDA libraries](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/) if you are serious. You can select to build the code with both of these options inside the Makefile in the top level directory.
* **Hardware** 
 * NVIDIA GPU to train, darknet currently (AFAIK) does not support OpenCL.
 * Vic is using a GTX660 with 2GB of DDR5 @ 6008 MHz memory clock with 960 CUDA core @ 1046 MHz. You should plan to use a card with 2GB or larger of memory or you will most likely be unable to run the __smaller__ models fast. 6GB or larger will allow for training the deeper networks.
 * Build a tower yourself? Follow [Joseph's fantastic guide](http://pjreddie.com/darknet/hardware-guide/). Don't skimp on the GPU.
* ****
 