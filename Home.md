# Welcome to the JARVIS wiki!

## Quick start guide

### Set up guide:
1. Open your IDE of choice <br/>
2. Open a new / existing project <br/>
3. Add the JARVIS library into your project: <br/>
   a. If using the jar file, import it as a library <br/>
   b. If using the source code just copy the folder into you project <br/>

### Building your first network
#### Creating a new network
First things first you need to initialize a instance of the neural network class and specify the amount of incoming inputs: <br/> 
```java
// For example this is a neural network that expects a double array with 13 elements
NeuralNetwork nn = new NeuralNetwork(13)
```
#### Adding layers
A neural network has many types of layers, when building a network you are basically stacking layers for the data to go through
input -> layer1 -> layer2 -> ..... -> output 
##### 1. Dense layers: a = activation(W * X + b)
A dense layer gets as input a vector X(the input) multiplies it by the weight matrix(W) <br/>
and adds the bias term(b) and sends the computed vector z (z = W * X + b) into a non linear function (activation, called the activation function) <br/>
and outputs the result. <br/>
<br/>
Some clarification:
* W, b are learned during the training process, the activation function is chosen by the user while adding the layer <br/>
* A dense layer can be showen visually by this illustration: <br/>
<a href="https://imgur.com/UaoTf2M"><img src="https://i.imgur.com/UaoTf2M.png" title="source: imgur.com" /></a> <br/>
  In this image each line that connects a input node to a output node has a value(weight) and a output is computed by <br/>
  computing the weighted sum of all the inputs leading in <br/>
  For example to compute the 1st output in the picture above is computed: x0 * w00 + x1 * w01 + x2 * w02 + x3 * w03
* the purpose of the activation function is to add non-linearity to the neural network, for more info on specific activation functions refer to the section on activation functions in this guide
###### Adding a dense layer to a network
```java
// Creating a network with 13 inputs
NeuralNetwork nn = new NeuralNetwork(13)
    // Adding a dense layer that receives the 13 inputs and transforms them into 10 outputs
    // And sends them to the RELU activation function
    // Note: RELU(x) = max(0, x)
    .addDenseLayer(10, ActivationFunction.RELU);
```
##### 2. Batch normalization layer: a = gamma * ((X - mean) / variance) + beta
A batch normalization layer (bath norm in short) receives a input vector X, and normalizes it to be in [-1, 1] <br/>
Then shifts it according to the learnable parameters beta, gamma to be between [-gamma + beta, gamma + beta] <br/>

Some clarification:
* beta, gamma, mean, variance are all learned during the training process
* This layer's output dimensions are the same as its input dimensions
* beta, gamma are basically the new mean and variance that the network thinks will help it learn faster
* batch norm is a data regularization technique, many other exist like L1, L2 regularization etc..., this is the one I choose to implement
###### Adding a batch norm layer to a network
```java
// Creating a network with 13 inputs
NeuralNetwork nn = new NeuralNetwork(13)
    // Adding a batch norm layer to the network
    .addBatchNormalizationLayer();
```
###### Why is this useful?
Lets look at 2 network examples:
* Without batch norm
```java
// Create a network to learn the xor operation
// Xor has 2 inputs so the network has 2 inputs
NeuralNetwork xor = new NeuralNetwork(2)
    // Add dense layer with TANH activation to go from 2 inputs to 2 outputs
    .addDenseLayer(2, ActivationFunction.TANH)
    // Add dense layer with TANH activation to go from 2 inputs to 1 outputs
    // And this is the network output
    .addDenseLayer(1, ActivationFunction.TANH);
```

* With batch norm
```java
// Create a network to learn the xor operation
// Xor has 2 inputs so the network has 2 inputs
NeuralNetwork xor = new NeuralNetwork(2)
    // Add batch norm layer
    .addBatchNormalizationLayer()
    // Add dense layer with TANH activation to go from 2 inputs to 2 outputs
    .addDenseLayer(2, ActivationFunction.TANH)
    // Add dense layer with TANH activation to go from 2 inputs to 1 outputs
    // And this is the network output
    .addDenseLayer(1, ActivationFunction.TANH);
```

When training those 2 network the one with batch norm will learn the xor operation approximately 20 times faster! 
* with batch norm: 100-150 epochs(iterations over the dataset) <br/>
  without: 2000 epochs
##### 3. Dropout layers
A dropout layer randomly drops inputs with probability p and divides the others with 1 - p (p is given when initializing) <br/>
For example for p = 0.5 and X = [1, 2, 3, 4] the input may be Dropout(X) = [0, 2 / (1 - 0.5), 3 / (1 - 0.5), 0] <br/>

Some clarification:
* Because the process is random it is not possible to know the exact output 
* Dropout layers are used to prevent the network from relying too much on specific input elements

###### Adding a dropout layer to a network
```java
// Creating a network with 13 inputs
NeuralNetwork nn = new NeuralNetwork(13)
    // Adding a dropout layer to the network with with p = 0.7
    // Meaning there is a 30% chance a input element will be dropped
    .addDropOutLayer(0.7);
```
##### 4. Convolution layers
WIP
##### 5. Max pooling layers
WIP
##### 6. Average pooling layers
WIP
#### Training your network
WIP