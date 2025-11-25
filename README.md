# Progressive Video Generation from Dual Images

## 📌 Overview

**Progressive Video Generation from Dual Images** is an adaptive multimodal pipeline that intelligently stitches two input images—regardless of their overlap—and transforms them into a seamless panoramic scene followed by a cinematic horizontal panning video. The system blends classical computer vision with modern generative AI, enabling smooth, realistic transitions even when the images have limited or no spatial alignment.

This project demonstrates a complete hybrid workflow combining **feature matching**, **caption-guided diffusion inpainting**, and **automated video synthesis**.

---

## 🚀 Key Features

### **1. Adaptive Image Stitching**

* Detects image overlap with **SIFT feature extraction** + **BFMatcher**.
* Automatically switches between:

  * **Homography-based stitching** for overlapping images.
  * **Gap-based stitching** for non-overlapping images.
* Avoids distorted alignments by falling back to AI inpainting.

### **2. Generative Inpainting for Seamless Panoramas**

* Black gap regions filled using **Stable Diffusion** or **Kandinsky 2.2**.
* Uses **VisionEncoderDecoder (ViT-GPT2)** to generate scene-aware captions that guide the diffusion model.
* Produces photorealistic, contextually consistent transitions.

### **3. Cinematic Video Generation**

* Creates a panoramic slide-through video with:

  * Fixed-size 1024×1024 window
  * Smooth horizontal scrolling
  * 24 FPS output
* Uses `cv2.VideoWriter` for MP4 compilation.

---

## 🧠 System Architecture

### Computer Vision Layer

* **OpenCV** for preprocessing, SIFT keypoint extraction, homography estimation, gap creation.
* **NumPy** for matrix operations.

### Captioning Layer

* **ViT-GPT2 Image Captioner** for contextual prompts.

### Generative AI Layer

* **Stable Diffusion / Kandinsky Inpainting**
* **Diffusers Library** for model execution

### Video Rendering Layer

* **OpenCV VideoWriter** for frame-wise panning video creation

---

## 📂 Project Workflow

### **1. Image Preprocessing**

* Images resized to a uniform height
* Orientation auto-detected

### **2. Overlap Detection**

* Extract SIFT features
* Match descriptors
* If enough matches → compute Homography → stitch
* Else → insert black gap mask

### **3. Caption Generation**

* Feed one image into ViT-GPT2
* Generate prompt to enhance diffusion results

### **4. Inpainting**

* Use mask + stitched image + prompt
* Diffusion model fills missing region seamlessly

### **5. Video Generation**

* Slide a fixed-size window across panorama
* Save frames as an MP4 video

---

## 🧪 Testing Highlights

* Stitching module tested for overlapping/non-overlapping pairs
* Caption generator tested for different image categories
* Inpainting validated for mask size and model consistency
* Video pipeline tested for jitter-free motion

---

## 🛠️ Tech Stack

**Languages:** Python
**CV:** OpenCV, NumPy
**AI/GenAI:** Diffusers, Stable Diffusion, Kandinsky 2.2, ViT-GPT2
**Video:** cv2.VideoWriter
**Utilities:** PIL, Torch

---

## 📈 Key Achievements

* Fully automated pipeline with no manual alignment required
* High-quality stitched outputs even on non-overlapping images
* Realistic, context-aware panorama generation using guided inpainting
* Smooth cinematic video generation from static images

---

## 📄 Future Enhancements

* Multi-image support (beyond two-image pipeline)
* 3D parallax-based video generation
* Improved overlap detection using SuperPoint or LoFTR
* Real-time preview interface via Streamlit

---

## 📜 License

This project is for academic and research purposes.
