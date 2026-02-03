# **SWIFT (Spatial WebXR Interactive Font Tool)**

**Version:** 0.4 (2026-02-03)

**Live Demo:** <https://pedamado.github.io/swift> | <https://typedesign.fba.up.pt/swift>

<img width="1501" height="704" alt="Screenshot 2026-02-03 at 03 12 00" src="https://github.com/user-attachments/assets/ffd14cd8-e320-4763-b785-905520c1b43c" />

## **📖 Concept & Context**

**SWIFT** is a research prototype developed to explore the potential of **Variable Typography** within **Extended Reality (XR)** environments.

The core motivation for this project stems from the scarcity of graphic solutions adapted for individuals with **Locked-in Syndrome (LIS)**. Communication for users with partial or total motor and visual restrictions is often severely limited. While XR (Virtual and Augmented Reality) holds high potential for inclusive practices, the field of typographic accessibility in this context is still emerging.

This investigation aims to expand communicational possibilities by developing a variable typography specifically designed for 3D interfaces. The project explores the **personalization of typographic axes** (such as weight, width, and optical size) to optimize visual comfort and interaction, allowing users to adjust the interface to their specific individual needs.

### **Validation & Impact**

Based on **User-Centered Design (UCD)** principles, initial validation with participants demonstrated that typography designed for three-dimensional planes transcends aesthetic function. Personalized type significantly improved the communicational experience, promoting comfort, efficacy, and social/emotional reconnection.

## **🔬 Research & Funding**

This tool was developed by **Pedro Amado**, **Ana Sofia Coelho**, and **Eliana Penedos-Santiago** for Ana Sofia's MDGPE master's research project.

It is situated within the scope of the:

  * **SiX FCT Funded Research Project:** <https://six.fba.up.pt/about.html>
  * **Ligatures Special Interest Group (i2ADS):** <https://ligatures.fba.up.pt/sig/ligatures/>

**Project 2022.08322.PTDC funded by national funds through the FCT – Fundação para a Ciência e a Tecnologia, I.P. DOI 10.54499/2022.08322.PTDC.**

This project represents a crossover between scientific research in inclusive design and the exploration of different materialities of letterforms and communication.

## **✨ Features (v0.4)**

### **Core Architecture**

  * **Hybrid Tech Stack:** Built with HTML5, Tailwind CSS, and A-Frame (WebXR).
  * **Variable Font Engine:** Uses opentype.js to parse font files in real-time and generate UI sliders for every detected axis (e.g., wght, wdth, opsz).
  * **High-Fidelity Rendering:** Uses an SVG-to-Canvas pipeline to ensure font-variation-settings are rendered sharply in the 3D texture.

### **Interactive Typography**

  * **Dynamic Sliders:** Control font variation axes in real-time.
  * **Custom Font Injection:** **Drag & Drop** any .ttf or .woff2 variable font file onto the window to instantly load and parse it.
  * **Proximity Linking:** \* Select one or more axes (via checkboxes) to link them to the user's physical distance.
      * **Logic:** As the user moves **away** (4m), the font morphs to its Maximum value (e.g., Bolder). As the user moves **closer** (0.5m), it morphs to its Minimum value (e.g., Thinner).

### **Device Modes & Controls**

The application features a responsive UI with three distinct viewing modes:

1.  **Desktop Mode:**
      * **Navigation:** WASD keys to move; Mouse drag to look.
      * **UI:** Full overlay control.
2.  **Mobile Mode (Cardboard):**
      * **Visualization:** Stereoscopic split-screen for Google Cardboard viewers.
      * **Tracking:** Uses Device Orientation (Gyroscope) for head tracking (3DoF).
3.  **Headset Mode:**
      * Standard WebXR immersive entry point.

### **🎮 External Controller Support (New in v0.4)**

Users can connect external **Bluetooth Gamepads** (such as **Nintendo JoyCons**, Xbox Controllers, or generic Android gamepads) to control movement in Mobile/VR mode.

  * **Plug & Play:** Automatically detects connected gamepads.
  * **Locomotion:** Use the analog sticks to move the camera rig through the 3D space, allowing users to test the "Proximity Linking" feature even without physical room-scale tracking.

## **🛠 Requirements**

  * **Browser:** A modern WebXR-capable browser (Google Chrome or Edge recommended).
  * **Mobile Usage:** Android or iOS device with accelerometer/gyroscope sensors enabled.
  * **Optional Hardware:** \* Google Cardboard (or similar mobile VR viewer).
      * Bluetooth Gamepad (JoyCon, Xbox, etc.) for locomotion.

## **🚀 Roadmap**

The development of SWIFT is iterative.

  * **Version 0.4 (Current):** Focused on Mobile Prototyping and accessible VR via Cardboard.
  * **Version 0.5 (Upcoming):** \* Targeting high-end standalone headsets, specifically the **HTC Vive Focus**.
      * Implementation of **6DoF tracking** (Room-scale walking).
  * **Future Goals (Natural Controls):** \* Integration of **Eye Tracking** technology.
      * The aim is to reduce physical demand for LIS users, allowing typographic control and navigation using only gaze interaction, moving away from invasive or physically demanding controllers.

*Developed at the Faculty of Fine Arts, University of Porto.* *Built using Gemini 3 Pro.*
