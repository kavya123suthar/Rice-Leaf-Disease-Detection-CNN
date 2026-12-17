# Rice-Leaf-Disease-Detection-CNN
Rice leaf disease classification using CNN, MobileNetV2 and EfficientNetB0

# Rice Leaf Disease Detection Using CNN

## Project Overview
A deep learning project that classifies rice leaf images into three disease categories using Convolutional Neural Networks and transfer learning.

## Dataset
Total images: 119

- Bacterial leaf blight: 40
- Brown spot: 40
- Leaf smut: 39

## Models Compared
1. Custom CNN
2. Custom CNN with Augmentation
3. MobileNetV2 (Frozen)
4. MobileNetV2 (Fine-tuned)
5. EfficientNetB0 (Frozen)
6. EfficientNetB0 (Fine-tuned)

## Best Model
MobileNetV2 (Frozen)

## Results
- Validation accuracy: 100%
- Test accuracy: 83.33%
- Test macro F1-score: 0.831
- 5-fold cross-validation mean accuracy: 89.2%
- Cross-validation standard deviation: 7.8 percentage points

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Files
- Rice_Leaf_Disease_CNN_COMPLETE.ipynb
- rice_leaf_best_model.keras

## Limitations
The dataset contains only 119 images. Further evaluation on a larger and more diverse dataset is necessary before real-world deployment.
