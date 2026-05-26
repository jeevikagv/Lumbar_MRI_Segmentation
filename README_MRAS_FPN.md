# 🧬 MRAS-FPN: Multi-scale Residual and Adaptive Spatial-Channel Feature Pyramid Network for Lumbar Spine MRI Segmentation

Advanced Deep Learning framework for automated lumbar spine MRI segmentation using Multi-scale Attention, Residual Learning, Directionally Dilated Convolutions, and Feature Pyramid Networks.

---

## 📌 Overview

MRAS-FPN is a novel deep learning architecture designed for accurate and computationally efficient segmentation of Lumbar Spine Structures (LSS) in T2-weighted MRI scans. The framework integrates:

- Multiscale Residual Attention Blocks (MRAB)
- Directionally Dilated Convolution Modules (DDCM)
- Adaptive Spatial-Channel Attention Blocks (ASCAB)
- Cross-level Feature Gating (CFG)
- Feature Pyramid Networks (FPN)

The model is specifically optimized to capture the anisotropic anatomical structures of vertebrae and intervertebral discs while maintaining low computational overhead.

---

# 🚀 Key Features

## 🧠 Advanced Segmentation Architecture

- Multi-scale contextual feature extraction
- Residual attention-guided feature refinement
- Spatial-channel dual attention mechanisms
- Direction-aware convolutional modeling
- Hierarchical feature fusion using FPN
- Cross-level semantic gating

---

## 📊 Performance Highlights

| Metric | MRAS-FPN |
|---|---|
| Dice Similarity Coefficient (DSC) | 87.8 ± 1.3 % |
| Mean IoU | 78.2 ± 2.1 % |
| HD95 | 3.18 ± 0.8 mm |
| ASSD | 1.32 ± 0.5 mm |
| Training Time | 22.1 Hours |
| GPU Memory Usage | 15.8 GB |

---

# 🧩 Architecture Components

## 1️⃣ Multiscale Residual Attention Block (MRAB)

MRAB enhances contextual learning using:

- Directionally Dilated Convolution Module (DDCM)
- Spatial Attention Block (SAB)
- Channel Attention Block (CAB)
- Cross-level Feature Gating (CFG)

---

## 2️⃣ Directionally Dilated Convolution Module (DDCM)

DDCM employs asymmetric convolutions:

- Vertical directional kernels `(3×1)`
- Horizontal directional kernels `(1×3)`
- Dilated directional convolutions

This enables efficient extraction of vertebral boundaries and long-range anatomical dependencies.

---

## 3️⃣ Adaptive Spatial-Channel Attention Block (ASCAB)

ASCAB performs:

- Global channel dependency modeling
- Spatial attention refinement
- Group-normalized adaptive weighting
- Residual attention fusion

---

## 4️⃣ Cross-level Feature Gating (CFG)

CFG dynamically regulates semantic and spatial feature fusion.

Advantages include:

- Boundary preservation
- Better semantic abstraction
- Reduced feature degradation

---

# 📂 Dataset

## MRSpineSeg Dataset

The framework is trained and validated using the MRSpineSeg Challenge Dataset.

### Dataset Statistics

| Attribute | Value |
|---|---|
| Subjects | 215 |
| Modality | T2-weighted MRI |
| Structures | Vertebrae + Intervertebral Discs |
| Vertebral Range | T9 – S1 |
| Annotation Type | Expert Annotated |

---

# 🛠️ Installation

## Requirements

- Python 3.8+
- PyTorch 2.0+
- CUDA 11.8 (Recommended)
- MONAI
- NiBabel
- SimpleITK

---

## Clone Repository

```bash
git clone https://github.com/your-username/MRAS-FPN.git
cd MRAS-FPN
```

---

## Create Environment

```bash
python -m venv venv
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 📦 Required Libraries

```bash
pip install torch torchvision torchaudio
pip install nibabel SimpleITK scikit-image scipy
pip install monai tqdm matplotlib seaborn pandas
```

---

# 📁 Project Structure

```text
MRAS-FPN/
│
├── datasets/
├── models/
├── training/
├── evaluation/
├── utils/
├── outputs/
├── notebooks/
├── requirements.txt
├── README.md
└── LICENSE
```

---

# 🧪 Training

## Train the Model

```bash
python train.py \
    --dataset MRSpineSeg \
    --epochs 150 \
    --batch_size 8 \
    --lr 1e-4
```

---

# ⚙️ Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | AdamW |
| Learning Rate | 1e-4 |
| Weight Decay | 1e-5 |
| Batch Size | 8 |
| Epochs | 150 |
| Scheduler | Cosine Annealing Warm Restarts |
| Gradient Clipping | 5.0 |

---

# 📉 Loss Function

The proposed model uses a composite loss function combining:

- Dice Loss
- Binary Cross Entropy Loss
- Boundary-aware Loss

---

# 🔬 Data Augmentation

Applied augmentation strategies:

- Horizontal flipping
- Vertical flipping
- Random rotation
- CLAHE enhancement
- Gamma correction
- Intensity jittering

---

# 📈 Evaluation Metrics

- Dice Similarity Coefficient (DSC)
- Mean IoU
- Hausdorff Distance (HD95)
- ASSD
- Precision
- Recall
- F1-score

---

# 💻 Hardware Configuration

| Component | Specification |
|---|---|
| GPU | NVIDIA RTX A6000 |
| VRAM | 48 GB |
| Framework | PyTorch |
| CUDA | 11.8 |

---

# 📚 Citation

```bibtex
@article{mrasfpn2026,
  title={Balancing Accuracy and Efficiency in Lumbar Spine Image Segmentation Using Multi-scale Attention and Residual Learning},
  author={Sadu, Vijaya Bhaskar and Bharathi, Subramaniam and Sethuraman, Rukmani Devi and Tummala, Sudhakar and Venkateswarlu, Beluguri and Viswanathan, Jeevika Tharini},
  journal={Under Review},
  year={2026}
}
```

---

# 📄 License

This project is licensed under the MIT License.

---

# 📬 Contact

### Corresponding Author

Jeevika Tharini Viswanathan  
Department of Computer Science  
Sri Ramachandra Institute of Higher Education and Research  
Chennai, Tamil Nadu, India  

Email: jeevi153gv@outlook.com
