# Fruit Classification Using Machine Learning and Deep Learning

## Project Overview
This project explores different machine learning and deep learning approaches for fruit image classification using the Kaggle Fruit Classification dataset. The goal was to compare traditional machine learning techniques with convolutional neural networks (CNNs) and transfer learning models to determine the most effective approach for image recognition tasks.

This project was developed as part of my MSc AI & Data Science portfolio and demonstrates practical applications of computer vision and model evaluation.

---

# Objectives
- Build an image classification pipeline for fruit recognition.
- Compare machine learning and deep learning approaches.
- Evaluate model performance using classification metrics.
- Investigate model limitations and prediction errors.
- Demonstrate practical computer vision workflows.

---

# Dataset
Dataset: Fruit Classification (10 Classes) from Kaggle

The dataset contains labelled fruit images across multiple categories and was split into training and testing datasets for supervised learning.

Example classes include:
- Apple
- Banana
- Orange
- Mango
- Pineapple
- Strawberry
- Watermelon

---

# Technologies Used

## Programming & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## Machine Learning Models
- Random Forest Classifier
- Custom CNN
- MobileNetV2
- MobileNetV3Small

---

# Project Workflow

## 1. Data Preparation
- Imported and cleaned image dataset
- Split data into training and testing sets
- Applied preprocessing and normalization
- Built image pipelines for model training

## 2. Exploratory Data Analysis
- Visualized fruit samples
- Checked image distributions
- Reviewed class balance

## 3. Model Development
The following models were developed and compared:

### Random Forest Classifier
Traditional machine learning baseline model.

### Custom CNN
A convolutional neural network developed from scratch for image recognition.

### MobileNetV2
Transfer learning model using pretrained weights.

### MobileNetV3Small
Lightweight transfer learning model with strong classification performance.

---

# Model Evaluation

The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The MobileNetV3Small model achieved the strongest overall performance and demonstrated the best balance between efficiency and prediction accuracy.

---

# Key Findings
- Transfer learning significantly outperformed the Random Forest approach.
- MobileNet architectures improved prediction accuracy.
- Deep learning models extracted image features more effectively.
- Most misclassifications occurred between visually similar fruits.

---

# Business Impact

This project demonstrates how AI-powered image classification systems can support real-world automation and decision-making across industries.

Potential applications include:
- Automated supermarket checkout systems
- Smart inventory management
- Agricultural quality control
- Food sorting and packaging automation
- AI-powered retail analytics

---

# Screenshots & Visuals

## Dataset Samples
(Add screenshot here)

## Model Accuracy
(Add screenshot here)

## Confusion Matrix
(Add screenshot here)

## Prediction Examples
(Add screenshot here)

---

# Repository Structure

```bash
fruit-classification-project/
│
├── fruit_data_classification.ipynb
├── README.md
├── presentation_slides.pdf
├── requirements.txt
└── screenshots/
```

---

# Future Improvements
- Deploy the model as a web application
- Add real-time image prediction
- Expand dataset size
- Apply advanced data augmentation
- Explore EfficientNet and Vision Transformers

---

# Author

## Ferdinand Ekpo

MSc AI & Data Science | Data Analyst | AI & Machine Learning Enthusiast

Interested in applying AI and analytics to solve real-world business and social challenges.