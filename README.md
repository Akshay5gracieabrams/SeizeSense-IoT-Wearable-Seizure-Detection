# SeizeSense-IoT-Wearable-Seizure-Detection
SeizeSense — IoT Wearable Seizure Detection

Quality-aware multi-sensor fusion • Embedded machine learning • Wearable IoT

M.Tech research project | IoT & Sensor Systems | Ramaiah Institute of Technology (MSRIT), Bengaluru, India

> **Project status:** Phase I — algorithm development and embedded classifier verification completed; Phase II — wearable hardware integration and real-time validation pending.

Overview

SeizeSense is an ongoing research project aimed at developing a wrist-worn system that detects movement and muscle-activity patterns associated with convulsive epileptic seizures. It combines surface electromyography (EMG) with accelerometer and gyroscope signals from an inertial measurement unit (IMU), using quality-aware adaptive sensor fusion and machine learning.

The goal is to perform inference on an ESP32 and enable IoT-based caregiver notifications, with location information when available. The project investigates detection of target convulsive seizures, including focal-to-bilateral tonic–clonic seizures, rather than all seizure types or prediction of future seizures.

Objectives

• Acquire and process multimodal muscle-activity and motion signals.
• Extract meaningful time-domain and signal characteristics for machine learning.
• Develop sensor-specific classifiers and adapt model selection based on signal quality.
• Evaluate detection performance using subject-independent validation.
• Implement lightweight inference on ESP32 and develop a portable wearable prototype.
• Explore IoT alerts and GPS-enabled location sharing for caregivers.

System Architecture

The following diagram represents the intended end-to-end wearable architecture. The software models and ESP32 classifier verification are completed; live acquisition and notification delivery are planned.

flowchart TD
    A[Surface EMG - BioAmp EXG Pill] --> C[ESP32 signal acquisition]
    B[IMU - MPU6050] --> C
    C --> D[Digital filtering and windowing]
    D --> E[Feature extraction]
    D --> F[Sensor quality assessment]
    E --> G[Adaptive model selection and XGBoost inference]
    F --> G
    G --> H[Temporal alert decision]
    H --> I[IoT caregiver notification - planned]
    J[GPS module - planned] --> I

Sensor modalities

|Modality        |Sensor                              |Role                                                             |
|----------------|------------------------------------|-----------------------------------------------------------------|
|Surface EMG     |BioAmp EXG Pill with skin electrodes|Measures muscle electrical activity associated with contractions.|
|Acceleration    |MPU6050 accelerometer               |Captures changes in linear movement and movement intensity.      |
|Angular velocity|MPU6050 gyroscope                   |Captures rotational movement patterns.                           |
|Location        |GPS module (planned)                |Supplies location information for an authorized caregiver alert. |

Methodology

1. Dataset preparation: Use the SeizeIT2 research dataset with annotated seizure and background recordings, subject to its access and usage conditions.
2. Signal quality assessment: Identify unusable or unreliable sensor segments so that inference can use available valid modalities.
3. Preprocessing: Apply causal Butterworth digital filters and segment the signals into overlapping windows.
4. Feature extraction: Compute statistical and signal-based descriptors such as mean, standard deviation, RMS, variance and peak-to-peak amplitude. The Phase I pipeline uses 74 features across the three modalities.
5. Model development: Train and optimize XGBoost classifiers for the available sensor combinations, accounting for class imbalance and decision thresholds.
6. Adaptive fusion: Select a suitable classifier according to the quality and availability of EMG, acceleration and gyroscope signals. This allows inference to continue when supported sensor combinations remain valid.
7. Alert logic: Require consistent positive decisions across consecutive windows before producing an event candidate, reducing isolated positive predictions.
8. Evaluation: Keep development and held-out subjects separate; assess event detection, non-target alerts, detection delay and classification performance.
9. Embedded verification: Convert the trained classifiers to C++ and compare ESP32 decisions with the Python reference implementation using test vectors.
10. Live deployment (planned): Integrate the complete acquisition-to-inference pipeline with wearable hardware and IoT notifications.

Hardware Requirements

|Component                            |Purpose                                                    |Status documented in Phase I                                                     |
|-------------------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------|
|ESP32 DevKit V1                      |Processing, embedded inference and Wi-Fi communication     |Available; classifier verification performed                                     |
|BioAmp EXG Pill + electrodes         |Surface EMG acquisition                                    |Ordered; live integration pending                                                |
|MPU6050                              |Three-axis acceleration and angular velocity; I2C interface|Available; live integration pending                                              |
|GPS module                           |Location-enabled alerts                                    |Planned                                                                          |
|Battery and regulated power circuitry|Portable power supply                                      |Planned                                                                          |
|LED and power switch                 |Status indication and power control                        |Planned                                                                          |
|Custom PCB and wearable enclosure    |Compact hardware integration                               |Preliminary schematic and PCB placement prepared; routing and fabrication pending|

Electrical compatibility, battery operation and body-contact safety must be verified before any wearable testing. The schematic is preliminary, not a production-ready medical device design.

Technology Stack

|Area                               |Technologies                                                 |
|-----------------------------------|-------------------------------------------------------------|
|Embedded development               |ESP32, embedded C/C++, I2C, edge inference                   |
|Signal processing and data analysis|Python, MNE, NumPy, SciPy, pandas                            |
|Machine learning                   |XGBoost, feature engineering, adaptive sensor fusion         |
|Visualization                      |Matplotlib, Seaborn, Jupyter                                 |
|Hardware design                    |KiCad, sensor interfacing, PCB design                        |
|IoT communication (planned)        |Wi-Fi, cloud monitoring, caregiver alerts and GPS integration|

Current Progress

Phase I — completed work

☑ Literature review and system architecture definition
☑ Selection and preprocessing of SeizeIT2 recordings
☑ EMG, accelerometer and gyroscope signal analysis
☑ Signal quality assessment and multimodal feature extraction
☑ Baseline XGBoost classification and iterative model optimization
☑ Seven sensor-specific classifiers and quality-aware adaptive model selection
☑ Subject-separated evaluation on held-out recordings
☑ Classifier conversion to C++ and verification on ESP32 using test vectors
☑ Preliminary KiCad schematic and initial PCB component placement

Phase II — planned work

☐ Integrate EMG and MPU6050 sensors for synchronized live acquisition
☐ Implement and test the full live embedded signal-processing pipeline
☐ Complete PCB routing, design checks and fabrication
☐ Integrate GPS and IoT caregiver notifications
☐ Build a compact battery-powered wearable prototype
☐ Validate wrist-based measurements and assess everyday movement-related false alerts
☐ Evaluate end-to-end latency, power consumption and reliability

Evaluation note: Phase I used recorded research data and embedded classifier test vectors. Live, end-to-end detection on a wrist-worn device has not yet been validated. Detailed numerical findings and unpublished research artifacts are intentionally omitted from this public-facing README.

Suggested Repository Organization

The following is an intended directory structure for organizing future authorized uploads. It does not imply that these files are already available in this repository.

SeizeSense-IoT-Wearable-Seizure-Detection/
├── README.md
├── software/
│   ├── preprocessing/
│   ├── feature_extraction/
│   ├── training/
│   └── evaluation/
├── firmware/
├── hardware/
├── docs/
└── .gitignore

Raw datasets, patient-related files, credentials and restricted research artifacts should remain outside the public repository. Setup and execution instructions can be added once the approved code and its exact dependency versions are released.

Limitations and Future Scope

• Improve robustness to everyday activities and reduce non-target alerts.
• Investigate sensor placement differences between the recorded dataset and the intended wrist-worn design.
• Extend evaluation to more independent subjects and events.
• Improve power efficiency, wearable comfort and reliability of sensor contact.
• Evaluate real-time processing and secure, consent-based alert delivery with a full hardware prototype.
• Explore additional sensing modalities only if supported by evidence and the project requirements.

Privacy, Ethics and Research Notice

SeizeSense is an academic research prototype, not a clinically validated medical device. It is not intended to diagnose epilepsy, predict seizures, replace medical monitoring or guarantee emergency assistance. Any human-subject research requires appropriate institutional approval, informed consent and safety procedures.

No raw patient recordings, patient identifiers, individual case details, private location data or credentials are included in this README. The SeizeIT2 dataset must be obtained and used according to its original access and licensing terms. Publication of source code, results and hardware design files is subject to academic and project permissions; no open-source license is asserted here.

Author
Akshay S A
M.Tech — IoT & Sensor Systems
Department of Electronics & Telecommunication Engineering
Ramaiah Institute of Technology, Bengaluru, India

Academic guide: Dr. Arvind Kumar G

────────

Academic project: SeizeSense — Wearable Multi-Sensor System for Real-Time Epileptic Seizure Detection Using Adaptive Sensor Fusion and Machine Learning.
Status based on the December 2026 Phase I project report.
