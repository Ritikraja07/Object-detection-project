# 🎯 Object Detection Final Year Project

**Repository:** [GitHub Link](https://github.com/Ritikraja07/Object-detection-project.git)  

---

## 🚀 Project Overview

This project is an image-based object detection web application built as part of a final year engineering project. It allows users to upload an image and automatically detects and labels various objects using a pre-trained deep learning model.

Object detection is a powerful computer vision technique widely used in autonomous vehicles, surveillance systems, and smart applications. This project demonstrates the integration of machine learning with a user-friendly web interface.

---

## 🧠 Key Features

- Object detection on uploaded images, with bounding boxes and labels  
- Supports multiple object types  
- User-friendly UI for uploading and processing images  
- Lightweight, fast, and optimized for web  

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript, Nextjs.
- **Model Integration:** TensorFlow.js (COCO-SSD or similar)  
- **Deployment:** Not currently deployed (run locally)  
- **Future/optional:** Webcam support using OpenCV.js/WebRTC is not currently implemented

---

## 🧭 How to Use

1. Run the app locally (see Run Locally below) and upload an image.

2. The app detects objects and shows results with bounding boxes and labels.

---

## 📂 Project Structure

```
Object-detection-project/
├── app/                  # Next.js app pages and layout
├── components/           # UI components
├── public/               # Static files
├── utils/                # Utility helpers
├── package.json
└── README.md
```

---

## 💻 Run Locally

```bash
git clone https://github.com/Ritikraja07/Object-detection-project.git
cd Object-detection-project
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📚 Model Details

- **Model Used:** COCO-SSD (Common Objects in Context)
- **Framework:** TensorFlow.js
- **Classes Detected:** person, car, dog, cat, chair, bottle, and more
- **Real-time performance:** optimized for browser inference

---

## 🔮 Future Enhancements

- Live webcam object detection  
- Support for batch image uploads  
- Save annotated image feature  
- Improved UI/UX and responsive design  
- Option to switch models (YOLO, MobileNet)

---

## 🙌 Credits

- TensorFlow.js COCO-SSD Model: https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd  
- Open-source tools and documentation  
- Project guide and faculty mentors

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 🧑‍🎓 Developed By

**Ritik Raja**  
B.Tech CSE' 2025 
Bengal College of Engineering and Technology  
GitHub: [@Ritikraja07](https://github.com/Ritikraja07)
