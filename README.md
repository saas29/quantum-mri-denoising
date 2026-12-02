# Quantum MRI Denoising

A Google Colab / Jupyter Notebook project ([SEM_5_quantum.ipynb](./SEM_5_quantum.ipynb)) exploring **Quantum Fourier Transform (QFT)–based Brain MRI denoising** using Qiskit, alongside a **classical Gaussian-filter baseline**, evaluated with PSNR and SSIM metrics.

## Contents

- **`SEM_5_quantum.ipynb`**
  - **Single-Image QFT/IQFT Denoising:** Encodes a `256×256` grayscale MRI image into a 16-qubit quantum statevector (`Qiskit`), applies QFT/IQFT with frequency cutoff sweeping, and measures PSNR and SSIM.
  - **Full Dataset QFT Pipeline:** Two-phase pipeline (cutoff tuning on a sample followed by full-dataset evaluation) across MRI images stored on Google Drive.
  - **Classical Gaussian-Filter Baseline:** Companion baseline evaluation using Gaussian filtering with PSNR and SSIM metrics.

## Dependencies

```bash
pip install qiskit pylatexenc scikit-image opencv-python-headless matplotlib pandas numpy
```

## Usage

Open `SEM_5_quantum.ipynb` in Google Colab (or Jupyter), mount Google Drive / update the dataset path as needed, and run the notebook cells.
