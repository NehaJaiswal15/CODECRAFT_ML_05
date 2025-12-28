# Food Recognition and Calorie Estimation

This project implements a **food recognition system using a Convolutional Neural Network (CNN)** and estimates the **calorie content** of the detected food item. It is developed as part of the **CodeCraft Internship (Task-05)**.

## Dataset
- Food-101 Dataset (subset used)
- https://www.kaggle.com/dansbecker/food-101
- Only selected food classes were used to enable efficient CPU training.
- Dataset is not included in the repository.


## Approach
- Image classification using **MobileNetV2 (transfer learning)**
- Images resized to 128×128 and normalized
- Model predicts the food category
- Calories are estimated using a predefined calorie mapping for each food class

## Food Classes Used
- apple_pie
- chicken_curry
- donuts
- fried_rice
- ice_cream
- omelette
- pizza
- sashimi
- steak
- sushi

## Output
- Predicted food item from an image
- Estimated calorie value (per serving)

Example:
