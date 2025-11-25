
# **Security Camera System

## **Overview**

This project is a **Security Camera / Surveillance System** built using Python and Computer Vision. It can detect motion, record video, capture snapshots, and monitor live camera feeds.
The goal is to provide a simple and effective home/office security solution using your laptop webcam or an external camera.

It is ideal for learning **OpenCV**, computer vision, motion detection algorithms, and real-time video processing.

---

## **Key Features**

* Live camera feed (webcam or external USB camera)
* Motion detection using frame differencing
* Automatic recording when movement is detected
* Capture images automatically
* Timestamp on recordings
* Adjustable sensitivity
* Save video to local storage
* User-friendly and beginner-friendly Python code

---

# **Tech Stack**

* **Python**
* **OpenCV (cv2)**
* **NumPy**
* **OS & datetime libraries**
* Optional: Tkinter GUI

---

# **How to Open & Run the Project on Your Laptop**

## **1. Download the Project**

* Go to your GitHub repo
* Click **Code** → **Download ZIP**

## **2. Unzip the Folder**

* Right-click → **Extract All** (Windows)
* Or double-click the ZIP (Mac)

## **3. Install Required Libraries**

Open Terminal (Mac) or CMD (Windows):

```
pip install opencv-python numpy
```

Optional for GUI version:

```
pip install pillow
```

## **4. Open the Project Folder**

You will see files like:

* `security_camera.py`
* `motion_detector.py`
* `requirements.txt`
* `videos/` folder (for saved clips)
* `images/` folder (for captured frames)

---

## **5. Run the Code**

### **Option A — Simple Security Camera**

```
python security_camera.py
```

### **Option B — Motion Detector**

```
python motion_detector.py
```

---

# **6. How the Program Works**

After launching:

* Your webcam opens
* When motion is detected →

  * The system **records video**
  * Saves it in the `/videos` folder
  * Or captures images into `/images`
* Press **q** on your keyboard to close the camera window

---

# **7. Outputs**

You will see:

* Live camera window
* Printed logs like

  * “Motion detected!”
  * “Recording started…”
* Saved video files with timestamps
* Saved images showing detected frames

---

# **8. Possible Future Improvements**

* Facial recognition
* Intruder alert system
* SMS/email notifications
* Cloud storage upload
* Multiple camera support
* Night vision enhancement
* Person/animal detection (AI models)
