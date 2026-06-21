# ✨ AI Recognition Studio

A powerful, responsive, and completely browser-based artificial intelligence studio. This web application runs advanced machine learning workloads locally in your browser—meaning no data ever leaves your machine, no backend server is required, and deployment is completely free.

🚀 **Live Demo:** [Insert your GitHub Pages URL here]

---

## 🛠️ Key Features

* **📝 Optic Character Recognition (OCR):** Powered by `Tesseract.js`, extract raw text, count words, lines, and characters dynamically from uploaded images, documents, or screenshots.
* **🎯 Object Detection (MobileNet-SSD):** Powered by `TensorFlow.js` and the COCO-SSD model. Instantly scan images to locate, classify, and isolate multiple objects with automated canvas-rendered bounding boxes.
* **🎭 3D Visualization:** Seamlessly integrated with `Three.js` and `GSAP` to translate detected real-world objects into animated, floating 3D spatial models in real-time.
* **📜 Local History Log:** Uses browser `localStorage` to keep track of your text extractions and object identification history without needing a database.

---

## 🧰 Tech Stack

* **Frontend:** HTML5, CSS3 (Custom Glassmorphism gradients & responsive grids), Vanilla JavaScript (ES6+)
* **Machine Learning Core:** * [TensorFlow.js](https://www.tensorflow.org/js) (v4.10.0)
    * [COCO-SSD / MobileNet-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd) (v2.2.3)
    * [Tesseract.js](https://tesseract.projectnaptha.com/) (v5.0.4)
* **Graphics & Animation:** * [Three.js](https://threejs.org/) (r128)
    * [GSAP](https://greensock.com/gsap/) (v3.12.2)

---

## ⚡ Quick Start / Local Setup

Because this is a serverless application, you don't need to install any heavy npm packages or set up local environments.

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
   