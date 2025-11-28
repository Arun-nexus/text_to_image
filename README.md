# Text-to-Image Generation Model (Hybrid Offline/Online)

This project implements a fully automatic, self-healing text-to-image generator using the Stable Diffusion model. The script supports both offline and online modes:

- If the model is already available locally, it loads and runs offline.
- If the model folder exists but is incomplete or corrupted, it automatically repairs and re-downloads required components.
- If no model is found, it downloads Stable Diffusion v1.5 from Hugging Face, saves it locally, and uses it for image generation.

This ensures that the script works seamlessly without manual intervention.

---

## Features

- Automatic model download if not present
- Automatic repair if model files are damaged or incomplete
- Offline inference support
- GPU acceleration if available (CPU fallback)
- Error handling for:
  - CUDA Out of Memory
  - Missing folders/files
  - Partial/corrupt model
  - Failed downloads
  - Invalid prompt inputs

---

## Technologies Used

- **PyTorch**
- **Hugging Face Diffusers**
- **Stable Diffusion v1.5**
- **Transformers**
- **Accelerate**

---

## Folder Structure (after first run)

