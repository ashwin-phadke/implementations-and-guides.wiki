### Background 

During a very recent webinar where I was a speaker for the topic Deep learning with TensorFlow I repeatedly was asked a question regarding how would one really define their own layers, parameter and how they work so as to watch it do the magic while showing them some notebooks that had tuned parameters to the layers that we regularly use. This prompted me to write a blog explaining layers and their parameters.


### Tensorflow Layers

The `tf.keras.layers.Layer` or also written as `tf.compat.v1.keras.layers.Layer` gives you easy and effective access to start writing your own layers in building the desired convolutional neural network. 
Keras backend is well integrated with TensorFlow giving you ease of coding your layers at a high level understanding and handles a ot of code that you would otherwise would've written.


Writing your own layers is not that daunting if you have a certain understanding on how they work.
According to the TensorFlow documentation 

> Many machine learning models are expressible as the composition and stacking of relatively simple layers, and TensorFlow provides both a set of many common layers as a well as easy ways for you to write your own application-specific layers either from scratch or as the composition of existing layers.

Which is pretty much True in the sense that these layers can be written like calling functions with arguments. Here in the `tf.keras.layers` package the `layers` that we want to define are treated as objects. So to construct a simple layer by yourself all you need is to construct the layer object and you are pretty much good to go.

Some widely used layers include 
1. Conv1D
2. Conv2D
3. AvgPool1D
4. Dense
5. Flatten
6. LSTMCell

and many [more](https://www.tensorflow.org/api_docs/python/tf/keras/layers#classes_2).
To start defining your own layers is no hidden secret and can be easily achieved by doing (we will be looking at Sequential layers here)

```
model = tf.keras.models.Sequntial()

or


model = tf.compat.v1.keras.Sequential()

or


model = tf.compat.v1.keras.models.Sequential()
```
Here the most important task of defining the type of your layers is done.
Let's look at some of these layers and their functions one by one. 
Once you are ready with your network or at least have an idea of how many layers you would like to write for a standard result you can proceed to now defining them. What Sequential essentially does it groups a linear stack of layers.
Once you have done that now you are ready to construct your own layer objects.


After declaring above you can either do 

```
model = tf.keras.models.Sequential()

model.add(tf.keras.layers.Dense(8, input_dim=16))
```

OR

```
model = tf.keras.Sequentail([ tf.keras.layers.Dense(8, input_dim=18)])
```

Both these methods will help you achieve your goal of writing your own layers.


