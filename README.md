# 3D Segmentation
Combine Depth Maps, 3D Reconstruction, Image Segmentation &amp; Visual Fusion to create a segmented 3D point cloud
![](outputs/header_image.png)

## Overview

Raw 3D point clouds capture where objects are in space, but they lack semantic context—to an unlabeled point cloud, a pedestrian, a vehicle, and a wall are indistinguishable clusters of coordinates. Conversely, 2D object detectors identify *what* is in a scene but lack metric 3D depth.

**3D Segmentation** is an end-to-end computer vision pipeline that fuses monocular depth estimation, stereo metric calibration, and 2D instance segmentation into a unified, color-coded 3D point cloud. Designed for LiDAR-free platforms (such as lightweight drones, mobile robots, and camera-centric ADAS setups), it reconstructs metric 3D environments with object-level awareness.

---

## Pipeline Architecture

The pipeline processes rectified stereo image pairs through four sequential stages:

1. **Relative Depth Estimation (`Depth Anything V2`)**  
   Predicts dense, high-resolution relative depth maps from the left 2D RGB camera frame.
2. **Metric Scale Calibration (`StereoSGBM`)**  
   Computes a stereo disparity map between the left and right camera frames and applies stereo triangulation ($Z = \frac{f \cdot B}{d}$) to scale relative depth predictions into real-world meters.
3. **3D Back-Projection**  
   Projects each 2D pixel $(u, v)$ into 3D camera coordinates $(X, Y, Z)$ using camera intrinsic parameters to generate a dense spatial point cloud.
4. **2D-to-3D Semantic Projection (`YOLO26s-seg`)**  
   Generates pixel-accurate 2D segmentation masks for target classes (e.g., cars, cyclists, pedestrians) and projects those semantic labels onto the 3D point cloud using a **60/40 color-to-RGB texture blend** to preserve visual detail alongside class identity.

---

## Tech Stack & Dataset

* **Depth Estimation:** Depth Anything V2
* **Stereo Disparity:** OpenCV `StereoSGBM` (Semi-Global Block Matching)
* **2D Instance Segmentation:** YOLO26s-seg
* **3D Processing & Visualization:** Open3D / NumPy
* **Benchmark Dataset:** [KITTI Vision Benchmark Suite](https://cvlibs.net) (Stereo & Object Detection)
