### Background 

During a very recent webinar where I was a speaker for the topic Deep learning with TensorFlow I repeatedly was asked a question regarding how would one really define their own layers, parameter and how they work so as to watch it do the magic while showing them some notebooks that had tuned parameters to the layers that we regularly use. This prompted me to write a blog explaining layers and their parameters.


### Tensorflow Layers

The `tf.keras.layers.Layer` or also written as `tf.compat.v1.keras.layers.Layer` gives you easy and effective access to start writing your own layers in building the desired convolutional neural network. 
Keras backend is well integrated with TensorFlow giving you ease of coding your layers at a high level understanding and handles a ot of code that you would otherwise would've written.


Writing your own layers is not that daunting if you have a certain understanding on how they work.
According to the TensorFlow documentation 

> Many machine learning models are expressible as the composition and stacking of relatively simple layers, and TensorFlow provides both a set of many common layers as a well as easy ways for you to write your own application-specific layers either from scratch or as the composition of existing layers.

Which is pretty much True in the sense that these layers can be written like calling functions with arguments. Here in the `tf.keras.layers` package the `layers` that we want to define are treated as objects. So to construct a simple layer by yourself all you need is to construct the layer object and you are pretty much good to go.

