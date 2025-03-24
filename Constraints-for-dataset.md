# Data Constraints & Logic Rules
Choice of majors should be random to avoid bias in predictions.

GPA must be between 0.0 and 4.0.

Internship experience must be numerical (e.g., 0 for none, 1 for 1 internship, etc.).

Years of study should be within a valid range (e.g., 1 to 6 for undergrad/grad students).

Preferred job role must be categorical and should match one of the predefined roles.

Missing values must be handled (either by imputation or removing incomplete rows).

Numerical features must be standardized using StandardScaler.

Categorical features must be one-hot encoded using OneHotEncoder.

Dataset structure must remain the same as in training (same number of features & order).

Duplicate records should be removed to prevent data leakage.

Data should be shuffled before splitting into training and testing sets.

New dataset for prediction must have the same preprocessing applied before inference
