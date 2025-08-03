#  Coin Sorting System using Computer Vision

##  Overview
This project implements a vision-based **Coin Sorting System** that detects, classifies, and sorts coins based on physical characteristics such as size, color, and texture. It automates the process of coin identification using image processing and machine learning, with applications in vending machines, banking kiosks, and educational demos.

---

##  Key Features
-  **Coin Detection**: Identifies coins in input images using contour analysis and Hough Circle Transform.
-  **Classification**: Classifies coins by denomination using size ratios, color histograms, and/or shape descriptors.
-  **Real-Time Visualization**: Displays bounding circles, classification labels, and counts for each coin.
-  **Modular Design**: Easily extendable to support coins from different currencies or datasets.

---

##  Technologies Used
- **Python**
- **OpenCV** – For image preprocessing, detection, and analysis
- **scikit-learn** – For supervised learning (if applicable)
- **NumPy, Matplotlib** – For array ops and result visualization
