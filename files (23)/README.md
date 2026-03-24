# Orchard-YOLO: Robust Fruit Detection for Agricultural Robotics

[![arXiv](https://img.shields.io/badge/arXiv-2401.xxxxx-b31b1b.svg)](https://arxiv.org)
[![GitHub license](https://img.shields.io/github/license/YichenWang95/Orchard-YOLO)](https://github.com/YichenWang95/Orchard-YOLO/blob/main/LICENSE)

A lightweight, computationally efficient visual sensing framework designed for robust fruit detection and ripeness classification under complex optical and environmental degradation in orchard environments.

## 📋 Overview

**Orchard-YOLO** addresses the fundamental challenge of accurate fruit perception in unstructured outdoor orchard environments by introducing three targeted computational improvements:

- 🎯 **High-Resolution P2 Detection Head**: Preserves fine-grained optical details for small fruits and subtle ripeness indicators
- 🧠 **Coordinate Attention (CA) Mechanisms**: Filters background optical interference and enhances spatial discrimination for occluded targets
- ⚡ **Ghost-Convolution Backbone**: Optimizes the computational imaging pipeline for real-time edge processing on embedded devices

## 🎯 Key Features

- **Multi-fruit, Multi-ripeness Detection**: 8 fruit species × 4 ripeness stages = 32 detection classes
- **Edge Device Optimized**: Achieves 21.4 FPS on NVIDIA Jetson Nano with INT8 quantization
- **Robust to Environmental Stress**: 
  - ±50% illumination variation
  - Up to 70% fruit occlusion
  - Small object detection (<5% image area)
- **High Accuracy**: 94.8% mAP@0.5 on multi-fruit ripeness dataset
- **Lightweight Design**: 4.6 MB model size with INT8 quantization

## 📊 Performance Metrics

### Detection Accuracy
| Model | Parameters | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall | F1-Score |
|-------|-----------|---------|--------------|-----------|--------|----------|
| YOLOv13-nano | 3.2M | 85.9% | 50.8% | 87.8% | 83.9% | 0.859 |
| YOLOv13-small | 11.2M | 89.6% | 56.2% | 90.7% | 88.3% | 0.895 |
| YOLOv13-medium | 25.9M | 92.8% | 60.5% | 93.6% | 91.8% | 0.927 |
| **YOLOv13-large** | **43.7M** | **94.5%** | **62.8%** | **94.8%** | **93.5%** | **0.942** |

### Inference Speed
| Model | GPU (RTX 3080) | Jetson Nano | Latency (Jetson) |
|-------|----------------|-------------|------------------|
| YOLOv13-small | 85 FPS | 10.2 FPS | 98 ms |
| YOLOv13-medium | 62 FPS | 7.1 FPS | 140.8 ms |
| YOLOv13-Light-INT8 | 45 FPS | **21.4 FPS** | **46.7 ms** |

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/YichenWang95/Orchard-YOLO.git
cd Orchard-YOLO

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Dataset Preparation

```bash
# Download the Fruitectives Multi-Fruit Ripeness Dataset
python scripts/download_dataset.py

# Verify dataset structure
python scripts/verify_dataset.py
```

### Training

```bash
# Train YOLOv13 on multi-fruit dataset
python train.py --model yolov13-medium --epochs 100 --batch-size 32

# Train lightweight variant for edge deployment
python train.py --model yolov13-light --epochs 100 --batch-size 16
```

### Inference

```bash
# Single image inference
python detect.py --source image.jpg --model weights/orchard-yolo-large.pt --conf 0.5

# Video inference
python detect.py --source video.mp4 --model weights/orchard-yolo-large.pt

# Jetson Nano inference with INT8 quantization
python detect.py --source image.jpg --model weights/orchard-yolo-light-int8.pt --device jetson
```

## 📁 Project Structure

```
Orchard-YOLO/
├── README.md
├── requirements.txt
├── setup.py
├── LICENSE
├── data/
│   ├── dataset.yaml              # Dataset configuration
│   ├── train/                    # Training images and labels
│   ├── val/                      # Validation images and labels
│   └── test/                     # Test images and labels
├── models/
│   ├── orchard_yolo.py           # Main model architecture
│   ├── backbone.py               # Ghost convolution backbone
│   ├── neck.py                   # Feature pyramid with CA
│   └── head.py                   # Detection head (P2-P5)
├── configs/
│   ├── yolov13-nano.yaml
│   ├── yolov13-small.yaml
│   ├── yolov13-medium.yaml
│   ├── yolov13-large.yaml
│   └── yolov13-light.yaml
├── scripts/
│   ├── download_dataset.py       # Download Fruitectives dataset
│   ├── verify_dataset.py         # Dataset validation
│   ├── generate_test_cases.py    # Generate stress test cases
│   └── evaluate_robustness.py    # Robustness evaluation
├── train.py                      # Training script
├── detect.py                     # Inference script
├── val.py                        # Validation script
├── benchmark.py                  # Performance benchmarking
├── tests/
│   ├── test_model.py
│   ├── test_dataset.py
│   └── test_inference.py
└── docs/
    ├── INSTALL.md
    ├── TRAINING.md
    ├── INFERENCE.md
    ├── DATASET.md
    └── DEPLOYMENT.md
```

## 🌾 Supported Fruit Species & Ripeness Stages

### Fruits (8 species)
- 🍌 Banana (Lakatan)
- 🥭 Mango (Carabao)
- 🍎 Apple (Red)
- 🍈 Cantaloupe
- 🍐 Pear (D'Anjou)
- 🍊 Orange
- 🍑 Peach
- 🍇 Grape (Concord)

### Ripeness Stages (4 classes)
| Stage | Definition | Harvesting Decision |
|-------|-----------|-------------------|
| Unripe (0) | Green/underdeveloped | Do not pick |
| Ripe (1) | Optimal maturity | Pick immediately |
| Overripe (2) | Advanced ripeness | Pick with caution |
| Rotten (3) | Post-harvest deterioration | Do not harvest |

## 🧪 Robustness Evaluation

The framework has been thoroughly tested under realistic orchard conditions:

```bash
# Evaluate robustness under occlusion
python scripts/evaluate_robustness.py --test-type occlusion --levels 30 50 70

# Evaluate illumination robustness
python scripts/evaluate_robustness.py --test-type illumination --levels -50 -20 0 20 50

# Evaluate combined environmental stress
python scripts/evaluate_robustness.py --test-type combined
```

### Robustness Results
- **Occlusion (70%)**: 55.7% mAP (vs 48.3% YOLOv8)
- **Extreme Darkness (-50%)**: 89.1% mAP
- **Combined Stress (-50% brightness + 70% occlusion)**: 61.4% mAP

## 🤖 Robotic Deployment

### Perception-to-Actuation Pipeline

```
RGB Image → Detection → Confidence Filter → 3D Localization → 
Motion Planning → Robotic Arm → Gripper Control → Post-Harvest
```

### Integration Example

```python
from orchard_yolo import OrchardYOLO
import cv2

# Initialize detector
detector = OrchardYOLO(
    model='weights/orchard-yolo-light-int8.pt',
    device='jetson',  # or 'cuda', 'cpu'
    conf=0.5
)

# Process camera feed
cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    if not ret:
        break
    
    # Detect fruits and ripeness
    detections = detector.detect(frame)
    
    # Extract ripeness-aware decisions
    for det in detections:
        x, y, w, h, class_id, conf = det
        fruit_type, ripeness_stage = detector.decode_class(class_id)
        
        # Decision logic
        if ripeness_stage == 'Ripe' and conf > 0.7:
            print(f"Pick {fruit_type} at ({x}, {y})")
```

## 📦 Model Weights

Pre-trained weights are available:

```bash
# Download pre-trained models
python scripts/download_weights.py

# Available models:
# - orchard-yolo-nano.pt (3.2M)
# - orchard-yolo-small.pt (11.2M)
# - orchard-yolo-medium.pt (25.9M)
# - orchard-yolo-large.pt (43.7M)
# - orchard-yolo-light.pt (18.2M)
# - orchard-yolo-light-int8.pt (4.6M)
```

## 📚 Dataset Information

The project uses the **Fruitectives Multi-Fruit Ripeness Dataset**:

- **Total Images**: 2,460
- **Total Annotations**: 8,925 bounding boxes
- **Train/Val/Test Split**: 60% / 20% / 20%
- **Fruit Species**: 8 types
- **Ripeness Stages**: 4 categories
- **Resolution Range**: 480 - 2048 pixels
- **Average Fruits per Image**: 3.6

### Download Dataset

```bash
# Automatic download via script
python scripts/download_dataset.py

# Or manual download from:
# https://universe.roboflow.com/...
```

## 📖 Documentation

- [Installation Guide](docs/INSTALL.md)
- [Training Guide](docs/TRAINING.md)
- [Inference Guide](docs/INFERENCE.md)
- [Dataset Details](docs/DATASET.md)
- [Edge Deployment](docs/DEPLOYMENT.md)

## 🧬 Architecture Details

### P2 High-Resolution Detection Head
Preserves fine-grained spatial information for small fruits and subtle ripeness indicators by operating at stride=4 (160×160 feature maps for 640×640 input).

### Coordinate Attention (CA)
Decomposes channel attention into horizontal and vertical 1D encodings to capture long-range dependencies while preserving positional information, crucial for dense canopy environments.

### Ghost Convolution Backbone
Generates feature maps through a combination of standard convolution and cheap linear transformations, reducing parameters by ~40% while maintaining accuracy.

## 🔬 Ablation Study Results

| Configuration | Parameters | mAP@0.5 | FPS (Jetson) |
|--------------|-----------|---------|--------------|
| Baseline (YOLOv8-nano) | 3.2M | 91.8% | 35.2 |
| + P2 Head | 3.9M | 93.1% | 18.2 |
| + Coordinate Attention | 4.1M | 95.4% | 15.4 |
| + Ghost Conv | 2.8M | 94.2% | 21.4 |

## 🔄 Training Configuration

```yaml
# Default hyperparameters
batch_size: 32
learning_rate: 0.001
learning_rate_schedule: cosine
weight_decay: 0.0005
optimizer: SGD with momentum (0.937)
loss_function: CIoU
warmup_epochs: 5
total_epochs: 100
early_stopping: patience=20
```

## ✅ Validation & Benchmarking

```bash
# Validate on test set
python val.py --model weights/orchard-yolo-large.pt --data data/dataset.yaml

# Benchmark performance
python benchmark.py --model weights/orchard-yolo-large.pt --device gpu jetson

# Run test suite
pytest tests/ -v
```

## 🐛 Known Limitations

1. **Small Object Detection**: Fruits <5% image area (78.4% mAP) remain challenging
2. **Rotten Class Bottleneck**: 76.1% mAP due to visual similarity with Overripe stage
3. **Dataset Size**: 2,460 images sufficient for comparative validation; larger datasets recommended for production
4. **RGB Limitation**: Limited to RGB imagery; multi-modal approaches (RGB-D, thermal, spectral) would enhance reliability

## 🔮 Future Work

- [ ] RGB-D and thermal sensor fusion for improved ripeness assessment
- [ ] Cross-crop transfer learning capabilities
- [ ] Online adaptation mechanisms for new varieties
- [ ] Real-time 3D canopy reconstruction
- [ ] Multi-robot cooperative harvesting
- [ ] Disease detection integration

## 📝 Citation

If you use Orchard-YOLO in your research, please cite:

```bibtex
@article{wang2026orchard,
  title={Orchard-YOLO: A Computational Visual Sensing Framework for Robust Fruit Detection Under Complex Optical and Environmental Degradation},
  author={Wang, Yichen and Tian, Hongjun and Zhou, Yuhan and others},
  journal={Photonics},
  volume={13},
  number={x},
  pages={xxxx},
  year={2026},
  doi={10.3390/photonics}
}
```

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 📧 Contact

- **Corresponding Author**: Hongjun Tian (tianhongjun86@163.com)
- **GitHub Issues**: [Report bugs here](https://github.com/YichenWang95/Orchard-YOLO/issues)

## 🙏 Acknowledgments

- Fruitectives dataset from Roboflow Universe
- YOLOv13 architecture from Ultralytics
- Shanghai Ocean University Engineering College
- Agricultural robotics community for feedback

---

**⭐ If you find this project helpful, please consider starring it!**
