# 📚 StudySense AI

An AI-powered student alertness monitoring system that helps improve study productivity by detecting drowsiness in real time using computer vision. The application analyzes facial landmarks through a webcam, monitors alertness levels, provides voice feedback, and recommends short breaks when sustained sleepiness is detected.

---

## 🌐 Live Demo

> Replace the link below with your deployed Netlify URL.

**https://studydostlandingpage.netlify.app**

---


## 🚀 Features

- 👁️ Real-time face detection using webcam
- 😴 Drowsiness detection using Eye Aspect Ratio (EAR)
- 🥱 Yawn detection using Mouth Aspect Ratio (MAR)
- 😊 Alertness status (Focused, Tired, Sleepy)
- 👀 Blink counting
- 📊 Alertness score calculation
- 🎙️ Voice feedback for low alertness
- 📈 Live alertness analytics dashboard
- 🎥 Smart Break Mode with short video recommendations
- 🧩 Quick brain challenge game during breaks
- 📉 Alertness history graph

---

## 🛠️ Technology Stack

- Python
- Streamlit
- Streamlit WebRTC
- OpenCV
- MediaPipe
- NumPy
- Pandas
- Matplotlib
- pyttsx3 (Voice Feedback)

---

## ⚙️ How It Works

1. The user starts the webcam.
2. The system detects facial landmarks using MediaPipe Face Mesh.
3. Eye Aspect Ratio (EAR) is calculated to monitor eye closure.
4. Mouth Aspect Ratio (MAR) is calculated to detect yawning.
5. Blink count and sleep events are tracked.
6. An alertness score is generated from recent activity.
7. Voice feedback alerts the user if attention decreases.
8. If sustained sleepiness is detected, Break Mode is activated.
9. The user can watch a short video or play a quick game before resuming study.

---

This project is developed for educational and academic purposes.
