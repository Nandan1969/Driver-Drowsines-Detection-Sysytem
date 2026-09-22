# Driver-Drowsines-Detection-Sysytem
![Python](https://img.shields.io/badge/Python-3.9+-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-brightgreen)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

This project is a Drowsiness Detection Dashboard that uses computer vision and AI to monitor a driver’s alertness in real time. It employs OpenCV and MediaPipe Face Mesh to analyze eye and mouth movements, calculating EAR (Eye Aspect Ratio) and MAR (Mouth Aspect Ratio) to detect signs of sleepiness or yawning.

---

## 🚀 Features
- 🖥 **Tkinter GUI** with Start/Stop controls  
- 🎥 **Live webcam feed** with facial landmark tracking  
- 👁️ **EAR (Eye Aspect Ratio)** & 👄 **MAR (Mouth Aspect Ratio)** detection via MediaPipe  
- 🚨 **Sleepiness meter** & **red alert banner**  
- 🔊 **Voice alerts** using `pyttsx3`  
- 🎵 Optional **WAV alarm sound** via `pygame`  
- 📊 Embedded **Matplotlib dashboard** for EAR & MAR trends  
- 📝 **CSV event logging** (alerts, yawns, drowsiness events) 

---

## 🛠 Tech Stack
- **Python 3.9+**  
- GUI: `Tkinter`  
- CV & ML: `OpenCV`, `MediaPipe`  
- Alerts: `pyttsx3`, `pygame`  
- Data Visualization: `Matplotlib`

---

## 🚀 Quick Start
```bash
# Clone the repository
git clone https://github.com/yourusername/driver-drowsiness-detection.git
cd Driver-Drowsines-Detection-Sysytem>

# Install dependencies
pip install -r requirements.txt

# Run the app
python drowsiness_dashboard_gui.py
