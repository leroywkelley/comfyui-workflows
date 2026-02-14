# SVD img2vid Workflow

Animate a still image into a short video clip using **Stable Video Diffusion XT 1.1**.

> ⚠️ SVD uses image-based conditioning only — there are no text prompts. The input image itself drives the video generation.

---

## 🎬 Pipeline

```
Load Image → SVD img2vid Conditioning → KSampler → VAE Decode → MP4 Output
```

---

## 📦 Required Models

| File | Location | Size | Source |
|------|----------|------|--------|
| `svd_xt_1_1.safetensors` | `models/checkpoints/` | ~9 GB | [Stability AI - HuggingFace](https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt-1-1) |

## 🔌 Required Custom Nodes

- [VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) — for MP4 video export

---

## ⚙️ Default Settings

| Parameter | Value | Notes |
|-----------|-------|-------|
| Resolution | 1024 × 576 | SVD native resolution |
| Video Frames | 25 | XT version supports up to 25 frames |
| Motion Bucket ID | 127 | Controls motion amount (50–200 range) |
| Augmentation Level | 0.02 | Deviation from source image |
| FPS (conditioning) | 6 | Influences perceived motion speed |
| CFG Scale | 2.5 | SVD works best with low CFG (2–3) |
| Sampler | euler / karras | 20 steps |
| Output Frame Rate | 8 FPS | Adjustable in VHS_VideoCombine node |

---

## 🎛️ Tuning Guide

### Motion Amount
- **Low motion** (subtle breathing, gentle sway): Motion Bucket ID `50–80`
- **Medium motion** (moderate movement): Motion Bucket ID `100–140`
- **High motion** (dramatic action): Motion Bucket ID `150–200`

### Image Fidelity
- **Stay close to source**: Augmentation Level `0.0–0.02`
- **Allow creative deviation**: Augmentation Level `0.05–0.1`

---

## 💻 Hardware Requirements

| | Spec |
|---|---|
| Minimum VRAM | 8 GB |
| Recommended VRAM | 12 GB+ |

---

## 📸 Example

<!-- Add screenshots or GIFs of example outputs here -->
<!-- ![Example Output](assets/example_output.gif) -->

---

## 🚀 Usage

1. Download the required model and place it in your ComfyUI `models/checkpoints/` folder
2. Install VideoHelperSuite via ComfyUI Manager
3. Drag `svd_img2vid_workflow.json` into ComfyUI
4. Load your input image in the LoadImage node
5. Adjust Motion Bucket ID and Augmentation Level to taste
6. Click **Queue Prompt**
