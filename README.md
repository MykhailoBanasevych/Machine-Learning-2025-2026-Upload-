Neural Network Explorations: From Scratch to MLPs
Author: Mykhailo Banasevych

Course: Machine Learning

What’s this project about?
This project is a deep dive into how neural networks actually "think." I wanted to move past just calling .fit() on a pre-built library and really see what's happening under the hood.

The work is split into two main parts:

1. Building a Perceptron from the ground up using only NumPy to classify flowers.

2. Stress-testing a Multilayer Perceptron (MLP) using the MNIST digit dataset to see how much "noise" and transformation a model can take before it breaks.


    1. The "Back to Basics" Perceptron
In Iris_Perceptron_from_scratch.ipynb, I avoided the easy route of using Scikit-Learn's built-in models. Instead, I implemented the logic using NumPy.

My approach:
- The Math: I implemented the classic update rules where the model adjusts its weights and bias based on misclassifications.

- The Data: I used the Iris dataset, focusing on Petal length and width to separate Iris-Setosa from other species.

- Visualizing the "Aha!" Moment: I included a decision boundary plot. It’s pretty cool to see the line shift and eventually snap into a position that perfectly separates the two groups.

- Results: Since the data is linearly separable, the model hit 100% accuracy quite easily. It serves as a great proof of concept for the simplest form of a neural network.


2. Pushing the MLP to its Limits
In Multilayer_Perceptron_MNIST.ipynb, the goal shifted from "how it works" to "how robust is it?" I built a standard MLP with two hidden layers and then messed with the input data in two specific ways:

- The Baseline: I trained it on the standard 28x28 MNIST digits. It cruised to about 98% accuracy.

- The "Crop" Test: I stripped 10 pixels off every edge, leaving just a tiny 8x8 center. Predictably, accuracy tanked. It turns out that when you delete 90% of the image, even a good model struggles because the context of the digit's stroke is lost.

- The "Scramble" Test (Pixel Permutation): This was the most interesting part. I randomly shuffled every pixel in the image. To a human, it looks like static. But the MLP? It barely cared. It still achieved high accuracy.

The Big Takeaway:
This experiment proved that MLPs are spatially blind. Unlike us (or CNNs), they don't look at the "shape" of a 3; they look at the statistical relationship between input features. As long as the scramble is consistent, the model can learn the pattern of the "noise" just as well as the pattern of the digit.

How to use this

Grab the dependencies: pip install -r requirements.txt

Fire up the notebooks.

Check out the out/ folder after running—I've set it up to save logs and plots so you can track the training history without re-running everything.