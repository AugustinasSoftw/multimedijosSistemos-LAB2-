# Lab 2: Virtual Reality Application (A-Frame)

This repository contains a web-based Virtual Reality application built using the A-Frame framework, completing the requirements for Lab 2.

## 🔗 Repository Link
**GitHub Repository:** [https://github.com/AugustinasSoftw/multimedijosSistemos-LAB2-](https://github.com/AugustinasSoftw/multimedijosSistemos-LAB2-)

## 🚀 Features Implemented
To pass the lab requirements, the following features and updates were successfully implemented:

1. **Engine Update:** Updated A-Frame from version `0.6.0` to `1.0.4`. *(Note: Version 1.0.4 was specifically chosen as it is the most modern version that still supports the `THREE.Geometry` dependency required by the provided Point Cloud legacy plugin).*
2. **Model & Environment:** Removed the secondary sphere model to focus on a single point cloud model (`sculpt.ply`). Added a custom dark background and textured floor to create a "virtual museum" aesthetic that makes the point cloud stand out.
3. **Interactive 3D Control Panel:** Implemented a custom 3D Graphical User Interface (GUI) inside the VR world. Using the VR cursor/mouse, the user can look at and click buttons to trigger JavaScript functions that manipulate the model:
   - **Zoom In:** Increases the scale of the sculpture.
   - **Rotate Model:** Rotates the sculpture by 45 degrees.
   - **Move Up:** Shifts the sculpture upwards along the Y-axis.

## 🛠️ Testing Results
The VR application was successfully tested locally (using VS Code Live Server to bypass CORS restrictions for the `.ply` file) on the following browsers:
- **Google Chrome:** Version 122.0.6261.112 *(or enter your actual version)*
- **Mozilla Firefox:** Version 123.0.1 *(or enter your actual version)*

## 💻 How to Run
Due to browser security restrictions (CORS) regarding loading local 3D models, this application must be run on a local web server. 
1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Click **"Go Live"** in the bottom right corner to view the `index.html` file in your browser.

-Page: https://augustinassoftw.github.io/multimedijosSistemos-LAB2-/aframe/
