# Image Colorization Flask App

A Flask-based web application that converts grayscale images into color using a pretrained deep learning model (Zhang et al., 2016).

---

## Features

* Upload grayscale images through a web interface
* Automatic colorization using a pretrained CNN model
* Interactive slider for real-time comparison between original and colorized images
* Download colorized outputs
* User authentication and image history using SQLite

---

## Tech Stack

* **Backend:** Flask (Python)
* **Machine Learning:** OpenCV DNN (pretrained CNN)
* **Frontend:** HTML, Bootstrap, Custom CSS, JavaScript
* **Database:** SQLite
* **Tools:** NumPy, OpenCV

---

## Demo

<img width="1178" height="812" alt="image" src="https://github.com/user-attachments/assets/5daabfc6-d4a2-4f1b-80e0-7e146f865943" />


---

## How It Works

1. Image is uploaded via the web interface
2. Converted to LAB color space
3. Pretrained CNN predicts color components
4. Output is reconstructed into a color image
5. Result is displayed alongside the original

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/niranjana-io/image-colorization-flask-app.git
cd image-colorization-flask-app
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the app

```bash
python app.py
```

### 4. Open in browser

```
http://127.0.0.1:5000/
```

---

## Model Files

This project uses a pretrained colorization model.

If not included, download from:
https://github.com/richzhang/colorization/tree/caffe

Place the following files inside the `models/` directory:

* `colorization_release_v2.caffemodel`
* `colorization_deploy_v2.prototxt`
* `pts_in_hull.npy`

---

## 🗄️ Database

The SQLite database (`users.db`) is automatically created when the app runs for the first time.

---

## Highlights

- End-to-end ML pipeline integrated into a web application  
- Interactive UI with real-time image comparison slider  
- User authentication and image history management

---

## Author

Niranjana Balachandran
