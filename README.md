# AI Personal Trainer 🏋️‍♂️

An AI-powered personal trainer application built with Python, OpenCV, and MediaPipe. This project uses computer vision to detect human body landmarks, calculate joint angles, and automatically count exercise repetitions such as push-ups and squats.

## 🚀 Features
* **Real-time Pose Detection:** Utilizes MediaPipe's Pose solution to track 33 body landmarks accurately.
* **Dynamic Angle Calculation:** Computes the angles between specific body joints using trigonometric logic.
* **Smart Repetition Counter:** Tracks the direction of the movement (down/up) and counts a full repetition only when the exercise form is completed within the specified angle ranges.

## 🛠️ Prerequisites

Before running the project, make sure you have the following libraries installed:
```bash
pip install opencv-python mediapipe numpy
```

## ⚙️ Configuration & Usage

The repository contains two sample videos: `video1.mp4` and `video2.mp4`. The script can be easily configured to track different exercises by modifying the target video file, the landmark points, and the expected angle ranges in `pesonal_trainer_by_yaqe.py`.

### 1. Counting Push-ups (`video1.mp4`)
To count push-ups, the arm joints (Shoulder, Elbow, Wrist) are tracked.
* **Video source:** `cap = cv2.VideoCapture("video1.mp4")`
* **Landmarks:** `11, 13, 15`
* **Angle Range:** `185 to 245`

```python
# Push-up configuration
angle = findAngle(img, 11, 13, 15, lmList)
per = np.interp(angle, (185, 245), (0, 100))
```

### 2. Counting Squats / Leg Exercises (`video2.mp4`)
To count leg movements, the leg joints (Hip, Knee, Ankle) are tracked. *(Default configuration)*
* **Video source:** `cap = cv2.VideoCapture("video2.mp4")`
* **Landmarks:** `23, 25, 27`
* **Angle Range:** `65 to 145`

```python
# Squat / Leg movement configuration
angle = findAngle(img, 23, 25, 27, lmList)
per = np.interp(angle, (65, 145), (0, 100))
```

## ▶️ Running the Script
Simply execute the Python script after setting your desired configuration:
```bash
python pesonal_trainer_by_yaqe.py
```

## 👨‍💻 Author
Developed by **Yakup Aydın (YAQE)**
