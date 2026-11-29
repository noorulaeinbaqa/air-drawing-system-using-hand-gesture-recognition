#  Air Drawing System

## Project Overview

Air Drawing system is a Python-based desktop application that allows users to draw on a digital canvas using hand gestures in front of a webcam, without requiring a mouse, touchscreen, or physical drawing device.

The system uses computer vision and machine learning techniques to detect and track hand movements, recognize gestures, and translate them into drawing commands in real time.

By combining OpenCV, MediaPipe, and machine learning-based gesture recognition, Air Drawing system provides an interactive and touchless drawing experience.

## Project Objectives

- Develop a touchless drawing application using hand gestures.
- Detect and track hand landmarks through a webcam.
- Recognize user gestures using a machine learning model.
- Provide interactive drawing tools controlled by hand movements.
- Automatically recognize basic shapes drawn by users.
- Improve drawing accuracy through movement smoothing.

##  Key Features

### 1. Air Drawing and Hand Tracking

Detects and tracks hand movements using a webcam. Users can draw on a digital canvas by moving their fingers in the air.

### 2. ML-Based Gesture Recognition

Uses a trained machine learning model to identify hand gestures and convert them into corresponding application commands.

### 3. Smart Shape Recognition

Automatically detects and recognizes basic geometric shapes, such as circles, rectangles, and triangles, from user drawings.

### 4. Gesture-Controlled Drawing Tools

Allows users to control drawing functions through hand gestures, including:

- Drawing and stopping drawing
- Selecting drawing colors
- Changing brush sizes
- Erasing drawings
- Clearing the canvas

### 5. Drawing Smoothing

Applies smoothing techniques to reduce unwanted hand movement fluctuations and produce cleaner, more accurate drawings.

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Webcam access and image processing |
| MediaPipe | Hand landmark detection and tracking |
| NumPy | Numerical operations and coordinate processing |
| Scikit-learn | Machine learning-based gesture classification |
| Random Forest | Gesture classification algorithm |
| PyQt5 / PySide6 | Desktop graphical user interface |
| Joblib | Saving and loading the trained ML model |

## System Workflow

The application follows the following processing workflow:

1. **Webcam Input:** Captures real-time video frames.
2. **Hand Detection:** MediaPipe identifies hand landmarks.
3. **Gesture Recognition:** The machine learning model classifies detected hand gestures.
4. **Gesture Processing:** Recognized gestures are translated into application commands.
5. **Drawing Engine:** Finger coordinates are processed and converted into drawing movements.
6. **Shape Recognition:** The system analyzes drawing patterns and identifies supported geometric shapes.
7. **Canvas Output:** The resulting drawing is displayed on the digital canvas.

