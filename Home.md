Welcome to the Pneumonia_health_model wiki!

`import matplotlib.pyplot as plt `
`import matplotlib.image as mpimg`

There are several plotting packages available for Python, the most commonly used one being matplotlib
  
pyplot is matplotlib's plotting framework. That specific import line merely imports the module "matplotlib.pyplot" and binds that to the name "plt". and is a collection of command style functions that make matplotlib work like MATLAB. Each pyplot function makes some change to a figure: e.g., creates a figure, creates a plotting area in a figure, plots some lines in a plotting area, decorates the plot with labels, etc.In matplotlib.pyplot various states are preserved across function calls, so that it keeps track of things like the current figure and plotting area, and the plotting functions are directed to the current axes (please note that "axes" here and in most places in the documentation refers to the axes part of a figure and not the strict mathematical term for more than one axis).

[import matplotlib.pyplot as plt ](https://matplotlib.org/tutorials/introductory/pyplot.html)

### matplotlib
### Opening images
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