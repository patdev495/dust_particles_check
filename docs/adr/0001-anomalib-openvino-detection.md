# Use Anomalib and OpenVINO for CPU-based Anomaly Detection

## Context
The dust particle detection system needs to inspect camera sensors in real-time on factory edge computers, which typically lack high-end GPUs. Traditional object detection (like YOLO) requires extensive, laborious polygon annotation of small dust particles, while basic OpenCV filtering suffers from high false-positive rates due to reflections and shadows.

## Decision
We decided to use Anomalib as the unsupervised anomaly detection framework, utilizing algorithms like Padim, EfficientAd, or Patchcore. The trained model is exported to OpenVINO format for inference, which runs optimized, real-time calculations directly on standard factory CPUs.

## Consequences
- Swapping anomaly detection frameworks will require a major refactoring of the training and inference pipeline.
- Training requires only a clean dataset of normal images (OK) and abnormal images (NG) without detailed particle annotations.
- Eliminates the need for expensive GPU hardware on the assembly line edge computers.
