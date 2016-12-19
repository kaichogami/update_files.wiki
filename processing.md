###Introduction and what are you going to do
Initially made as a first programming language, Processing has now become a powerful software as a visualization tool in various disciplines through its vast collection of libraries.
Machine learning is an emerging field in computer science with wide range of application in areas
such as data mining, signal filtering, image processing and many more. The main element for any
machine learning algorithm to work is data. An easy, simple way to represent huge amount of data
is essential for working with ML and neural networks.

My aim for the project is to create a wrapper around a core ML library to be used in Processing. My second goal is to write some basic tutorials/examples of machine learning techniques, which will help new comers to get started.

###How will you do it
I will be implementing a library which will extend Processing capabilities in visualization of
machine learning practices. I plan to use `weka` or `deeplearning4j` as the core library for wrapping. However the use of a particular third party library is a matter of discussion to list out the pros and cons.
In my view, `deeplearning4j` would be more helpful as deeplearning uses are more diverse and powerful than directly applying ML algorithms. Detailed development process is described in development document.

###Why you are qualified for work
I got started with ML few months back. I wrote few tutorials [here](https://github.com/kaichogami/machine_learning/tree/master/linear_regression).
My summer project involved using ML library for signal classification. Being a final year student, I
chose my minor project area as ANN to estimate filter parameters using FLANN(functional link ANN).
This project is in direct interest of study area. Further, a successful integration of ML with Processing
will help me create tools and tutorials too.

###The project's  expected results
Wrapper of `weka`/`deeplearning4j` for Processing with tutorials on basics of machine learning. Input format
will be neatly handled by [DataVec](https://deeplearning4j.org/datavec). Therefore one could potentially do
(python syntax)


```
X, y = Datacsv("xyz.csv")
```

Then initialize neural network by
```
mlp = neuralnet(n_input, learning rate, nlayers, opt_algo, weight_init)
# set output and hidden layer parameters

mlp.SetHiddenLayer(hidden_layer_number, activation, output_conn=10% of last layer)
mlp.SetOutputLayer(n_output, activation)
```
Finally fit the data for training

```
mlp.fit(X[:80], y[:80])
```

Then use the o/p in Processing
```
out = mlp.output(X[80:])
out = scalewithbackground(out)
i = 0

def draw():
    rect(out[i][0], out[i][1], out[i][2], out[i][3])
    change(i)

def change(i):
    if i < i.length:
        i += 1
    else:
        noloop()
```

This is an oversimplification of actual code(I use python generally). Note that by wrapping we will limit
`deeplearning4j`/`weka` capabilities to simplify our coding. I am also not planning for apache spark/hadoop
integration in this project.

###How your project will expand the capabilities of Processing
Since its beginning Processing has grown tremendously with its libraries introducing new functionalities to be
used with its visualizing capabilities. 

As a software, ML integration will complement well with existing Processing
libraries, such as signals, video, sound to create professional, educational tools with the learning power
of neural networks. Learning AI for games, sound classification, video/image classification, gesture recognition, automated car simulation, text classification, NLP.. possibilities are only limited to imagination.
                                                            