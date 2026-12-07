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
- Baseline model test MAE: 1.6456
- Baseline model test R2: 0.9112
- Improved model test MAE: 1.5014
- Improved model test R2: 0.9214
