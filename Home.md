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