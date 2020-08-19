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



