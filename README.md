🧠# Aritificial-Neural-Network-Model-Fashion-MNIST-

This project implements an Artificial Neural Network (ANN) model trained on the Fashion MNIST dataset to classify images of clothing items into 10 different categories. The model achieves an accuracy of 88.65% on the test dataset.

Fashion-MNIST is a dataset of Zalando's article images—consisting of a training set of 60,000 examples and a test set of 10,000 examples. Each example is a 28x28 grayscale image, associated with a label from 10 classes. Zalando intends Fashion-MNIST to serve as a direct drop-in replacement for the original MNIST dataset for benchmarking machine learning algorithms. It shares the same image size and structure of training and testing splits.

Each image is 28 pixels in height and 28 pixels in width, for a total of 784 pixels in total. Each pixel has a single pixel-value associated with it, indicating the lightness or darkness of that pixel, with higher numbers meaning darker. This pixel-value is an integer between 0 and 255. The training and test data sets have 785 columns. The first column consists of the class labels (see above), and represents the article of clothing. The rest of the columns contain the pixel-values of the associated image.

To locate a pixel on the image, suppose that we have decomposed x as x = i * 28 + j, where i and j are integers between 0 and 27. The pixel is located on row i and column j of a 28 x 28 matrix.
For example, pixel31 indicates the pixel that is in the fourth column from the left, and the second row from the top, as in the ascii-diagram below.

🚀 Project Overview

Dataset: Fashion MNIST (60,000 training and 10,000 testing grayscale images of size 28×28)
Model Type: Fully Connected Artificial Neural Network (ANN)
Frameworks Used: Pytorch
Accuracy Achieved: 88.65%
Loss Function: CrossEntropyLoss Function
Optimizer: Stochastic Gradient Descent (SGD)
Activation Functions: ReLU, Linear and Softmax

🧰 Technologies Used

Programming Language: Python

Framework: Pytorch

Libraries : Pandas , Numpy , Scikit Learn , Matplotlib 


<img width="948" height="985" alt="download" src="https://github.com/user-attachments/assets/e1bca5b9-c147-4b80-be42-64634c39368b" />
<img width="1536" height="1024" alt="13f4bd84-16b9-4603-b385-0d51119bf1dc" src="https://github.com/user-attachments/assets/5587ecb8-b040-42fc-9fa6-608b2f9c5c38" />

📊 Results

Training Accuracy :	~89%

Test Accuracy :	88.65%

Loss after 100 epochs : 0.06




