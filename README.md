# Surveillance Robot URDF Model

A 3-wheeled mobile surveillance robot model designed using the **URDF** (Unified Robot Description Format). This robot features a differential drive system with a caster wheel for stability and a raised camera mast for environmental monitoring.

## 🤖 Robot Features
*   **Chassis:** Rectangular blue base.
*   **Drive System:** Two rear white wheels with black rims (Continuous joints).
*   **Stability:** Front black caster wheel (Fixed joint).
*   **Perception:** A central gray mast topped with a white box and a black camera lens.

## 📁 File Structure
```text
surve_robot_pkg/
├── urdf/
│   └── surve_robot.urdf
├── meshes/           (هنا تضع ملفات الـ STL إذا استخدمتها لاحقاً)
├── launch/           (ملفات التشغيل التلقائي لـ RViz أو Gazebo)
├── README.md         (شرح المشروع)
└── .gitignore        (لتجاهل الملفات غير الضرورية)
```

تخدام الرمز البرمجي بحذر.

## 🛠️ How to View
To visualize this robot, you can use one of the following methods:
### 1. Online Visualizer (Fastest)
- Copy the content of surve_robot.urdf.
- Paste it into the URDF Online Visualizer.
### 2. ROS & RViz
- If you have ROS installed, you can view the model using the urdf_tutorial package:
```bash
roslaunch urdf_tutorial display.launch model:=urdf/surve_robot.urdf
```
يُرجى استخدام الرمز البرمجي بحذر.


## 🚀 Future Improvements
- Add Gazebo plugins for differential drive control.
- Add a Lidar sensor on top of the white box.
- Include Inertial properties for all links for physics simulation.
- Created by [Your Name] - Feel free to star ⭐ this repo if you find it usefu
