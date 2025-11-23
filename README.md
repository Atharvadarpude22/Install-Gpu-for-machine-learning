### Install-Gpu-for-machine-learning

# TensorFlow 2.10 was the last TensorFlow release that supported GPU on native-Windows

This guide explains how to **use this repository**, **create a virtual environment**, and **install all required GPU-compatible libraries**, including CUDA and cuDNN for TensorFlow 2.10 and PyTorch.


## 📥 **1. Clone This Repository**

```bash
git clone https://github.com/Atharvadarpude22/Install-Gpu-for-machine-learning.git
cd Install-Gpu-for-machine-learning
```

---

## 🧪 **2. Install Anaconda / Miniconda**

If you don’t have Conda installed, download it here:

* **Anaconda:** [https://www.anaconda.com/products/distribution](https://www.anaconda.com/products/distribution)
* **Miniconda:** [https://docs.conda.io/en/latest/miniconda.html](https://docs.conda.io/en/latest/miniconda.html)

---

## 🌱 **3. Create a Virtual Environment**

```bash
conda create -n project python=3.10 -y
conda activate project
```

---

## ⚠️ **IMPORTANT: TensorFlow GPU Notice**

TensorFlow removed GPU support on **Python 3.10+**, so
`pip install tensorflow-gpu` **will NOT work**.

**TensorFlow 2.10** is the last version with official GPU support.

To enable GPU acceleration, install CUDA & cuDNN manually using Conda.

---

## 🔥 **4. Install CUDA Toolkit & cuDNN (GPU Support)**

```bash
conda install -c conda-forge cudatoolkit=11.2 cudnn=8.1.0
```

This installs:

* CUDA 11.2
* cuDNN 8.1
* Fully compatible with TensorFlow 2.10 & PyTorch 1.12.x

---

## 📦 **5. Install All Required ML Libraries**

Everything is already listed inside the provided **requirements.txt** file.

Install all dependencies using:

```bash
pip install -r requirements.txt
```

This will install:

* TensorFlow 2.10
* PyTorch 1.12.1 (CUDA 11.3)
* TorchVision / Torchaudio
* NumPy, Pandas, Scikit-Learn
* OpenCV, Librosa, Matplotlib, etc.

---

## 🧪 **6. Verify Installation (Optional)**

### TensorFlow:

```python
import tensorflow as tf
print("GPU Available:", tf.config.list_physical_devices('GPU'))
```

### PyTorch:

```python
import torch
print("CUDA Available:", torch.cuda.is_available())
print(torch.cuda.get_device_name(0))
```

---

## 🎉 **Done!**

Your GPU-accelerated environment is ready for ML & DL training.
