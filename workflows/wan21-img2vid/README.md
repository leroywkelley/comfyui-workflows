# Wan 2.1 img2vid Workflow (14B High)

Generate text-guided video from a still image using **Wan 2.1 Image-to-Video 14B** (high/full version). Unlike SVD, this workflow supports **full positive and negative text prompts** for creative control.

---

## 🎬 Pipeline

```
Load Image + Text Prompts → Wan Image to Video Conditioning → KSampler → VAE Decode → MP4 Output
```

---

## 📦 Required Models

| File | Location | Size | Source |
|------|----------|------|--------|
| `wan2.1_i2v_720p_14B_fp8_e4m3fn.safetensors` | `models/unet/` | ~14 GB | [HuggingFace](https://huggingface.co/Wan-AI/Wan2.1-I2V-14B-720P) |
| `clip_l.safetensors` | `models/clip/` | ~250 MB | Included with most SD setups |
| `t5xxl_fp8_e4m3fn.safetensors` | `models/clip/` | ~5 GB | [HuggingFace](https://huggingface.co/comfyanonymous/flux_text_encoders) |
| `wan_2.1_vae.safetensors` | `models/vae/` | ~250 MB | [HuggingFace](https://huggingface.co/Wan-AI/Wan2.1-I2V-14B-720P) |

## 🔌 Required Custom Nodes

- [VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) — for MP4 video export

---

## ⚙️ Default Settings

| Parameter | Value | Notes |
|-----------|-------|-------|
| Resolution | 832 × 480 | Balance of quality and VRAM. Up to 1280×720 on 24GB+ |
| Video Frames | 81 | ~5 seconds at 16fps |
| CFG Scale | 5.0 | Sweet spot is 3–7 |
| Sampler | uni_pc_bh2 / simple | 30 steps |
| Output Frame Rate | 16 FPS | Adjustable in VHS_VideoCombine node |
| Image Strength | 1.0 | How much the input image influences output |

---

## 📝 Prompting Guide

### Positive Prompt
Describe the motion, camera, and style you want:
```
A cinematic slow motion video. The camera gently pushes forward.
Smooth natural motion with soft lighting. High quality, detailed, 4k.
```

**Effective keywords:**
- **Camera motion:** "camera pans left", "dolly zoom", "aerial shot", "tracking shot"
- **Subject motion:** "hair blowing in wind", "water flowing", "walking forward"
- **Style:** "cinematic", "slow motion", "timelapse", "dreamy"
- **Quality:** "high quality", "detailed", "4k", "professional"

### Negative Prompt
Pre-filled with common quality negatives:
```
blurry, low quality, distorted, deformed, watermark, text,
static, jittery, flickering, ugly, worst quality
```

---

## 🎛️ Tuning Guide

### Frame Count vs VRAM
| Frames | Duration (16fps) | VRAM Needed |
|--------|------------------|-------------|
| 33 | ~2 sec | ~12 GB |
| 49 | ~3 sec | ~16 GB |
| 81 | ~5 sec | ~20 GB |

### Resolution vs VRAM
| Resolution | VRAM Needed |
|------------|-------------|
| 640 × 384 | ~12 GB |
| 832 × 480 | ~16 GB |
| 1280 × 720 | ~24 GB |

### Image Strength
- **1.0** — Strong adherence to input image (default)
- **0.5–0.8** — More creative freedom, looser composition

---

## 💻 Hardware Requirements

| | Spec |
|---|---|
| Minimum VRAM | 16 GB |
| Recommended VRAM | 24 GB |

---

## 📸 Example

<!-- Add screenshots or GIFs of example outputs here -->
<!-- ![Example Output](assets/example_output.gif) -->

---

## 🚀 Usage

1. Download all required models and place them in the correct ComfyUI folders
2. Install VideoHelperSuite via ComfyUI Manager
3. Drag `wan21_i2v_workflow.json` into ComfyUI
4. Load your input image
5. Write your positive prompt describing the desired motion and style
6. Adjust frame count and resolution based on your available VRAM
7. Click **Queue Prompt**
