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

You can pass the configuration file which was used for training to get your pbtxt file to determine the hyperparameters.
```
python tf_text_graph_faster_rcnn.py --input /path/to/model.pb --config /path/to/example.config --output /path/to/graph.pbtxt
```
Now that we have the required files , let us dive right into the code.

THe module we need is the `cv2`'s dnn module `readNetFromTensorflow` which accepts `.pb` and `.pbtxt` as arguments.
According to opencv docs these arguments are defined as :


    model - path to the .pb file with binary protobuf description of the network architecture
    config - path to the .pbtxt file that contains text graph definition in protobuf format. Resulting Net object is built by text graph using weights from a binary one that let us make it more flexible. 


To then load your model you can do 

```
Net = cv2.dnn.readNetFromTensorflow(PATH_TO_CKPT, PATH_TO_PBTXT)
```

Once you have laoded your model with config you then need to pass your image/frame to the net to perform inference. 

```
Net.setInput(cv2.dnn.blobFromImage(img, size=(300, 300), swapRB=True, crop=False))
detections = Net.forward()
```

Here `blobFromImage` creates 4-dimensional blob from image. Optionally it also resizes and crops image from center, subtract mean values, scales values by scalefactor, swap Blue and Red channels. 

The parameters can be defined as as shown in the above example


    image - input image (with 1-, 3- or 4-channels).
    size - spatial size for output image
    mean - scalar with mean values which are subtracted from channels. Values are intended to be in (mean-R, mean-G, mean-B) order if image has BGR ordering and swapRB is true.
    scalefactor - multiplier for image values.
    swapRB - flag which indicates that swap first and last channels in 3-channel image is necessary.
    crop - flag which indicates whether image will be cropped after resize or not
    ddepth - Depth of output blob. Choose CV_32F or CV_8U.


Whereas the `Net.forward` runs forward pass to compute output of layer with name outputName. 
That's it those are the changes, now you just need to loop over the detections with a desired accuracy metric and get your final result as you would otherwise get by using Tensorflow directly( bounding boxes ).


You now need to put all the pieces together to getting started on this:



TO run inference on an image you can use the following script :

```python

import cv2

# Load a model imported from Tensorflow
tensorflowNet = cv2.dnn.readNetFromTensorflow('frozen_inference_graph.pb', 'graph.pbtxt')

# Input image
img = cv2.imread(PATH_TO_YOUR_IMAGE)
rows, cols, channels = img.shape

# Use the given image as input blob(s).
tensorflowNet.setInput(cv2.dnn.blobFromImage(img, size=(300, 300), swapRB=True, crop=False))

networkOutput = tensorflowNet.forward()

# Loop on the outputs
for detection in networkOutput[0,0]:
    
    score = float(detection[2])
    if score > 0.2:
    	
        left = detection[3] * cols
        top = detection[4] * rows
        right = detection[5] * cols
        bottom = detection[6] * rows

        #draw a red rectangle around detected objects
        cv2.rectangle(img, (int(left), int(top)), (int(right), int(bottom)), (0, 0, 255), thickness=2)


# Show the image with a rectagle surrounding the detected objects 
cv2.imshow('Image', img)
cv2.waitKey()
cv2.destroyAllWindows()


```


Well you are now set. 
You can expect output similar to this :

![](https://raw.githubusercontent.com/ashwin-phadke/implementations-and-guides/master/wiki_contents/Screenshot.png)



Let's just not stop right here, how about processing videos for a bit more addition to this along with the showing labels over those bounding boxes.
This post has you covered, you can use the following code to achieve this:


```python

from imutils.video import VideoStream
from imutils.video import FPS
import numpy as np
import argparse
import imutils
import time
import cv2


# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-c", "--confidence", type=float, default=0.8,
    help="minimum probability to filter weak detections")
args = vars(ap.parse_args())


classes_90 = [ "person", "bicycle", "car", "motorcycle",
            "airplane", "bus", "train", "truck", "boat", "traffic light", "fire hydrant",
            "unknown", "stop sign", "parking meter", "bench", "bird", "cat", "dog", "horse",
            "sheep", "cow", "elephant", "bear", "zebra", "giraffe", "unknown", "backpack",
            "umbrella", "unknown", "unknown", "handbag", "tie", "suitcase", "frisbee", "skis",
            "snowboard", "sports ball", "kite", "baseball bat", "baseball glove", "skateboard",
            "surfboard", "tennis racket", "bottle", "unknown", "wine glass", "cup", "fork", "knife",
            "spoon", "bowl", "banana", "apple", "sandwich", "orange", "broccoli", "carrot", "hot dog",
            "pizza", "donut", "cake", "chair", "couch", "potted plant", "bed", "unknown", "dining table",
            "unknown", "unknown", "toilet", "unknown", "tv", "laptop", "mouse", "remote", "keyboard",
            "cell phone", "microwave", "oven", "toaster", "sink", "refrigerator", "unknown",
            "book", "clock", "vase", "scissors", "teddy bear", "hair drier", "toothbrush" ] 

CLASSES = classes_90  #New list of classess with 90 classess.
print(CLASSES)


COLORS = np.random.uniform(0, 255, size=(len(CLASSES), 3)) 

cvNet = cv2.dnn.readNetFromTensorflow(PATH_TO_PB, PATH_TO_PBTXT)

cap = cv2.VideoCapture(INPUT_VIDEO)  

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break

    h = frame.shape[0] 
    w = frame.shape[1] 
    img = np.array(frame)
    cvNet.setInput(cv2.dnn.blobFromImage(img, size=(300, 300), swapRB=True, crop=False))
    detections = cvNet.forward()


    # loop over the detections
    for i in np.arange(0, detections.shape[2]):
        # extract the confidence (i.e., probability) associated with
        # the prediction
        confidence = detections[0, 0, i, 2]

        # filter out weak detections by ensuring the `confidence` is
        # greater than the minimum confidence
        if confidence > args["confidence"]:
            # extract the index of the class label from the
            # `detections`, then compute the (x, y)-coordinates of
            # the bounding box for the object
            idx = int(detections[0, 0, i, 1])
            print(idx   )
            box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
            (startX, startY, endX, endY) = box.astype("int")

            # draw the prediction on the frame
            label = "{}: {:.2f}%".format(CLASSES[idx],
                confidence * 100)
            cv2.rectangle(img, (startX, startY), (endX, endY),
                COLORS[idx], 2)
            y = startY - 15 if startY - 15 > 15 else startY + 15
            cv2.putText(img, label, (startX, y),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, COLORS[idx], 2)

            #print(label)


    out_img = cv2.resize(img, (640, 480))
    cv2.imshow('img', out_img)
    if cv2.waitKey(25) & 0xFF == ord('q'):
        cv2.destroyAllWindows()

```


You can also run your model using also the python script from the OpenCV documentation as given below:

```python
import numpy as np
import tensorflow as tf
import cv2 as cv

# Read the graph.
with tf.gfile.FastGFile('frozen_inference_graph.pb', 'rb') as f:
    graph_def = tf.GraphDef()
    graph_def.ParseFromString(f.read())

with tf.Session() as sess:
    # Restore session
    sess.graph.as_default()
    tf.import_graph_def(graph_def, name='')

    # Read and preprocess an image.
    img = cv.imread('example.jpg')
    rows = img.shape[0]
    cols = img.shape[1]
    inp = cv.resize(img, (300, 300))
    inp = inp[:, :, [2, 1, 0]]  # BGR2RGB

    # Run the model
    out = sess.run([sess.graph.get_tensor_by_name('num_detections:0'),
                    sess.graph.get_tensor_by_name('detection_scores:0'),
                    sess.graph.get_tensor_by_name('detection_boxes:0'),
                    sess.graph.get_tensor_by_name('detection_classes:0')],
                   feed_dict={'image_tensor:0': inp.reshape(1, inp.shape[0], inp.shape[1], 3)})

    # Visualize detected bounding boxes.
    num_detections = int(out[0][0])
    for i in range(num_detections):
        classId = int(out[3][0][i])
        score = float(out[1][0][i])
        bbox = [float(v) for v in out[2][0][i]]
        if score > 0.3:
            x = bbox[1] * cols
            y = bbox[0] * rows
            right = bbox[3] * cols
            bottom = bbox[2] * rows
            cv.rectangle(img, (int(x), int(y)), (int(right), int(bottom)), (125, 255, 51), thickness=2)

cv.imshow('TensorFlow MobileNet-SSD', img)
cv.waitKey()
```
