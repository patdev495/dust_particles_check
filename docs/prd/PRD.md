# Product Requirements Document (PRD): Dust Particles Check System

## Problem Statement

During the camera module assembly line processes, dust and other foreign particle contamination on the camera sensor glass surface (referred to as **Sensor Area (CCD)**) can lead to defective camera units. Manual inspection by factory operators is slow, inconsistent, subjective, and prone to human error, which directly impacts yield rates and allows defective modules to escape to subsequent production stages.

## Solution

The **Dust Particles Check** system is an automated, real-time machine vision inspection system deployed at factory stations. It captures live camera frames, automatically localizes the **Sensor Area (CCD)**, and runs an unsupervised anomaly detection model optimized on CPU via **OpenVINO** to identify and size **Dust Particles**. It classifies the sensor state as **OK** or **NG** based on configurable size and count thresholds. The system guides the operator through a sequential barcode scanning workflow (scanning **Serial Number (SN)** and **Tray**), uploads inspection records to the factory's **Shop Floor Control (SFC)** system, and saves logged images and audit trails to verify quality compliance.

## User Stories

1. As a factory operator, I want to scan the **Serial Number (SN)** of a product, so that the system registers which specific unit is undergoing inspection.
2. As a factory operator, I want the system to validate the format of the scanned **Serial Number (SN)**, so that I am prevented from accidentally typing or scanning an incorrect barcode format.
3. As a factory operator, I want to see a visual indicator of whether the scanned **Serial Number (SN)** was validated successfully, so that I can proceed with confidence.
4. As a factory operator, I want the inspection process to start automatically when I place the product under the camera jig, so that I do not need to click buttons to trigger the check.
5. As a developer, I want the system to verify that the camera frame is stable (motion is below a threshold) before starting the anomaly check, so that we avoid false alerts from motion blur when the product is being positioned.
6. As a factory quality engineer, I want the system to automatically localize the rectangular **Sensor Area (CCD)** boundary on the captured frame, so that dust check is restricted to the active sensor surface and ignores the background.
7. As a factory quality engineer, I want the system to calculate the size of each **Dust Particle** in micrometers (`um`), so that we can accurately align with physical defect specifications.
8. As a factory quality engineer, I want the system to classify **Dust Particles** into **Small Dust Particles** and **Large Dust Particles** based on a configurable pixel radius threshold, so that different quality rules can be applied.
9. As a factory operator, I want the system to immediately label the live video feed with an **OK** or **NG** status border and draw contours around detected dust, so that I can visually verify where the defects are located.
10. As a factory quality engineer, I want the system to mark a unit as **NG** if even one **Large Dust Particle** is detected, so that we prevent major particles from passing.
11. As a factory quality engineer, I want the system to allow a limited count of **Small Dust Particles** before marking the unit as **NG**, so that we can tolerate minor, harmless specs.
12. As a factory operator, I want the system to block me from scanning the **Tray** barcode if the product is marked **NG**, so that defective products are not accidentally registered as passed.
13. As a factory operator, I want to scan the **Tray** barcode only after a product has achieved an **OK** status, so that the system can group the passed unit into its physical carrier slot.
14. As a factory manager, I want the system to automatically transmit the **Serial Number (SN)**, **Tray** barcode, and pass status to the **Shop Floor Control (SFC)** system via API, so that production tracking is recorded in real-time.
15. As a factory operator, I want the system to automatically save the passed inspection image with the time and **Serial Number (SN)** overlaid on the image, so that we have an image audit trail for customer verification.
16. As a factory manager, I want the system to log the cycle time of each inspection and save the records to a spreadsheet/text log, so that we can monitor station cycle times and operator throughput.
17. As a factory operator, I want the system to reset automatically for the next product after a successful SFC submission and once I take the product out of the jig, so that the cycle repeats smoothly.
18. As a shift lead, I want the system to maintain a counter of total OK products and automatically reset the counter at shift handovers (07:30 and 19:30), so that we can track output per shift.
19. As a developer, I want the configuration parameters (thresholds, API endpoints, camera specifications) to be saved in a local YAML configuration file, so that the application can be adjusted on different lines without recompilation.

## Implementation Decisions

### 1. Architectural Layout & State Management
- **View / Controller Separation:** The UI is built using PySide6. The view layer `Ui_MainWindow` is separated from the UI logic and event handling which resides in `MainWindowController`.
- **Multithreading Model:** 
  - `StreamVideoWorker` runs in a dedicated `QThread` to read camera frames, detect the **Sensor Area (CCD)**, perform model inference, and compute stability checks without blocking the UI rendering.
  - `SFCWorker` runs in a separate `QThread` to make HTTP requests to the **Shop Floor Control (SFC)** server asynchronously, preventing network lag from freezing the UI.

### 2. Barcode Routing State Machine
- Both **Serial Number (SN)** and **Tray** scans are inputted through the same single physical barcode reader into `ui_mac_input`. The system routes the scanned input based on the current state machine variables:
  - If `input_mac_value` is empty, the input is validated and saved as the product **Serial Number (SN)**.
  - If `input_mac_value` is populated and `is_abnormal` is `False` (OK), the input is validated and saved as the **Tray** barcode, triggering the SFC request.
  - Scanning is blocked or rejected if the product is **NG** (`is_abnormal` is `True`) until the operator removes the product and the frame becomes unstable, resetting `is_abnormal` to `None`.

### 3. Machine Vision & OpenVINO Inference
- **Sensor Localization (`detect_ccd`):** Applies adaptive thresholding and contour matching on the captured frame. It rotated-crops the sensor area using `cv2.warpAffine` to align the sensor horizontally before inference.
- **Inference (`inference`):** Executes model inference using `OpenVINOInferencer` from the `anomalib` library. The model output yields an anomaly score and a raw anomaly map.
- **Back-Rotation Mapping:** The cropped anomaly heatmap is mapped back onto the coordinates of the original image using the inverse affine rotation matrix (`M_back`), allowing correct bounding box overlays on the main video feed.
- **Particle Quantification:** The anomaly heatmap is normalized and thresholded. Contours are extracted from the binary map. Particle size is calculated assuming a circular shape:
  $$\text{Radius in Pixels} = \sqrt{\frac{\text{Pixel Count}}{3.14}}$$
  $$\text{Radius in } \mu\text{m} = \text{Radius in Pixels} \times \text{camera\_config\_params.ratio\_pixel\_to\_um}$$

## Testing Decisions

### 1. Core Principles
- Tests must focus on verifying external behavior (such as correct OK/NG classification output and stability triggers) rather than inner calculations.
- We will mock hardware-dependent components (camera inputs and SFC network requests) to ensure tests can run in headless CI environments.

### 2. Modules to be Tested
- **`AnomalyDetection` Module:** Verification of the crop and rotation matrix computation on mock images, and correct count/classification outputs based on pre-configured fake anomaly score heatmaps.
- **`quick_stability_check` Utility:** Verification of the stability state transitions given a series of frame arrays representing static and moving targets.
- **`SFCWorker` Integration:** Unit testing of API request payload construction and response code handling (mocking `requests.post` and `requests.get`).

## Out of Scope

- **Model Training on Edge:** Re-training anomaly models is out of scope for the runtime inspection software. Training is performed offline using a separate training script (`train.py`) and is not integrated into the runtime GUI.
- **SFC Failure Recovery:** Handling complex network retry buffers or caching inspection records locally during network outages is out of scope; the system reports "SFC - Fail" and blocks the cycle until connectivity is restored.

## Further Notes

- **Model Deployment Weight Optimization:** The code has been optimized to support dynamic loading of training-related packages (like full `torch`, `torchvision`, and `pytorch-lightning`). This ensures that during production inference, these large memory-heavy packages are not loaded statically, improving application startup speed.
- **Config Persistence:** All camera configurations, detection thresholds, and SFC endpoint parameters persist in the local [Dust_Checking.yaml](file:///d:/Workspace/dust_particles_check/Dust_Checking.yaml) configuration file.
