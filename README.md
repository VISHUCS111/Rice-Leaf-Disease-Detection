
# Rice Leaf Disease Detection using Deep Learning

## Project Overview

This project focuses on classifying rice leaf diseases using Deep Learning and Transfer Learning techniques.

The objective is to develop an image classification model that can identify three types of rice leaf diseases:

1. Bacterial Leaf Blight
2. Brown Spot
3. Leaf Smut

The project uses Convolutional Neural Networks (CNN) and pretrained transfer learning architectures to compare classification performance and identify a suitable model.

## Dataset Information

The dataset contains rice leaf images belonging to three disease categories.

| Disease Class | Number of Images |
|---|---:|
| Bacterial Leaf Blight | 40 |
| Brown Spot | 40 |
| Leaf Smut | 39 |
| **Total** | **119** |

- Image format: JPEG
- Image mode: RGB
- Input image size: 224 × 224 pixels
- Training images: 83
- Validation images: 18
- Testing images: 18

**Dataset Note:** The assignment document mentions 120 images and refers to Leaf Blast in one task description. However, the supplied dataset contains 119 images, and its third class is Leaf Smut. The actual dataset folders were used for this project.

## Project Workflow

1. Data Collection and Loading
2. Exploratory Data Analysis (EDA)
3. Image Quality Checking
4. Data Cleaning and Label Encoding
5. Train, Validation and Test Splitting
6. Image Resizing and Preprocessing
7. Data Augmentation
8. Baseline CNN Model Development
9. Transfer Learning Model Development
10. Model Evaluation and Comparison
11. Single Image Disease Prediction
12. Model Saving and Exporting

## Image Preprocessing

- Converted images into RGB format.
- Resized images to 224 × 224 pixels.
- Preserved the original aspect ratio using padding.
- Converted images into numerical arrays.
- Applied model-specific preprocessing for pretrained architectures.

## Data Augmentation

Image augmentation was applied to training images to improve model generalization.

Techniques used:

- Rotation
- Width shifting
- Height shifting
- Zooming
- Horizontal flipping

Augmentation was applied only to the training dataset. Validation and test images were kept unchanged.

## Models Implemented

Four deep learning models were developed and evaluated:

1. Baseline CNN
2. MobileNetV2
3. EfficientNetB0
4. ResNet50

MobileNetV2, EfficientNetB0 and ResNet50 used ImageNet pretrained weights with frozen base layers and custom classification heads.

## Model Performance Comparison

| Model | Test Accuracy | Test Loss | Macro F1 Score |
|---|---:|---:|---:|
| Baseline CNN | 61.11% | 0.6926 | 0.55 |
| MobileNetV2 | 94.44% | 0.1969 | 0.94 |
| EfficientNetB0 | 100% | 0.0709 | 1.00 |
| ResNet50 | 100% | 0.0397 | 1.00 |

EfficientNetB0 was selected as the preferred candidate because it achieved 100% test accuracy with substantially fewer parameters than ResNet50.

## Final Model

Selected Model: **EfficientNetB0**

Model File:

`rice_leaf_disease_efficientnet.keras`

Total Parameters: 4,213,926

The model supports classification into:

- Bacterial Leaf Blight
- Brown Spot
- Leaf Smut

## Prediction

A single-image prediction function was developed to:

1. Load a rice leaf image.
2. Convert it into RGB format.
3. Resize it while preserving aspect ratio.
4. Apply the required image preprocessing.
5. Predict the disease using EfficientNetB0.
6. Display the predicted disease and confidence score.

A sample Leaf Smut image was correctly classified with 96.90% prediction confidence.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Pillow
- Scikit-learn
- Jupyter Notebook
- Transfer Learning
- Convolutional Neural Networks

## Project Limitations

- The dataset contains only 119 images.
- The test dataset contains only 18 images.
- The 100% test accuracy should not be interpreted as proof of real-world production performance.
- The dataset contains only three disease classes.
- No healthy rice leaf images are available.
- The model has not been validated on an independent external dataset.

Therefore, the model should be considered an experimental classification system until it is evaluated using a larger and more diverse dataset.

## Conclusion

This project demonstrates the application of Deep Learning and Transfer Learning for rice leaf disease classification.

Among the four evaluated models, EfficientNetB0 achieved 100% accuracy on the available test set while maintaining a considerably smaller architecture than ResNet50.

The project provides a foundation for further development of automated rice leaf disease classification systems.

## Repository Contents

- `RL_01.ipynb` – Complete project notebook.
- `rice_leaf_disease_efficientnet.keras` – Selected trained model.
- `requirements.txt` – Required Python libraries.
- `.gitignore` – Files excluded from Git tracking.

## Author

Deep Learning Project – PRCP-1001 Rice Leaf Disease Detection
