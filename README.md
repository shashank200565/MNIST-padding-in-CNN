# MNIST-padding-in-CNN


This project is a small demonstration of how padding in Convolutional Neural Networks (CNNs) affects the model structure.

📌 Overview

Padding controls how the edges of an image are handled during convolution.

Valid Padding: No padding is added. The feature map shrinks after convolution, losing edge information.

Same Padding: Padding is added so that the output has the same spatial dimensions as the input, preserving more information.

In this program, a simple CNN model is created twice:

Using padding='valid'

Using padding='same'

The model summary is printed to show the difference in output shapes.

🚀 How to Run

Install TensorFlow/Keras if not already installed:

pip install tensorflow


Run the script:

python cnn_padding_demo.py

📊 Example Output

Model summary with valid padding (reduced output dimensions)

Model summary with same padding (output retains input dimensions)

🧠 Learning Outcome

This program helps visualize how a small change in the padding parameter influences:

Output dimensions in CNNs

How much spatial information from the input is preserved
