# Facial-Landmark-Detection-using-Deep-Learning
Deep learning-based facial landmark detection using PyTorch — predicts facial keypoints with CNN and ResNet architectures, supports heatmap-based learning, NME evaluation, and visualization in Colab or local environments


---

## 🚀 Features Implemented

✅ Preprocessing & dataset pipeline using `torchvision.transforms`  
✅ CNN-based model for facial landmark prediction  
✅ Training & validation loops with performance tracking  
✅ Visualization of predicted landmarks on images  
✅ Metric evaluation using **Normalized Mean Error (NME)** & **CED curves**  
✅ Data augmentation (rotation, flipping, random cutout)  
✅ Export to **ONNX** for deployment  
✅ (Optional) Real-time webcam demo using OpenCV / Gradio  

---

## 🧩 Model Architecture

You can experiment with:
- **Baseline CNN** (coordinate regression)
- **ResNet backbone**
- **Heatmap-based landmark head** for better spatial accuracy  
- Optional **multi-task head** (expression classification)

---

## 🧰 Tech Stack

| Component | Technology |
|------------|-------------|
| Language | Python 3 |
| Deep Learning Framework | PyTorch |
| Visualization | Matplotlib, OpenCV |
| Data Augmentation | Torchvision, PIL |
| Deployment | Gradio / ONNX |

---

## 📦 Installation

Clone the repository and install dependencies:

bash
git clone https://github.com/<your-username>/Facial-Landmarks-Detection.git
cd Facial-Landmarks-Detection
pip install -r requirements.txt

🖼️ Results & Visualizations
Example predictions:
Green dots represent predicted landmarks.
Visual heatmaps can be generated for each landmark.

Evaluation Metrics

The model is evaluated using:
NME (Normalized Mean Error)
CED (Cumulative Error Distribution)
These help compare model performance across datasets
