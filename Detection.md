[[ imgs/yologo.png ]]
###What 
* [The YOLO paper](http://arxiv.org/abs/1506.02640)
* Can not explain better than [Joseph's documentation](http://pjreddie.com/darknet/yolo/)


###How
There are 3 models used to train segmentation with the input either pre-trained weights from the classifier (imagenet) stage or (possibly) from scratch. How to convert the pre-trained weights from the classifier? See [Miscellaneous page](https://github.com/drinkingkazu/darknet/wiki/Miscellaneous)

* yolo.cfg
 * The model used in the paper.
 * N layers
* yolo-small.cfg
 * ...
 * N Layers
* yolo-tiny.cfg
 * N layers
 * Detection layers added on to darknet.cfg classifier.