# 🧠 REMORA
### An AI-Powered Memory Companion for People Living with Dementia

<p align="center">
  <strong>Helping people reconnect with their memories, recognize familiar faces, and navigate everyday life with confidence.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Completed-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen?style=for-the-badge&logo=android" />
  <img src="https://img.shields.io/badge/Frontend-Flutter-blue?style=for-the-badge&logo=flutter" />
  <img src="https://img.shields.io/badge/AI-Computer%20Vision-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Privacy-Federated%20Learning-orange?style=for-the-badge" />
</p>

---

## 🌟 Overview

Imagine forgetting someone's name, struggling to recognize a familiar face, or losing track of what you were doing.

For individuals living with dementia, these moments can become everyday challenges.

**REMORA** is an AI-powered memory assistance application designed to support individuals living with dementia through intelligent facial recognition, voice interaction, object detection, and contextual memory assistance.

Combining mobile technology, artificial intelligence, and privacy-preserving machine learning, REMORA aims to make everyday interactions more accessible, meaningful, and reassuring.

The application also provides caregiver-oriented functionality to support individuals and their families.

**Our philosophy: Technology should help people reconnect with their memories, not replace human connections.**

## ✨ Key Features

### 👤 Intelligent Face Recognition
- Recognizes familiar individuals using FaceNet-based facial embeddings.
- Helps users identify people in their surroundings.
- Connects facial recognition with personalized memory information.

### 🎙️ Voice-Based Interaction
- Uses OpenAI Whisper Tiny for speech recognition.
- Converts spoken input into text.
- Enables more natural and accessible user interaction.

### 👁️ Real-Time Object Detection
- Integrates YOLOv5 for object detection.
- Identifies objects in the user's surroundings.
- Provides additional visual context to support daily activities.

### 🧠 Contextual Memory Assistance
- Combines information from different AI components.
- Provides context-aware assistance.
- Helps users reconnect with familiar people and everyday activities.

### 🤝 Caregiver Support
- Provides caregiver-oriented functionality.
- Supports monitoring and assistance workflows.
- Helps caregivers stay connected with the user's needs.

### 🔒 Privacy-Preserving Federated Learning
- Implements Federated Learning to support decentralized model training.
- Uses Federated Averaging (FedAvg) for model aggregation.
- Reduces the need to centralize raw user training data.

## 🧠 AI & Machine Learning Architecture

REMORA integrates multiple AI technologies, each responsible for a specific capability.

| Technology | Implementation |
|---|---|
| FaceNet | Facial feature extraction and face embeddings |
| Whisper Tiny | Speech recognition and transcription |
| YOLOv5 | Object detection |
| Federated Learning | Decentralized model training |
| FedAvg | Federated model aggregation |
| PyTorch | Deep learning framework |
| OpenCV | Image and video processing |

### How the AI Pipeline Works

1. **Visual Input:** The application captures visual information through the device camera.
2. **Face Recognition:** FaceNet generates facial embeddings to identify familiar individuals.
3. **Object Detection:** YOLOv5 detects relevant objects in the surroundings.
4. **Voice Processing:** Whisper Tiny converts spoken input into text.
5. **Contextual Assistance:** The application uses the available information to provide relevant memory assistance.
6. **Privacy-Preserving Learning:** Federated Learning and FedAvg enable decentralized model updates.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["👤 User"] --> B["📱 REMORA Mobile Application"]
    C["🤝 Caregiver"] --> B

    B --> D["Flutter Application Layer"]

    D --> E["AI Processing Layer"]

    E --> F["FaceNet"]
    E --> G["Whisper Tiny"]
    E --> H["YOLOv5"]

    F --> I["Contextual Memory Assistance"]
    G --> I
    H --> I

    I --> J["Personalized Assistance"]

    J --> B

    E --> K["Federated Learning"]
    K --> L["FedAvg Aggregation"]
    L --> K
```

## 🔐 Privacy by Design

Personal memories, facial information, voice recordings, and daily activities are highly sensitive.

REMORA incorporates privacy-conscious AI design through:

- Federated Learning for decentralized model training.
- FedAvg for aggregating model updates.
- Reduced dependence on centralized raw training data.
- Consideration of user privacy throughout the application architecture.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Mobile Development | Flutter, Dart |
| Artificial Intelligence | Python, PyTorch |
| Face Recognition | FaceNet |
| Speech Recognition | Whisper Tiny |
| Object Detection | YOLOv5 |
| Image Processing | OpenCV |
| Machine Learning | Federated Learning, FedAvg |
| Platform | Android |

## 📂 Project Structure

```text
REMORA/
│
└── memory_assistant/
    │
    ├── android/
    ├── lib/
    │   ├── main.dart
    │   ├── screens/
    │   ├── widgets/
    │   ├── services/
    │   └── models/
    │
    ├── assets/
    ├── test/
    ├── pubspec.yaml
    └── README.md
```

*The directory overview is illustrative; refer to the repository for the complete implementation.*

## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio or VS Code
- Android device or emulator

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/saksham-singhpawar/remora.git
```

**2. Navigate to the application directory**

```bash
cd remora/memory_assistant
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Run the application**

```bash
flutter run
```

### Verify Flutter Installation

```bash
flutter doctor
```

## 🎯 Project Goals

REMORA focuses on three important goals:

- **Independence:** Help individuals perform everyday activities with greater confidence.
- **Connection:** Make recognizing familiar people and recalling important information easier.
- **Privacy:** Build intelligent assistance while prioritizing responsible handling of personal information.

## 🚀 Future Vision

REMORA demonstrates how artificial intelligence can be used to build meaningful assistive technology.

Its broader vision is to make memory assistance more accessible, personalized, and privacy-conscious while strengthening the connection between individuals and their caregivers.

## 👨‍💻 Developed By

**Saksham Singh Pawar**

B.Tech – Computer Science and Engineering

- GitHub: [@saksham-singhpawar](https://github.com/saksham-singhpawar)
- Repository: [REMORA](https://github.com/saksham-singhpawar/remora)

---

<p align="center">
  <h3>❤️ Every Memory Matters.</h3>
  <strong>REMORA — Technology that remembers, so people can reconnect.</strong>
</p>
