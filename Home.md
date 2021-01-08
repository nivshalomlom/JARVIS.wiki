# Welcome to the JARVIS wiki!

## Quick start guide

### Set up guide:
1. Open your IDE of choice <br/>
2. Open a new / existing project <br/>
3. Add the JARVIS library into your project: <br/>
   a. If using the jar file, import it as a library <br/>
   b. If using the source code just copy the folder into you project <br/>

### Building your first network
First things first you need to initialize a instance of the neural network class and specify the amount of incoming inputs: <br/> 
```java
// For example this is a neural network that expects a double array with 13 elements
NeuralNetwork nn = new NeuralNetwork(13)
```
Next thing on the list is adding layers and building your network. <br/>
There are many layer types and the first one ill show here is the dense layer type.
#### Dense layer
A dense layer can be expressed in a mathematical way: a = W * X + B <br/>
Or in a graphical way: <br/>



<a href="https://imgur.com/UaoTf2M"><img src="https://i.imgur.com/UaoTf2M.png" title="source: imgur.com" /></a>