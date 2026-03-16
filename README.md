# Rice-Leaf-Disease
Rice leaf disease classification using hand-crafted image features and 7 ML models 
## Overview
Detects and classifies 3 rice leaf diseases from images using 
hand-crafted feature extraction and classical Machine Learning models.

## Disease Classes
- Bacterial Leaf Blight
- Brown Spot
- Leaf Smut

## Approach
- 119 rice leaf images processed using OpenCV
- 216-dimensional feature vector per image
- 6 data augmentation techniques applied
- 7 ML models compared with 5-fold cross - validation

## Best Model
Random Forest (Tuned) — Test Accuracy: 100%, Macro F1: 1.0

## Tech Stack
Python, OpenCV, scikit-learn, pandas, matplotlib, seaborn

## Dataset
Provided as PRCP-1001-RiceLeaf
Download from: https://www.kaggle.com/datasets/vbookshelf/rice-leaf-diseases
