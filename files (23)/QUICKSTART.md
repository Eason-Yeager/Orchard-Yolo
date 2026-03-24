# Orchard-YOLO Quick Start Guide

Get started with Orchard-YOLO in 5 minutes!

## 📦 Installation

### 1. Clone Repository
```bash
git clone https://github.com/YichenWang95/Orchard-YOLO.git
cd Orchard-YOLO
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

## 📥 Dataset Setup

### Option A: Download Fruitectives Dataset (Recommended)

```bash
# Download dataset (requires roboflow account)
python scripts/download_dataset.py

# Or create sample dataset for testing
python scripts/download_dataset.py --sample
```

### Option B: Manual Download

1. Visit [Roboflow Universe](https://universe.roboflow.com/)
2. Search for "Fruitectives Multi-Fruit Ripeness Dataset"
3. Download in YOLO format
4. Extract to `./data/` directory

### Verify Dataset
```bash
python scripts/download_dataset.py --verify
```

Expected structure:
```
data/
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
├── test/
│   ├── images/
│   └── labels/
└── dataset.yaml
```

## 🚀 Quick Inference

### Single Image Detection
```bash
python detect.py --source image.jpg --model yolov13-medium
```

### Video Inference
```bash
python detect.py --source video.mp4 --model yolov13-medium
```

### Expected Output
```
Detected 15 fruits in 125.3ms
  Apple-Ripe: conf=0.92, box=[100,150,250,300]
  Mango-Unripe: conf=0.87, box=[350,200,450,350]
  Orange-Overripe: conf=0.85, box=[500,100,620,220]
  ...
```

## 🎯 Training

### Basic Training (Medium Model)
```bash
python train.py --model medium --epochs 100 --batch-size 32
```

### Training Options
```bash
# Nano (lightweight, fastest)
python train.py --model nano --epochs 100 --batch-size 16

# Small
python train.py --model small --epochs 100 --batch-size 32

# Medium (recommended)
python train.py --model medium --epochs 100 --batch-size 32

# Large (highest accuracy)
python train.py --model large --epochs 100 --batch-size 16
```

### Advanced Training with Custom Settings
```bash
python train.py \
    --model medium \
    --data-dir ./data \
    --batch-size 32 \
    --epochs 100 \
    --lr 0.001 \
    --device cuda \
    --output-dir ./outputs
```

## 📊 Model Selection Guide

| Model | Size | Speed (Jetson) | Accuracy | Use Case |
|-------|------|----------------|----------|----------|
| Nano | 3.2M | 9.2 FPS | 85.9% | Mobile robots, extreme edge |
| Small | 11.2M | 10.2 FPS | 89.6% | Battery-powered systems |
| Medium | 25.9M | 7.1 FPS | 92.8% | Jetson Nano (recommended) |
| Large | 43.7M | 3.9 FPS | 94.5% | GPU desktop, research |

## 🏗️ Model Architecture Overview

```
Input Image (640×640)
    ↓
Ghost Convolution Backbone (40% fewer parameters)
    ├── Layer 1: 32 → 64 channels
    ├── Layer 2: 64 → 128 channels
    ├── Layer 3: 128 → 256 channels
    └── Layer 4: 256 → 512 channels
    ↓
Path Aggregation Network (PANet) + Coordinate Attention
    ├── P2 Head (stride=4) ← High-resolution for small fruits
    ├── P3 Head (stride=8)
    ├── P4 Head (stride=16)
    └── P5 Head (stride=32)
    ↓
Detection Outputs (32 classes)
    └── [x, y, w, h, confidence, ripeness_class, fruit_type]
```

## 🔍 Understanding Detections

### Output Format
```python
{
    'x1': 100,              # Top-left x coordinate
    'y1': 150,              # Top-left y coordinate
    'x2': 250,              # Bottom-right x coordinate
    'y2': 300,              # Bottom-right y coordinate
    'confidence': 0.92,     # Detection confidence
    'class_confidence': 0.95, # Ripeness classification confidence
    'fruit_name': 'Apple',  # Fruit type (8 types)
    'ripeness_name': 'Ripe',# Ripeness stage (4 stages)
    'fruit_id': 2,          # Fruit index
    'ripeness_id': 1        # Ripeness index
}
```

### Ripeness Classes
- **0 - Unripe**: Green, unsuitable for harvest
- **1 - Ripe**: Optimal maturity, pick immediately
- **2 - Overripe**: Advanced ripeness, pick with caution
- **3 - Rotten**: Post-harvest deterioration, do not pick

## 💡 Tips for Best Results

### 1. Confidence Thresholding Strategy
```python
if confidence > 0.7:
    harvest_automatically()  # High confidence
elif confidence > 0.5:
    request_human_confirmation()  # Medium confidence
else:
    skip_fruit()  # Low confidence
```

### 2. Handling Different Orchard Conditions
- **Low Light**: Use models with larger capacity or supplementary lighting
- **Dense Occlusion**: Coordinate Attention helps, but may need multiple views
- **Mixed Ripeness**: P2 head improves fine-grained discrimination

### 3. Edge Device Optimization
For Jetson Nano, use quantized model:
```bash
# INT8 quantization for 3× speedup
python scripts/quantize_model.py --model yolov13-medium --quantization int8
```

## 🧪 Testing & Validation

### Validate on Test Set
```bash
python val.py --model weights/best_model.pt
```

### Robustness Testing
```bash
# Test under occlusion (30%, 50%, 70%)
python scripts/evaluate_robustness.py --test-type occlusion

# Test under lighting variation (±50% brightness)
python scripts/evaluate_robustness.py --test-type illumination

# Test under combined stress
python scripts/evaluate_robustness.py --test-type combined
```

## 🐛 Troubleshooting

### CUDA Out of Memory
```python
# Reduce batch size or model size
python train.py --model nano --batch-size 8
```

### Slow Inference
```python
# Use lighter model or enable GPU optimization
python detect.py --source image.jpg --model nano --device cuda
```

### Low Detection Accuracy
1. Ensure dataset is downloaded correctly
2. Verify dataset has sufficient images for training
3. Check image quality and annotations
4. Try training longer (more epochs)

## 📚 Next Steps

1. **Read Documentation**: Check `docs/` folder for detailed guides
2. **Explore Examples**: Look at `examples/` folder for more use cases
3. **Contribute**: Found a bug or have improvement? Open an issue!
4. **Cite Paper**: If using in research, cite the Orchard-YOLO paper

## 🔗 Useful Links

- [Paper](https://doi.org/10.3390/photonics)
- [GitHub Issues](https://github.com/YichenWang95/Orchard-YOLO/issues)
- [Discussions](https://github.com/YichenWang95/Orchard-YOLO/discussions)
- [Dataset](https://universe.roboflow.com/)

## 📝 Citation

```bibtex
@article{wang2026orchard,
  title={Orchard-YOLO: A Computational Visual Sensing Framework for Robust Fruit Detection},
  author={Wang, Yichen and Tian, Hongjun and Zhou, Yuhan and others},
  journal={Photonics},
  year={2026}
}
```

## 💬 Community

- Star ⭐ if you find this project useful
- Share your results and feedback
- Join discussions for ideas and questions

---

**Happy fruit harvesting! 🍎🥭🍌**
