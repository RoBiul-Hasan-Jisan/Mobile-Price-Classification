# 📱 Mobile Price Range Classification System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Gradio](https://img.shields.io/badge/Frontend-Gradio-yellow)
![Status](https://img.shields.io/badge/Status-Live-success)

##  Project Overview

The **Mobile Price Range Predictor** is a supervised machine learning application designed to estimate the market segment of a mobile device based on its technical specifications. In the competitive mobile phone market, companies must understand how hardware features (RAM, battery, camera, etc.) correlate with price tiers to optimize their product positioning.

This project deploys a trained classification model capable of categorizing devices into four distinct price ranges with high accuracy.

**🔗 Live Application:** [Click here to launch the predictor](https://huggingface.co/spaces/robiulhasanjisan88/water-quality-predictor)

---

##  Problem Statement
Price prediction is usually a regression problem. However, this dataset frames it as a **Multi-Class Classification** problem. The goal is not to predict the exact dollar amount, but to assign the phone to one of four market clusters:

* **Class 0:** Low Cost (Entry-level)
* **Class 1:** Medium Cost (Mid-range)
* **Class 2:** High Cost (Flagship killer)
* **Class 3:** Very High Cost (Premium Flagship)

---

##  Technical Architecture

### 1. Data Pipeline
The model processes **20 separate features** covering performance, connectivity, and physical dimensions.

| Feature Category | Examples |
| :--- | :--- |
| **Performance** | RAM, Battery Power, Clock Speed, Number of Cores |
| **Display** | Pixel Resolution (Height/Width), Screen Dimensions (cm) |
| **Camera** | Front Camera (MP), Primary Camera (MP) |
| **Connectivity** | 3G, 4G, WiFi, Bluetooth, Dual SIM |
| **Physical** | Weight (g), Mobile Depth (cm) |

### 2. Model Stack
* **Training Library:** Scikit-Learn
* **Serialization:** Joblib
* **Interface:** Gradio (Web UI)
* **Hosting:** Hugging Face Spaces

---

##  Installation & Local Usage

To run this application locally on your machine, follow these steps:

**1. Clone the repository**
```bash
git clone [https://huggingface.co/spaces/robiulhasanjisan88/mobile_pricelive](https://huggingface.co/spaces/robiulhasanjisan88/mobile_pricelive)
cd mobile_pricelive
```
---


## Project Structure
```bash
mobile_pricelive/
├── app.py               # Main Gradio application logic
├── mobile_model.pkl     # Pre-trained ML model (serialized)
├── requirements.txt     # Python dependencies
└── README.md            # Project documentation

```
---

## Dataset Attribution
This project utilizes the Mobile Price Classification dataset.

 - Source: Kaggle - Mobile Price Prediction

  - Original Author: Bob Sim (Kaggle)

---

## Author
Robiul Hasan
