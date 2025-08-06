# 🏋️ NVIDIA AI Fitness Posture Tracker

## 📌 Overview

The **NVIDIA AI Fitness Posture Tracker** is a computer vision-based application that detects and classifies workout posture in real time. It uses YOLOv8 and a custom-trained classification model to help users improve form across common exercises.

---

## 📝 Description

This project leverages the power of NVIDIA GPUs and the Ultralytics YOLOv8 framework to track human body poses and classify exercise posture during strength training routines. The AI model is trained using annotated workout data split into training, validation, and testing sets. The program runs in real time using OpenCV and Python, analyzing webcam footage to give immediate feedback on posture for exercises such as:

- Squats
- Push-ups
- Sit-ups
- Bicep curls

# Files
-Datasets
 - Train: Trained my AI model
 - Val: Worked alongside the training model to see how well the AI is being trained
 - Test: Tests how well the AI works on unseen data

 - # Setup
'''bash
pip install ultralytics
