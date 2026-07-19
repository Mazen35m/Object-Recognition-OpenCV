# Real-Time Object Recognition 📷 

![Python](https://img.shields.io/badge/Python-3.13-blue) ![OpenCV](https://img.shields.io/badge/OpenCV-4.10-green)

## 📌 Project Overview
This project is a real-time object recognition application built with Python and OpenCV. It uses a lightweight, pre-trained **MobileNet SSD (Single Shot Detector)** model to identify and locate objects using a live webcam feed. 

The model is capable of recognizing **20 different classes** of objects (including people, cars, chairs, monitors, and animals) in real-time. It draws bounding boxes around detected objects and displays the classification label along with the confidence score.

## 🛠️ Prerequisites
To run this project smoothly without compatibility issues, it is recommended to use **Anaconda** as a virtual environment and **Visual Studio Code** with the Jupyter Notebook extension.

* **Python 3.13** (or compatible versions)
* **OpenCV** (Version `4.10.0.84` is specifically required to avoid Caffe module errors in newer Python builds)
* **NumPy**

## 🚀 How to Run the Project

**Step 1: Download the Files**
Clone this repository or download the files as a ZIP. Ensure that the main code file (`app.ipynb`) and the model files (`.prototxt` and `.caffemodel`) are kept together in the same folder.

**Step 2: Open the Environment**
Launch Visual Studio Code, open the project folder, and open the `app.ipynb` file.

**Step 3: Install Dependencies**
To ensure you have the correct, compatible versions of the required libraries, run the following command in an empty Jupyter Notebook cell:
```python
%pip install opencv-python==4.10.0.84 numpy
(Important: After the installation is complete, make sure to Restart the Kernel in your Jupyter environment).
```

**Step 4: Execute the Code**
Run the main code cell. Your webcam will activate automatically, and the object detection will begin.

    To exit the camera window and stop the application, simply press the q key on your keyboard.
    
