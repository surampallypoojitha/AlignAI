AlignAI 🏋️‍♂️

Personal Training, Perfected by AI

AlignAI is a browser-based AI fitness assistant that provides real-time posture correction and performance feedback during workouts using computer vision and deep learning. Built to revolutionize workout safety and effectiveness, AlignAI guides users toward perfect form—every rep, every session—without requiring wearables or external hardware.

🚀 Problem Statement

Improper exercise posture is one of the leading causes of gym injuries and ineffective training. Traditional personal training is expensive, inaccessible, and not scalable.

AlignAI solves this by delivering instant, intelligent posture correction using AI, enabling users to train safely and effectively anytime, anywhere.

💡 Solution Overview

AlignAI leverages real-time pose estimation and performance analytics to:

Track body joints and angles live through the device camera

Detect posture deviations against expert-validated standards

Provide immediate visual and audio feedback

Improve workout safety, form accuracy, and training outcomes

🔁 System Workflow
Input Capture → Pose Detection → Error Identification → Instant Feedback → User Correction


Camera Input – Captures live user movements

Pose Estimation – Extracts joint positions and angles

Posture Analysis – Compares movements with ideal form

Feedback Layer – Flags mistakes via overlays and audio alerts

Correction Loop – Enables immediate posture adjustment

✨ Key Features

Real-Time Posture Correction
Visual skeleton overlays and joint highlights identify incorrect form instantly.

Audio Feedback Alerts
Beep alerts notify users the moment posture errors occur.

No Wearables Required
Fully automated setup using only a device camera.

Expert-Validated Rules
Exercise form logic designed and verified with medical and fitness experts.

Performance Analytics
Tracks repetitions, form accuracy, and session duration.

🛠️ Technology Stack
Frontend

HTML5 – Application structure

CSS3 – Responsive styling and layout

JavaScript (ES6) – Core logic and interactivity

AI & Pose Estimation

TensorFlow.js (MoveNet) – Real-time pose detection

MediaPipe BlazePose – High-accuracy joint tracking

Visualization & Feedback

HTML Canvas – Live skeleton and joint overlays

Web Audio API – Real-time audio alerts

Data & Storage

Browser LocalStorage – Stores reps, session time, and form accuracy

⚙️ Implementation Summary

Live video feed is captured using the browser camera API

Pose estimation models identify body joints and angles in real time

Algorithms compare detected posture with predefined ideal thresholds

Incorrect posture triggers visual flags and audio feedback

User performance metrics are tracked locally for session analysis

🎯 Goals & Future Enhancements

Support for more exercises and workout types

Personalized training using historical session data

Mobile and standalone application release

Collaboration with physiotherapists for smarter feedback models

🌍 Vision & Impact

Democratizes access to expert-level posture guidance

Reduces workout injuries and long-term strain

Builds consistent, correct fitness habits

Enables safe training without a personal trainer

“The resistance that you fight physically in the gym and the resistance that you fight in life can only build a strong character.”
— Arnold Schwarzenegger

👥 Team GymGenius

Surampally Poojitha

Shraddha Desaraju

Rohan Reddy

Rohit Kothari

Neelam Chandra Kiran

📄 License

This project is intended for educational and research purposes.
