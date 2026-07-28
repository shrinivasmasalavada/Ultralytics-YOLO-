# Ultralytics-YOLO-
Object Detection Human Detection Real-time AI Vision





Ultralytics
Ultralytics is an artificial intelligence company focused on computer vision software and tools. It is best known for developing and maintaining the Ultralytics YOLO family of real-time vision models and providing an end-to-end platform for dataset management, model training, and deployment used by developers, researchers, and enterprises worldwide. 

Core products
Ultralytics combines open-source software with commercial tooling to simplify the computer vision workflow. Its ecosystem includes the Ultralytics Python package, cloud-based training and deployment tools, model export capabilities, and documentation covering the full lifecycle from data annotation to production deployment. The platform supports applications such as object detection, instance segmentation, pose estimation, image classification, tracking, depth estimation, and related vision tasks. 

What makes it notable
The company is widely recognized for making modern YOLO models accessible through an easy-to-use PyTorch-based framework. Its open-source repositories are extensively used in academia and industry, helping accelerate projects in robotics, manufacturing, autonomous systems, healthcare, retail, agriculture, and security by providing pretrained models, straightforward APIs, and broad deployment options. 

Platform and ecosystem
Ultralytics aims to reduce the complexity of building vision AI systems by integrating data preparation, cloud GPU training, experiment management, and deployment into a unified workflow. Models can be exported for a variety of hardware and inference runtimes, making the platform suitable for both edge devices and cloud deployments. 
  If you're using Ultralytics YOLO, the best choice depends on your priorities and hardware. In general:

YOLO11 is the recommended default for most new projects. Compared with YOLOv8, it improves accuracy while using fewer parameters and supports the full range of Ultralytics vision tasks (object detection, segmentation, classification, pose estimation, and oriented bounding boxes). 

YOLO11n (Nano) is ideal for edge devices, Raspberry Pi, Jetson, and mobile deployments where speed and memory matter most.

YOLO11s (Small) offers a good balance of speed and accuracy for many real-time applications.

YOLO11m/L/X (Medium/Large/Extra Large) are better when accuracy is the top priority and you have a more powerful GPU.

If you already have a production system built around YOLOv8, there's no urgent need to migrate unless you want the improved efficiency and accuracy that YOLO11 provides. 

Is Ultralytics free for commercial use?

Yes, but it depends on how you use it.

Ultralytics offers its YOLO software under a dual-licensing model:

AGPL-3.0 (free): You can use Ultralytics for commercial purposes if you fully comply with the AGPL-3.0 license, which generally means that if your application is a derivative work or you make it available over a network in ways covered by the license, you must make the corresponding source code available under the AGPL. 

Enterprise License (paid): If you want to use Ultralytics YOLO in a proprietary, closed-source commercial product without AGPL obligations, Ultralytics requires you to purchase an Enterprise License. 

So the short answer is:

Yes, commercial use is possible under the free AGPL license if you comply with its terms.

No, if you want to keep your commercial application closed source, you'll generally need an Enterprise License from Ultralytics. 
