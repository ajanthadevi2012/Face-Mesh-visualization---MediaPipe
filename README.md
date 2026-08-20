# 😀 Face Mesh using MediaPipe and OpenCV

A real-time face mesh detection application built using **Python, OpenCV, and MediaPipe**.

This project captures video from a webcam, detects up to two faces, generates detailed facial landmarks using MediaPipe Face Mesh, displays the face mesh in real time, shows the GitHub source link in the top-right corner, and records the processed output as a video.

---

## 🚀 Features

- 🎥 Real-time webcam input
- 😀 Detects up to two faces
- 🔵 Detects detailed facial landmarks
- 🕸️ Creates a face mesh visualization
- 👁️ Supports refined facial landmarks
- 🪞 Provides a mirror-view webcam display
- 🔗 Displays the GitHub source link in the top-right corner
- 🎬 Records the processed output
- 💾 Saves the output video in the current project folder
- ⌨️ Press `Q` to stop the application

---

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/ajanthadevi2012
```

Move to the project folder:

```bash
cd YOUR_PROJECT_FOLDER
```

Install the required libraries:

```bash
pip install opencv-python mediapipe
```

Run the program:

```bash
python face_mesh.py
```

---

## 📥 Input

The application uses the system webcam as the input source:

```python
cap = cv2.VideoCapture(0)
```

The webcam continuously captures frames and sends them to MediaPipe Face Mesh for facial landmark detection.

---

## ⚙️ Processing Workflow

The application performs the following steps:

1. Capture a frame from the webcam.
2. Flip the frame horizontally to create a mirror view.
3. Convert the frame from **BGR to RGB**.
4. Process the frame using **MediaPipe Face Mesh**.
5. Detect up to two faces.
6. Extract detailed facial landmarks.
7. Generate the face mesh connections.
8. Draw the face mesh on the detected face.
9. Display the GitHub source link in the top-right corner.
10. Display the processed video in real time.
11. Save the processed frames as an MP4 video.

---

## 😀 Face Mesh Detection

The project uses MediaPipe Face Mesh with refined landmarks enabled:

```python
face = face_api.FaceMesh(
    static_image_mode=False,
    max_num_faces=2,
    refine_landmarks=True,
    min_detection_confidence=0.6,
    min_tracking_confidence=0.6
)
```

The face mesh creates a detailed representation of facial features and their connections.

The visualization includes landmarks around areas such as:

- Face contour
- Eyes
- Eyebrows
- Nose
- Mouth
- Lips
- Other facial regions

---

## 📤 Output

The application displays a real-time output window containing:

- Webcam video
- Detected face mesh
- Facial landmark connections
- GitHub source link

The processed output is automatically saved as:

```text
face_mesh_output.mp4
```

The output video is stored in the **current project folder**.

---

## ⌨️ Controls

| Key | Action |
|---|---|
| `Q` | Stop the webcam and save the output video |

---

## 📁 Project Structure

```text
Face-Mesh/
│
├── face_mesh.py
├── README.md
└── face_mesh_output.mp4
```

---

## 🔗 GitHub Source

The GitHub link displayed in the top-right corner of the live output and recorded video is:

```python
github_link = "https://github.com/ajanthadevi2012"
```

GitHub Profile:

https://github.com/ajanthadevi2012

---

## 🛠️ Technologies Used

- Python
- OpenCV
- MediaPipe

---

## 👩‍💻 Author

**Dr. Ajantha Devi**

📧 Email: ap3solutionsresearch@gmail.com

🔗 GitHub: https://github.com/ajanthadevi2012

🔗 LinkedIn: https://in.linkedin.com/ajantha-devi-vairamani-a253a8217/

▶️ YouTube: https://www.youtube.com/@DemystifywithAjay

---

⭐ If you find this project useful, consider giving the repository a **star**!

Happy Learning! 🚀
