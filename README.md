# 🎓 Student Performance Prediction using Deep Learning (MLP)

## 📘 Overview
This project applies **Exploratory Data Analysis (EDA)** and a **Deep Learning (Multilayer Perceptron - MLP)** model to predict students’ **Final_Grade** based on academic, behavioral, and demographic factors.  
The goal is to analyze how features like study hours, attendance, project scores, and participation affect performance and to classify students into performance categories.

## 📊 Dataset
**Filename:** `Student_Performance_Dataset.csv`  
**Records:** 500 students  
**Features:** 15 columns (14 features + target variable)

| Feature | Description |
|---------|-------------|
| Student_ID | Unique identifier for each student |
| Age | Age of the student |
| Gender | Male / Female |
| Study_Hours | Average daily study time |
| Attendance_Percentage | Percentage of classes attended |
| Assignments_Submitted | Number of assignments completed |
| Project_Score | Score in project work |
| Theory_Score | Marks in theory subjects |
| Practical_Score | Marks in lab/practical subjects |
| Parental_Education | Parent’s highest education level |
| Internet_Access | Yes / No |
| Participation | Co-curricular involvement level |
| Test_Preparation_Course | Whether test preparation course was attended |
| Lab_Score | Lab assessment score |
| Final_Grade | 🎯 Target variable — Overall performance category |

## 🧠 Objective
- Perform **EDA** to identify patterns affecting student performance.  
- Preprocess data (handle missing values, encode categorical features, normalize numerical values).  
- Train a **Deep Learning MLP model** for classification of Final_Grade.  
- Evaluate model performance using **Accuracy, Confusion Matrix, ROC-AUC**, and classification report.  
- Visualize feature relationships, learning curves, and prediction outcomes.

## ⚙️ Methodology
1. **Data Preprocessing:**  
   - Remove duplicates and handle missing values.  
   - Encode categorical variables with `LabelEncoder`.  
   - Normalize numerical features using `StandardScaler`.  
   - Split data into training (70%), validation (15%), and test (15%) sets.

2. **Model Architecture (MLP):**  
   - Input Layer: 14 features  
   - Hidden Layer 1: 64 neurons, ReLU activation, 30% dropout  
   - Hidden Layer 2: 32 neurons, ReLU activation, 30% dropout  
   - Output Layer: Number of classes in Final_Grade (softmax activation)  
   - Optimizer: Adam, Loss: Categorical Crossentropy  

3. **Evaluation Metrics:**  
   - Accuracy  
   - Confusion Matrix  
   - ROC Curve & AUC  
   - Classification Report (Precision, Recall, F1-score)  

4. **Visualization:**  
   - Gender distribution, correlation heatmap  
   - Attendance vs Final_Grade, pairplots  
   - Study Hours distribution, bar charts of practical vs theory scores  
   - Training loss & accuracy curves  
   - Confusion matrix and ROC curve plots

## 📈 Results Summary
| Metric | Value (approx.) |
|--------|----------------|
| Accuracy | ~91% |
| ROC-AUC | ~0.94 |
| Confusion Matrix | See plot for class-wise performance |

✅ The MLP model demonstrates strong predictive ability, effectively classifying students into performance categories based on academic and behavioral features.

## 📦 Dependencies
Install the required Python libraries:
```bash
pip install pandas numpy seaborn matplotlib scikit-learn tensorflow
```

## 📂 Usage
1. Upload `Student_Performance_Dataset.csv` in Google Colab.  
2. Run the notebook step-by-step (Data Loading → EDA → Preprocessing → Model Training → Evaluation).  
3. Observe visualizations and evaluation metrics for insights into student performance patterns.
