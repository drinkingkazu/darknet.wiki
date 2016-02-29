[[ imgs/yologo.png ]]
###What 
* [The YOLO paper](http://arxiv.org/abs/1506.02640)
* Can not explain better than [Joseph's documentation](http://pjreddie.com/darknet/yolo/)


###How
There are 3 models used to train segmentation with the input either with pre-trained weights from the classifier (imagenet) stage or (possibly) from scratch. How to convert the pre-trained weights from the classifier? See [Miscellaneous page](https://github.com/drinkingkazu/darknet/wiki/Miscellaneous). You will have to change the output of the last fully connected layer as prescribed by the paper. Calculate, `output=SxS(5xB + N classes)`


``Our system models detection as a regression problem. It divides the image into an even grid and simultaneously predicts bounding boxes, confidence in those boxes, and class probabilities. These predictions are encoded as an SxSx(Bx5+C) tensor``

`S` = number of divisions, use 7

`B` = number of bounding boxes, use 2

`C` = number of classes, you tell it

* `yolo.cfg`
 * The model used in the paper.
 * N layers
 * 20 class detection
* `yolo-small.cfg`
 * Smaller model that would actually fit in 2GB GPU, another fully connected layer at the end of the chain?
 * N Layers
 * 20 class detection
* `yolo-tiny.cfg`
 * Detection layers added on to darknet.cfg classifier.
 * Only one I've seen successfull with smaller number of classes both imagenet and uB MC.