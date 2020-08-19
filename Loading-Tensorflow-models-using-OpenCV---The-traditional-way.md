### Background : 
It is always a daunting task with `Tensorflow` sessions and standard handling of a typical `Tensorflow` model when you want to run inference. However, if you are an experienced developer you may also quickly go through these steps because you are already aware about how to use `Tensorflow` to run inference on your model.
Most of the times we use some image pre-processing over the input image before passing it to your model built using `Tensorflow`. This pre-processing is mostly handled using OpenCV or such libraries or something like `imutils` for basic handling of images or video frames.
How about using OpenCV itself to load and run inference on your `Tensorflow` models, this is what I encountered very recently when I was stuck with a problem while using `Tensorflow` sessions, although being straightforward these `Tensorflow` sessions can sometimes take some little extra time to manage while doing inference. OpenCV handles it quite well and we are going to discuss it here in this blog post.


### Pre-requisites : 

You have been from 

    import cv2
    import tensorflow as tf

To

    results : person - 84%

### Loading TF models using OpenCV :

The [Opencv's DNN module](https://docs.opencv.org/master/d2/d58/tutorial_table_of_content_dnn.html) hosts a variety of great features when it comes to utilizing the library for neural networks.
One such important addition is [Tensorflow's object detection API](https://github.com/opencv/opencv/wiki/TensorFlow-Object-Detection-API) using OpenCV's dnn module.
If you have not installed OpenCV with it's extra modules also called as [OpenCV Contrib](https://github.com/opencv/opencv_contrib) modules you can read one of my previous post on how to do that [here](https://ashwin-phadke.github.io/post/install-opencv/).

### Getting started :
For this tutorial we require the Tensorflow models in a specific manner, needn't worry because they are quite easily available through the TF model zoo.
The result of training a model using Tensorflow is a binary file with extension .pb which contains both topology and weights of trained network. You may download one of them from [Model Zoo](https://github.com/tensorflow/models),
Once you have the `.pb` file you will also need a `.pbtxt` file which is an extra configuration file required which you can find [here](https://github.com/opencv/opencv_extra/tree/master/testdata/dnn) for many pretrained models and below you can find a good list from the OpenCV wiki to help you get started faster.

| Model Version  |  Version   |   Weights(.pb)   |   prototxt(.pbtxt)    |
|----------|:-------------:|------:|-----:|
|MobileNet-SSD v1 | 2017\_11\_17 | [weights](http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_2017_11_17.tar.gz) | [config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/ssd_mobilenet_v1_coco_2017_11_17.pbtxt) 
|MobileNet-SSD v1 PPN |2018\_07\_03| [weights](http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_ppn_shared_box_predictor_300x300_coco14_sync_2018_07_03.tar.gz) |[config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/ssd_mobilenet_v1_ppn_coco.pbtxt) 
|MobileNet-SSD v2| 2018\_03\_29 |[weights](http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v2_coco_2018_03_29.tar.gz) |[config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/ssd_mobilenet_v2_coco_2018_03_29.pbtxt)|
|Inception-SSD v2 |2017\_11\_17| [weights](http://download.tensorflow.org/models/object_detection/ssd_inception_v2_coco_2017_11_17.tar.gz) |[config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/ssd_inception_v2_coco_2017_11_17.pbtxt) |
|MobileNet-SSD v3 (see [\#16760](https://github.com/opencv/opencv/pull/16760)) |2020\_01\_14 |[weights](http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v3_large_coco_2020_01_14.tar.gz) |[config](https://gist.github.com/dkurt/54a8e8b51beb3bd3f770b79e56927bd7) |
|Faster-RCNN Inception v2| 2018\_01\_28 |[weights](http://download.tensorflow.org/models/object_detection/faster_rcnn_inception_v2_coco_2018_01_28.tar.gz) |[config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/faster_rcnn_inception_v2_coco_2018_01_28.pbtxt) |
|Faster-RCNN ResNet-50 |2018\_01\_28 |[weights](http://download.tensorflow.org/models/object_detection/faster_rcnn_resnet50_coco_2018_01_28.tar.gz)| [config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/faster_rcnn_resnet50_coco_2018_01_28.pbtxt)|
|Mask-RCNN Inception v2| 2018\_01\_28| [weights](http://download.tensorflow.org/models/object_detection/mask_rcnn_inception_v2_coco_2018_01_28.tar.gz)| [config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/mask_rcnn_inception_v2_coco_2018_01_28.pbtxt)|
|EfficientDet-D0 |(see [\#17384](https://github.com/opencv/opencv/pull/17384))  | [weights](https://www.dropbox.com/s/9mqp99fd2tpuqn6/efficientdet-d0.pb?dl=1)| [config](https://github.com/opencv/opencv_extra/blob/master/testdata/dnn/efficientdet-d0.pbtxt) |


Furthermore, if you would like to convert your own models you can refer the following scripts for a better context to how to get the required files.
* [tf\_text\_graph\_ssd.py](https://github.com/opencv/opencv/blob/master/samples/dnn/tf_text_graph_ssd.py)
* [tf\_text\_graph\_common.py](https://github.com/opencv/opencv/blob/master/samples/dnn/tf_text_graph_common.py)
* [tf\_text\_graph\_faster\_rcnn.py](https://github.com/opencv/opencv/blob/master/samples/dnn/tf_text_graph_faster_rcnn.py)
* [tf\_text\_graph\_mask\_rcnn.py](https://github.com/opencv/opencv/blob/master/samples/dnn/tf_text_graph_mask_rcnn.py)
