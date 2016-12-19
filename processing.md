### Introduction and what are you going to do
Initially made as a first programming language, processing has now become a powerful software as a visualization tool in various disciplines through its vast collection of libraries.
Machine learning is an emerging field in computer science with wide range of application in areas
such as data mining, signal filtering, image processing and many more. The main element for any
machine learning algorithm to work is data. An easy, simple way to represent huge amount of data
is essential for working with ML and neural networks.

A deep learning implementation, will bring tremendous power to create tools, such as voice recognition, gesture recognition, games with processing`s visual capabilities! I imagine a beautiful world when art and deep learning
combines.

The main goal of the project is to integrate a machine learning library. My second goal is to write some basic tutorials/examples of machine learning techniques, which will help new comers to get started.

###How will you do it
I will be implementing a library which will extend processing capabilities in visualization of
machine learning practices. I plan to use weka or deeplearning4j as the core library to wrap my
library. However the use of a 3rd party library is a matter of discussion to list out the pros and cons.
In my view, deeplearning4j would be more helpful as deeplearning uses are more diverse and powerful than directly applying ML algorithms. Detailed working is described in development document.

###Why you are qualified for work
I got started with ML few months back. I wrote few tutorials [here](https://github.com/kaichogami/machine_learning/tree/master/linear_regression).
My summer project involved using ML library for signal classification. Being a final year student, I
chose my minor project area as ANN to estimate filter parameters using FLANN(functional link ANN).
This project is in direct interest of study area. Further, a successful integration of ML with processing
will help me create tools and tutorials too.

###The project`s  expected results
Wrapper of weka/deeplearning4j for processing with tutorials on basics of machine learning. Input format
will be neatly handled by [DataVec](https://deeplearning4j.org/datavec). Therefore one could potentially do
(python syntax)

```
X = Datacsv("xyz.csv")
```

Then initialize neural network by
```
mlp = neuralnet(n_input, learning rate, nlayers, opt_algo, weight_init)
# set output and hidden layer parameters

mlp.SetHiddenLayer(hidden_layer_number, activation, output_conn=10% of last year)
mlp.SetOutput(n_output, activation)
```
Finally fit the data for training
`mlp.fit(X[:80])`

Then use the o/p in processing
```
out = mlp.output(X[80:])
out = scalewithbackground(out)

def draw():
    rect(out[x][0], out[x][1], out[x][2], out[x][3])
    change(x)

def change(x):
    if x < x.length:
        x += 1
    else:
        noloop()
```

This is an oversimplification of actual code(I use python generally). Note that by wrapping we will limit
deeplearning4j/weka capabilities to simplify our coding. I am also not planning for apache spark/hadoop
integration in this project.

###How your project will expand the capabilities of processing
Since its beginning processing has grown tremendously with its libraries introducing new functionalities to be
used with processing visualizing capabilities. ML integration will complement well with existing processing
libraries, such as signals, video, sound to create professional, educational tools with the learning power
of neural networks. Learning AI for games, sound classification, video/image classification, gesture recognition, automated car simulation, text classification, NLP.. possibilities are only limited to imagination. 