Welcome to the Pneumonia_health_model wiki!

`import matplotlib.pyplot as plt `
`import matplotlib.image as mpimg`

There are several plotting packages available for Python, the most commonly used one being matplotlib
  
pyplot is matplotlib's plotting framework. That specific import line merely imports the module "matplotlib.pyplot" and binds that to the name "plt". and is a collection of command style functions that make matplotlib work like MATLAB. Each pyplot function makes some change to a figure: e.g., creates a figure, creates a plotting area in a figure, plots some lines in a plotting area, decorates the plot with labels, etc.In matplotlib.pyplot various states are preserved across function calls, so that it keeps track of things like the current figure and plotting area, and the plotting functions are directed to the current axes (please note that "axes" here and in most places in the documentation refers to the axes part of a figure and not the strict mathematical term for more than one axis).

[import matplotlib.pyplot as plt ](https://matplotlib.org/tutorials/introductory/pyplot.html)

**# matplotlib**
**# Opening images**
Example
#
Matplotlib includes the image module for image manipulation

`import matplotlib.image as mpimg`
`import matplotlib.pyplot as plt`

Images are read from file (.png only) with the imread function:

img = mpimg.imread('my_image.png')
and they are rendered by the imshow function:

plt.imshow(img)
Let's plot the Stack Overflow logo:

import matplotlib.image as mpimg
import matplotlib.pyplot as plt
img = mpimg.imread('so-logo.png')
plt.imshow(img)
plt.show()
The resulting plot is Simple plot of the SO logo
https://riptutorial.com/matplotlib/example/16058/opening-images

Intro to Data Analysis / Visualization with Python, Matplotlib and Pandas | Matplotlib Tutorial
https://www.youtube.com/watch?v=a9UrKTVEeZA
Python data analysis / data science tutorial.

For more videos like this, course here: https://www.csdojo.io/moredata
Sample data and sample code: https://www.csdojo.io/data

Image Data Manipulation in Python and Jupyter
https://www.youtube.com/watch?v=yM229XVkdOA

`import os`
Sample code using os:

All of the following code assumes you have os imported. Because it is not a built-in function, you must always import it. It is a part of the standard library, however, so you will not need to download or install it separately from your Python installation.

`curDir = os.getcwd()`
`print(curDir)`
The above code will get your current working directory, hence "cwd."

To make a new directory:

`os.mkdir('newDir')`
To change the name of, or rename, a directory:

`os.rename('newDir','newDir2')`
To remove a directory:

`os.rmdir('newDir2')`

In this video, we cover the OS module with Python 3. The main purpose of the OS module is to interact with your operating system. The primary use I find for it is to create folders, remove folders, move folders, and sometimes change the working directory. You can also access the names of files within a file path by doing listdir(). We do not cover that in this video, but that's an option.

The os module is a part of the standard library, or stdlib, within Python 3. This means that it comes with your Python installation, but you still must import it.
https://pythonprogramming.net/python-3-os-module/

**from keras.preprocessing.image import ImageDataGenerator**

`**from keras.preprocessing.image import ImageDataGenerator**`
Building powerful image classification models using very little data
Sun 05 June 2016
By Francois Chollet
In Tutorials.

In this tutorial, we will present a few simple yet effective methods that you can use to build a powerful image classifier, using only very few training examples --just a few hundred or thousand pictures from each class you want to be able to recognize.

We will go over the following options:

training a small network from scratch (as a baseline)
using the bottleneck features of a pre-trained network
fine-tuning the top layers of a pre-trained network
This will lead us to cover the following Keras features:

fit_generator for training Keras a model using Python data generators
ImageDataGenerator for real-time data augmentation
layer freezing and model fine-tuning
...and more.

from keras.preprocessing.image import ImageDataGenerator

`datagen = ImageDataGenerator(`
        `rotation_range=40,`
        `width_shift_range=0.2,`
        `height_shift_range=0.2,`
        `rescale=1./255,`
        `shear_range=0.2,`
        `zoom_range=0.2,`
        `horizontal_flip=True,`
        `fill_mode='nearest')`

https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html

**from keras.backend import clear_session**

`from keras.backend import clear_session`

K.clear_session() is useful when you're creating multiple models in succession, such as during hyperparameter search or cross-validation. Each model you train adds nodes (potentially numbering in the thousands) to the graph. TensorFlow executes the entire graph whenever you (or Keras) call tf.Session.run() or tf.Tensor.eval(), so your models will become slower and slower to train, and you may also run out of memory. Clearing the session removes all the nodes left over from previous models, freeing memory and preventing slowdown.

Edit 21/06/19: TensorFlow is lazy-evaluated by default. TensorFlow operations aren't evaluated immediately: creating a tensor or doing some operations to it creates nodes in a dataflow graph. The results are calculated by evaluating the relevant parts of the graph in one go when you call tf.Session.run() or tf.Tensor.eval(). This is so TensorFlow can build an execution plan that allocates operations that can be performed in parallel to different devices. It can also fold adjacent nodes together or remove redundant ones (e.g. if you concatenated two tensors and later split them apart again unchanged). For more details, see https://www.tensorflow.org/guide/graphs

https://stackoverflow.com/questions/50895110/what-do-i-need-k-clear-session-and-del-model-for-keras-with-tensorflow-gpu

**from keras.optimizers import SGD**

`from keras.optimizers import SGD`

**SGD**
**Stochastic gradient descent optimizer.**
Includes support for momentum, learning rate decay, and Nesterov momentum.

Arguments

learning_rate: float >= 0. Learning rate.
momentum: float >= 0. Parameter that accelerates SGD in the relevant direction and dampens oscillations.
nesterov: boolean. Whether to apply Nesterov momentum.

https://keras.io/optimizers/

**pathlib — Object-oriented filesystem paths**

`from pathlib import Path`

This module offers classes representing filesystem paths with semantics appropriate for different operating systems. Path classes are divided between pure paths, which provide purely computational operations without I/O, and concrete paths, which inherit from pure paths but also provide I/O operations.
https://docs.python.org/3/library/pathlib.html

**from keras.applications import InceptionV3**

`from keras.applications import InceptionV3`

InceptionV3
keras.applications.inception_v3.InceptionV3(include_top=True, weights='imagenet', input_tensor=None, input_shape=None, pooling=None, classes=1000)
Inception V3 model, with weights pre-trained on ImageNet.

This model and can be built both with 'channels_first' data format (channels, height, width) or 'channels_last' data format (height, width, channels).

The default input size for this model is 299x299.
https://keras.io/applications/#inceptionv3

**from keras.models import Sequential, Model, load_model**

`from keras.models import Sequential, Model, load_model`
How can I save a Keras model?
Saving/loading whole models (architecture + weights + optimizer state)
It is not recommended to use pickle or cPickle to save a Keras model.

You can use model.save(filepath) to save a Keras model into a single HDF5 file which will contain:

the architecture of the model, allowing to re-create the model
the weights of the model
the training configuration (loss, optimizer)
the state of the optimizer, allowing to resume training exactly where you left off.
You can then use keras.models.load_model(filepath) to reinstantiate your model. load_model will also take care of compiling the model using the saved training configuration (unless the model was never compiled in the first place).

Example:

from keras.models import load_model

model.save('my_model.h5')  # creates a HDF5 file 'my_model.h5'
del model  # deletes the existing model

returns a compiled model
identical to the previous one
model = load_model('my_model.h5')
Please also see How can I install HDF5 or h5py to save my models in Keras? for instructions on how to install h5py.
https://keras.io/getting-started/faq/#handling-custom-layers-or-other-custom-objects-in-saved-models

**MaxPooling2D**

**from keras.layers import Dense, Dropout, Flatten, AveragePooling2D**

`from keras.layers import Dense, Dropout, Flatten, AveragePooling2D`
https://www.programcreek.com/python/example/89711/keras.layers.AveragePooling2D

MaxPooling2D
keras.layers.MaxPooling2D(pool_size=(2, 2), strides=None, padding='valid', data_format=None)
Max pooling operation for spatial data.

Arguments

pool_size: integer or tuple of 2 integers, factors by which to downscale (vertical, horizontal). (2, 2) will halve the input in both spatial dimension. If only one integer is specified, the same window length will be used for both dimensions.
strides: Integer, tuple of 2 integers, or None. Strides values. If None, it will default to pool_size.
padding: One of "valid" or "same" (case-insensitive).
data_format: A string, one of channels_last (default) or channels_first. The ordering of the dimensions in the inputs. channels_last corresponds to inputs with shape (batch, height, width, channels) while channels_first corresponds to inputs with shape (batch, channels, height, width). It defaults to the image_data_format value found in your Keras config file at ~/.keras/keras.json. If you never set it, then it will be "channels_last".

https://keras.io/layers/pooling/

**from keras import initializers, regularizers**

`from keras import initializers, regularizers`

Usage of initializers
Initializations define the way to set the initial random weights of Keras layers.

The keyword arguments used for passing initializers to layers will depend on the layer. Usually it is simply kernel_initializer and bias_initializer:

model.add(Dense(64,
                kernel_initializer='random_uniform',
                bias_initializer='zeros'))
Available initializers
The following built-in initializers are available as part of the keras.initializers module:

[source]

Initializer
keras.initializers.Initializer()
Initializer base class: all initializers inherit from this class.

https://keras.io/initializers/#initializer

Regularizers allow to apply penalties on layer parameters or layer activity during optimization. These penalties are incorporated in the loss function that the network optimizes.

The penalties are applied on a per-layer basis. The exact API will depend on the layer, but the layers Dense, Conv1D, Conv2D and Conv3D have a unified API.

These layers expose 3 keyword arguments:

kernel_regularizer: instance of keras.regularizers.Regularizer
bias_regularizer: instance of keras.regularizers.Regularizer
activity_regularizer: instance of keras.regularizers.Regularizer
Example
from keras import regularizers
model.add(Dense(64, input_dim=64,
                kernel_regularizer=regularizers.l2(0.01),
                activity_regularizer=regularizers.l1(0.01)))
Available penalties
keras.regularizers.l1(0.)
keras.regularizers.l2(0.)
keras.regularizers.l1_l2(l1=0.01, l2=0.01)

https://keras.io/regularizers/

**conv_base.trainable = False**

`conv_base.trainable = False`
In Keras, you freeze a network by setting its trainable attribute to False:

>>> print('This is the number of trainable weights '
         'before freezing the conv base:', len(model.trainable_weights))
This is the number of trainable weights before freezing the conv base: 30
>>> conv_base.trainable = False
>>> print('This is the number of trainable weights '
          'after freezing the conv base:', len(model.trainable_weights))
This is the number of trainable weights after freezing the conv base: 4

https://livebook.manning.com/book/deep-learning-with-python/chapter-5/206

**x - Dropout(0.4)(x)**

`x - Dropout(0.4)(x)`

Dropout
keras.layers.Dropout(rate, noise_shape=None, seed=None)
Applies Dropout to the input.

Dropout consists in randomly setting a fraction rate of input units to 0 at each update during training time, which helps prevent overfitting.

Arguments

rate: float between 0 and 1. Fraction of the input units to drop.
noise_shape: 1D integer tensor representing the shape of the binary dropout mask that will be multiplied with the input. For instance, if your inputs have shape (batch_size, timesteps, features) and you want the dropout mask to be the same for all timesteps, you can use noise_shape=(batch_size, 1, features).
seed: A Python integer to use as random seed.
References

Dropout: A Simple Way to Prevent Neural Networks from Overfitting
https://keras.io/layers/core/

**x = conv_base.output**

`x = conv_base.output`

3. Create the network
The next step is to import a pre-trained ResNet-50 model, which is a breeze in both cases. We freeze all the ResNet-50’s convolutional layers, and only train the last two fully connected (dense) layers. As our classification task has only 2 classes (compared to 1000 classes of ImageNet), we need to adjust the last layer.

Here we:

load pre-trained network, cut off its head and freeze its weights,
add custom dense layers (we pick 128 neurons for the hidden layer),
set the optimizer and loss function.
KERAS
conv_base = ResNet50(include_top=False,
                     weights='imagenet')

for layer in conv_base.layers:
    layer.trainable = False

x = conv_base.output
https://deepsense.ai/keras-vs-pytorch-avp-transfer-learning/

**x = Flatten()(x)**

`x = Flatten()(x)`

Flattening a tensor means to remove all of the dimensions except for one. This is exactly what the Flatten layer do.

This is exactly what the Flatten layer do. The role of the Flatten layer in Keras is super simple: A flatten operation on a tensor reshapes the tensor to have the shape that is equal to the number of elements contained in tensor non including the batch dimension

https://stackoverflow.com/questions/43237124/role-of-flatten-in-keras

**x = Dense(256, activation='relu', kernel_initializer=initializers.he_normal(seed=None), kernel_regularizer=regularizers.l2(.0005))(x)**

`x = Dense(256, activation='relu', kernel_initializer=initializers.he_normal(seed=None), kernel_regularizer=regularizers.l2(.0005))(x)`
In Keras, what is a "dense" and a "dropout" layer? Dense Layer: A dense layer represents a matrix vector multiplication. (assuming your batch size is 1) The values in the matrix are the trainable parameters which get updated during backpropagation.


Sujit Padhy, Knows a thing or two about Keras.
Answered Dec 29, 2017
A dense layer is just a regular layer of neurons in a neural network. Each neuron recieves input from all the neurons in the previous layer, thus densely connected. The layer has a weight matrix W, a bias vector b, and the activations of previous layer a. The following is te docstring of class Dense from the keras documentation:

https://www.quora.com/In-Keras-what-is-a-dense-and-a-dropout-layer

**x = Dropout(0.5)(x)**

`x = Dropout(0.5)(x)`
Dropout
keras.layers.Dropout(rate, noise_shape=None, seed=None)
Applies Dropout to the input.

Dropout consists in randomly setting a fraction rate of input units to 0 at each update during training time, which helps prevent overfitting.

Arguments

rate: float between 0 and 1. Fraction of the input units to drop.
noise_shape: 1D integer tensor representing the shape of the binary dropout mask that will be multiplied with the input. For instance, if your inputs have shape (batch_size, timesteps, features) and you want the dropout mask to be the same for all timesteps, you can use noise_shape=(batch_size, 1, features).
seed: A Python integer to use as random seed.