 # iBean: Bean Leaf Disease Classification
source: https://github.com/AI-Lab-Makerere/ibean

## Overview
iBean is a machine learning project focused on classifying diseases in bean leaves using image data. The project leverages deep learning techniques to accurately identify various diseases affecting bean plants, which is crucial for improving crop yield and ensuring food security.

## Types of Diseases Classified
The model is trained to classify the following diseases:
- Angular Leaf Spot
- Bean Rust
- Healthy Leaves

<img src="images/diseases.png" alt="Bean Leaf Diseases" width="600">

## Neural Network
Neural Network mimics the human brain to recognize patterns and solve common problems in the fields of AI, machine learning, and deep learning. The neural network used in this project is a Convolutional Neural Network (CNN), which is particularly effective for image classification tasks.

<img src="images/neural_network.png" alt="Neural Network Architecture" width="600">

## Convolutional Neural Network (CNN)
CNNs are a class of deep neural networks that are particularly well-suited for analyzing visual imagery. They consist of multiple layers, including convolutional layers, pooling layers, and fully connected layers, which work together to extract features from images and classify them.
<img src="images/cnn.png" alt="CNN Architecture" width="600">

Image classification or object recognition is a problem is passing an image as a parameter and predicting whether a condition is satisfied or not (cat or not, dot or not), or the probability or most satisfying condition for an image. We are able to quickly recognize patterns, generalize from previous information and knowledge.

<image src="images/image_classification.png" alt="Image Classification Process" width="600">

## Layers of Convolutional neural network
The multiple layers of a CNN include:
1. Convolutional Layer: This layer applies a set of filters to the input image to extract features such as edges, textures, and shapes.
2. Activation Function (ReLU): The Rectified Linear Unit (ReLU) activation function introduces non-linearity to the model, allowing it to learn complex patterns.
3. Pooling Layer: This layer reduces the spatial dimensions of the feature maps, which helps to decrease computational load and control overfitting.
4. Fully Connected Layer: This layer connects every neuron in one layer to every neuron in the next layer, enabling the model to make final classifications based on the extracted features.

<img src="images/cnn_layers.png" alt="Layers of CNN" width="600">

## Results

```
Final Test Accuracy: 90.62%

Final Classification Report:
                    precision    recall  f1-score   support

angular_leaf_spot       0.86      0.86      0.86        43
        bean_rust       0.82      0.84      0.83        43
          healthy       0.98      0.95      0.96        42

         accuracy                           0.88       128
        macro avg       0.88      0.88      0.88       128
     weighted avg       0.88      0.88      0.88       128
```

<img src="images/image.png" alt="Model Results" width="600">

---

> No need to say anything more. This project definitely sucks...
>
>Just kill me already.

made by [@prabinpanta0]("https://github.com/prabinpanta0")