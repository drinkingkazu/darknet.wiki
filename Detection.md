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

###stdout
`0/64 /mnt/data1/larbys_detect/JPEGImages/eminus006195.JPEG
Detection Avg IOU: 0.438174, Pos Cat: 0.217203, All Cat: 0.220533, Pos Obj: -0.020125, Any Obj: 0.010999, count: 14
Detection Avg IOU: 0.427157, Pos Cat: 0.255678, All Cat: 0.219324, Pos Obj: 0.064302, Any Obj: 0.012997, count: 15
Detection Avg IOU: 0.427347, Pos Cat: 0.178444, All Cat: 0.198101, Pos Obj: 0.022968, Any Obj: 0.010002, count: 15
Detection Avg IOU: 0.427479, Pos Cat: 0.198775, All Cat: 0.223620, Pos Obj: 0.037292, Any Obj: 0.010949, count: 14`

###The output means
First line is the first image loaded in the mini batch `0/64`

* **IOU** is intersection over union it's a measure of how much true _labeled_ box and _predicted_ box overlap and is used (I think) in the cost function for YOLO detection layer
* **Pos Cat** has something to do with how well category is predicted, I notice it can be negative. Is an input into the cost function
* **All Cat** is similar to above
* **Pos Obj** ?
* **Any Obj** ?
* **count:** number of images in mini batch...