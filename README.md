# 🎥 AI Color, Face & Mood Detection using OpenCV

## 📌 Project Overview

This project is a **real-time computer vision application** developed
using **Python and OpenCV**.\
It detects **colors (Blue & Red)**, **human faces**, and **facial mood
(Happy / Serious)** using a webcam.

The project demonstrates fundamental concepts of **Artificial
Intelligence, Computer Vision, and Image Processing**, making it ideal
for **students, mini-projects, workshops, and viva demonstrations**.

------------------------------------------------------------------------

## 🚀 Features

-   🎨 Real-time **Blue and Red color detection**
-   🙂 **Face detection** using Haar Cascade Classifier
-   😄 **Smile-based mood detection**
-   🔴 Blinking cursor effect for red color detection
-   🧠 Simple mood-to-mind state interpretation
-   📷 Live webcam processing

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   **Programming Language:** Python 3.x\
-   **Libraries:**
    -   OpenCV (`cv2`)\
    -   NumPy (`numpy`)\
-   **Algorithm:** Haar Cascade Classifier\
-   **Platform:** Windows / Linux / macOS

------------------------------------------------------------------------

## 📂 Project Structure

    AI-Color-Face-Mood-Detection/
    │
    ├── main.py              # Main Python program
    ├── README.md            # Project documentation
    └── requirements.txt     # Required libraries

------------------------------------------------------------------------

## ⚙️ Installation & Setup

### 🔹 Step 1: Install Python

Download Python from: https://www.python.org\
(Check **Add Python to PATH** during installation)

### 🔹 Step 2: Install Required Libraries

Open terminal / command prompt and run:

    python -m pip install opencv-python numpy

### 🔹 Step 3: Run the Project

    python main.py

Press **ESC** key to exit the program.

------------------------------------------------------------------------

## 🧪 How It Works

### 🎨 Color Detection

-   Converts frame from **BGR to HSV**
-   Applies color masking using predefined HSV ranges
-   Draws bounding boxes around detected colors

### 🙂 Face Detection

-   Uses Haar Cascade to detect faces
-   Draws a rectangle around detected faces

### 😄 Mood Detection

-   Smile detection inside face region
-   If smile detected → **Happy**
-   Otherwise → **Serious**

------------------------------------------------------------------------

## 📸 Output

-   Live video window showing:
    -   Detected colors
    -   Face bounding boxes
    -   Mood and mind status

------------------------------------------------------------------------

## 🎓 Use Cases

-   AI / ML Mini Project
-   Computer Vision Demonstration
-   College Assignment
-   Workshop / Hackathon Project
-   Resume / Portfolio Project

------------------------------------------------------------------------

## ⚠️ Limitations

-   Smile detection may fail in low light
-   Haar Cascade is less accurate than deep learning models
-   Only basic mood detection (Happy / Serious)

------------------------------------------------------------------------

## 🔮 Future Enhancements

-   Deep learning-based face recognition
-   Emotion classification using CNN
-   Gesture-based cursor control
-   Voice feedback integration
-   Multi-face emotion tracking

------------------------------------------------------------------------

## 🧑‍💻 Author

**Rajesh Kumar Swain**\
B.Tech -- CSE (AI & ML)

------------------------------------------------------------------------

## 📜 License

This project is open-source and free to use for educational purposes.
