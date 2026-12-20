# Real-Time Face Detection Using OpenCV

## Project Overview
This project implements a real-time face detection system using Python and OpenCV.

It uses the Haar Cascade Classifier to detect human faces from live webcam video and highlights detected faces using rectangular bounding boxes.

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifier
- Jupyter Notebook

## Key Features
- Real-time face detection using a webcam.
- Face detection using Haar Cascade.
- Grayscale image conversion.
- Face highlighting using rectangular bounding boxes.
- Live video processing.

## Project Workflow
1. Import OpenCV.
2. Load the Haar Cascade face detection model.
3. Initialize the webcam.
4. Capture video frames.
5. Flip the video frame.
6. Convert frames from BGR to grayscale.
7. Detect faces using detectMultiScale().
8. Draw rectangles around detected faces.
9. Display the processed video.

## How to Run

Install OpenCV:

```bash
pip install opencv-python
```

Download the Haar Cascade XML file and place it in the project directory.

Run the Python script:

```bash
python face_detection.py
```

Press `q` to exit the webcam window.

## Learning Outcomes
- Understanding Computer Vision.
- Working with OpenCV.
- Understanding Haar Cascade Classifiers.
- Real-time video processing.
- Face detection using image processing techniques.

## Future Improvements
- Implement face recognition.
- Improve detection under different lighting conditions.
- Explore deep learning-based face detection.
- Add face counting functionality.
