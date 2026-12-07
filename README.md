# Car Fuel Economy (Auto MPG)

## Project Overview
This project trains and evaluates PyTorch neural network regression models to predict car fuel economy in miles per gallon using the Auto MPG dataset.

## Team Members
- Fahreddin Öztürk
- Taylan Akaslan

## Dataset & Preprocessing
- Auto MPG from UCI Machine Learning Repository (`id=9`)
- 392 clean rows after removing missing `horsepower` entries
- 11 input features after one-hot encoding `origin` and adding `power_to_weight` and `disp_per_cyl` ratios, target `mpg`

## Final Results

| Version | Features | Model | Test MAE | Test R2 |
| :--- | :---: | :--- | :---: | :---: |
| Initial Run | 7 | Baseline | 1.5606 | 0.9206 |
| Initial Run | 7 | Improved | 1.7508 | 0.9057 |
| Final Run | 11 | Baseline | 1.6456 | 0.9112 |
| Final Run | 11 | Improved | **1.5014** | **0.9214** |
