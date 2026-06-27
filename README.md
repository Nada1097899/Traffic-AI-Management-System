# Traffic-AI-Management-System
Real-time traffic management system utilizing computer vision (YOLOv8) and semantic AI reasoning to detect vehicles, prioritize emergency responders, and manage accidents.
# AI-Powered Intelligent Traffic Management System (AITMS)

An intelligent traffic management solution designed to optimize vehicle flow at intersections using advanced computer vision and AI reasoning. The system dynamically adjusts traffic light sequences based on real-time traffic density, emergency vehicle prioritization, and accident detection.

##  Features
* **Real-Time Vehicle Detection:** Utilizes YOLOv8 for accurate, high-speed vehicle detection and classification[cite: 16].
* **Multi-Object Tracking:** Implements BoT-SORT to maintain continuous vehicle trajectories and traffic flow analysis[cite: 16].
* **Intelligent Decision Engine:** Employs hierarchical logic to prioritize emergency vehicles and accident response over general traffic congestion[cite: 16].
* **AI Semantic Reasoning:** Integrates Qwen3:14B via Ollama to provide semantic context and intelligent conflict resolution for traffic signals[cite: 16].
* **Operator Console:** A professional desktop GUI built with PySide6 for real-time monitoring, log analysis, and system visualization[cite: 16].

##  Technical Stack
* **Language:** Python 3.8+
* **Vision & ML:** YOLOv8, PyTorch, OpenCV
* **Tracking:** BoT-SORT
* **AI Reasoning:** Qwen3:14B, Ollama
* **GUI:** PySide6
* **Data Processing:** NumPy, Pandas

##  Project Structure
* `src/`: Core logic and AI pipeline processing scripts.
* `assets/`: Pre-trained YOLO weights and configuration files.
* `gui/`: Desktop application interface implementation.
* `pass1/`: Vehicle detection and trajectory extraction modules.
* `pass2/`: Traffic zone definition and route classification logic.
* `pass3/`: Traffic signal simulation and timing generation.
* `pass4/`: Accident monitoring and conflict-aware safety analysis.

## How it works
The system follows a multi-pass AI pipeline:
1. **Pass 1:** Vehicle detection and trajectory discovery[cite: 16].
2. **Pass 2:** Route classification based on predefined traffic intersection zones[cite: 16].
3. **Pass 3:** Dynamic signal simulation informed by congestion metrics[cite: 16].
4. **Pass 4:** Real-time accident monitoring and emergency override[cite: 16].

## 📈 Performance
* The system achieves high mAP accuracy for vehicle detection and maintains stable real-time tracking using BoT-SORT, making it suitable for edge-device deployment[cite: 16].

---
*Built with passion by Nada Ashraf Ibrahim Hafez* 🎓
