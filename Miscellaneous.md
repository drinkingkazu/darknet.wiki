### Utility functions in darknet
A few undocumented, yet interesting,  utility functions exist in the darknet source.

* partial
 * ./darknet partial [cfg] [input weights] [output weights] cutoff
 * This function is to drop the layer in the binary weights file after a cutoff. After pre-training imagenet you can plug your weights into the detection layer by removing the 
* visualize
 * ./darknet visualize [cfg] ???
* change_rate
 * rescale the training rate to match a new cfg file
* average
 * average the convoutional layers, and connected layer weights separately
* stacked
 * calls save_weights_double -- I think this literally doubles the weight values
* rescale_net
 * rescale filters in the convolutional layer
* rgbr_net
 * convert RGB filters to gray scale
* normalize_net
 * rolling mean and variance on the weights to smooth (?)
* denormalize_net
 * ?
 
 
 