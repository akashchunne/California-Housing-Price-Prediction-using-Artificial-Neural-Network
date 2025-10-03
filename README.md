# California-Housing-Price-Prediction-using-Artificial-Neural-Network
This project implements a regression model using a neural network to predict California housing prices based on multiple numerical features such as median income, house age, and average rooms.
California Housing Price Prediction using Neural Network






Project Overview

This project implements a regression model using a neural network to predict California housing prices based on multiple numerical features such as median income, house age, and average rooms.

Dataset

Source: fetch_california_housing from sklearn.datasets

Features: 8 numerical features (e.g., MedInc, HouseAge, AveRooms, AveOccup, Latitude, Longitude, etc.)

Target: Median house value (target)

Data Preprocessing

Split the dataset into training, validation, and test sets.

Scale features using StandardScaler for better model convergence.

Model Architecture

Type: Sequential Neural Network (ANN)

Layers:

Dense(30, activation='relu')

Dense(10, activation='relu')

Dense(5, activation='relu')

Dense(1) → Output layer (regression)

Loss Function: Mean Squared Error (mse)

Optimizer: Stochastic Gradient Descent (sgd)

Training

Epochs: 20

Validation: Model evaluated on validation set after each epoch

history = model.fit(X_train, y_train, epochs=20, validation_data=(X_valid, y_valid))

**Evaluation**

**Evaluate on test set:**

loss = model.evaluate(X_test, y_test)
print("Test Loss:", loss)


**Predict for a new sample:**

new_sample = X_test[0].reshape((1, 8))
prediction = model.predict(new_sample)
print("Predicted value:", prediction[0][0])
print("Actual value:", y_test.iloc[0, 0])


**Example Output:**

Predicted value: 0.690
Actual value: 0.477
<img width="1536" height="1024" alt="Layers Image" src="https://github.com/user-attachments/assets/e613cfab-3082-4465-8f11-c2ae19f171b7" />
