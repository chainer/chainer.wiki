Google Summer of Code

# Expand the Knowledge Base

Assist in the updating of the Chainer documentation, which emphasis on improving the documentation within the code, such as the [function and link descriptions](https://github.com/chainer/chainer/issues/2182) and [chains documentation](https://github.com/chainer/chainer/issues/5039).

Add additional examples to the Chainer zoo by looking at recent papers or popular approaches, and implement them in Chainer, both in the official documentation and for the examples/ directory.

## Potential Mentors

Crissman

## Difficulty and Requirements

**Medium to Hard**

You need know:

Python

Machine learning code basics

Sphinx-docs (optional)

## First Steps

Survey the existing [functions](https://docs.chainer.org/en/stable/reference/functions.html) in Chainer, and compare the documentation with documentation for other deep learning frameworks. Note what you feel is a clear explanation and inconsistencies in the Chainer documentation, then improve the Chainer documentation.

Read current papers and implement the approach from the paper in Chainer to increase the examples available for Chainer and confirm the reproducibility of the paper.

## Why this is cool

Increase the usability of a top tier machine learning framework. Deepen your own understanding of machine learning by helping explain it to others. Help users easily understand how to implement the model they’re looking for. Learn to work with self-documenting code in a large open-source project. Build relationships with coders in a top tier startup in Japan.

# Expand Chainer Primitive Operations

## Potential Mentors

Tokui, Nishino, Vincent, Imanishi

## Difficulty and Requirements

Medium

## First Steps

Survey the existing operators in Chainer, and compare the feature set with that of other multidimensional array libraries and deep learning frameworks. Find what is lacking in Chainer, and plan what you will implement for it.

Try implementing one of the operators to learn the workflow for adding a new differentiable function in Chainer.

## Why this is cool

Learn how a deep learning framework is implemented, and learn techniques for it.

# Expand ChainerX Ops

* indexing routines

* reshape/transposition routines

* mathematical functions

* linear algebra routines

* statistics routines

* random number generators and probability distributions

* sparse matrix

* FFT

## Potential Mentors

Tokui, Nishino, Vincent, Imanishi

## Difficulty and Requirements

**Medium**

You need know:

C++

Python

Numpy

Machine learning code basics (backpropagation)

## First Steps

Try ChainerX in both C++ and Python to learn the basic API concepts. Read through the ndarray implementation (in C++) and existing operators/routines to find its design and the how it is implemented.

Pick one of the operators from a pool of candidate operators to add. Try implementing it for the native backend (CPU) to learn the overall workflow of adding a new operator to ChainerX.

## Why this is cool

Learn how to implement fast calculations on multidimensional arrays

# Implement LSTM on ChainerX

## Potential Mentors

Tokui, Nishino, Vincent, Imanishi

## Difficulty and Requirements

**Difficult**

You need know:

C++

Python

Numpy

Machine learning code basics (LSTM)

## First Steps

## Why this is cool

Drive Recurrent Neural Networks from Python to C++ and witness the speed improvements from your efforts. Work together in a distributed workforce to enable an additional class of accelerated Neural Networks in the Chainer framework.

# ChainerX C++ API Tutorial

Tokui, Nishino, Vincent, Imanishi

Easy

You need know:

C++

Machine Learning

## First Steps

* Look through Chainer Python Tutorial.

* Learn ChainerX C++ API.

* Write the tutorial. You may follow the line of existing tutorials but may also include your ideas to make it more easier to understand for ML beginners.

## Why this is cool

* This project provides an opportunity to learn in-depth usage of the cutting-edge C++ machine learning framework. You will also learn how to write a good documentation for ML beginners.

ChainerX Language Binding

## Potential Mentors

Tokui, Nishino, Vincent, Imanishi

Medium to Hard

You need know:

C and C++

Any other language

## First Steps

* Decide the language for which you want to write the binding.

* Learn ChainerX C++ API.

* Check out ChainerX Python Examples.

* Learn how to write a binding in the language you decided.

## Why this is cool

* Provides an opportunity to learn the basics of interop between languages.

* Helps a number of users of the language to benefit from the fast ML framework.

# Expand Chainer Compiler Coverage

* Map Python functions to ONNX (e.g., chainer/functions/activation)

* Map ONNX ops to ChainerX routines (e.g., Tile)

* Define gradient for ops

* Implement complex Python feature such as break

## Potential Mentors

Hamaji

## Difficulty and Requirements

**Medium to Hard**

You need know:

Python or C++

Chainer or ONNX

Machine learning code basics

## First Steps

* Learn how chainer compiler works

* Learn Python AST, ONNX, or ChainerX

## Why this is cool

Learn the structure of a compiler stack which spans on broad computer science areas

Students can choose which part of the compiler stack to work onn

# FFT Functions Expansion for CuPy

## Potential Mentors

?

## Difficulty and Requirements

**Medium**

You need know:

Python

Numpy

Machine learning code basics

cuDNN (optional)

## First Steps

Survey the gap between Numpy FFT functions and CuPy FFT functions, and assess which functions should be added to CuPy and which functions are most important. Familiarize yourself with CuPy coding style and implement the missing functions.

## Why this is cool

Help bring Numpy syntax coding into the modern age of GPU calculations by adding advanced FFT functions into CuPy. Expand the number of functions available for use on the GPU to allow more code to execute transparently on the GPU. Build relationships with coders in a top tier startup in Japan.