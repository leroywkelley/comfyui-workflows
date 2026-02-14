# SDXL Text-to-Image Workflow

Generate high-quality images from text prompts using **Stable Diffusion XL 1.0**.

---

## 🎬 Pipeline

```
Load Checkpoint → Positive/Negative Prompts → KSampler → VAE Decode → Save + Preview
```

---

## 📦 Required Models

| File | Location | Size | Source |
|------|----------|------|--------|
| `sd_xl_base_1.0.safetensors` | `models/checkpoints/` | ~6.5 GB | [Stability AI - HuggingFace](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |

> 💡 You can swap the base checkpoint for any SDXL-compatible model such as RealVisXL, Juggernaut XL, DreamShaper XL, etc.

## 🔌 Required Custom Nodes

None — this workflow uses only built-in ComfyUI nodes.

---

## ⚙️ Default Settings

| Parameter | Value | Notes |
|-----------|-------|-------|
| Resolution | 1024 × 1024 | SDXL native resolution |
| CFG Scale | 7.0 | Standard starting point (4–10 range) |
| Sampler | euler / normal | 25 steps |
| Seed | randomize | Switch to "fixed" to reproduce results |
| Batch Size | 1 | Increase to generate multiple images per run |

### Supported SDXL Resolutions
| Aspect Ratio | Resolution |
|--------------|------------|
| 1:1 | 1024 × 1024 |
| 4:3 | 1152 × 896 |
| 3:4 | 896 × 1152 |
| 3:2 | 1216 × 832 |
| 2:3 | 832 × 1216 |
| 16:9 | 1344 × 768 |
| 9:16 | 768 × 1344 |

---

## 📝 Prompting Guide

### Positive Prompt
SDXL handles natural language well. Be descriptive about your subject, setting, lighting, and style:
```
A majestic mountain landscape at golden hour, dramatic clouds,
pristine lake reflection, ultra detailed, cinematic lighting, 8k, masterpiece
```

**Effective keywords:**
- **Quality:** "masterpiece", "8k", "ultra detailed", "professional photography"
- **Lighting:** "cinematic lighting", "golden hour", "dramatic shadows", "studio lighting"
- **Style:** "oil painting", "watercolor", "photorealistic", "anime", "concept art"
- **Camera:** "wide angle", "close-up", "macro", "depth of field", "bokeh"

### Negative Prompt
Pre-filled with common quality negatives:
```
blurry, low quality, distorted, deformed, watermark, text, ugly,
worst quality, low resolution, oversaturated, cropped, out of frame, jpeg artifacts
```

---

## 🎛️ Tuning Guide

### CFG Scale
- **4–6** — More creative, dreamy, looser interpretation of prompt
- **7–8** — Balanced (default)
- **9–12** — Tighter prompt adherence, may become oversaturated

### Sampler & Steps
| Sampler | Steps | Notes |
|---------|-------|-------|
| euler | 20–30 | Fast, good general purpose |
| dpmpp_2m | 20–30 | High quality, popular choice |
| dpmpp_sde | 25–35 | Excellent detail, slightly slower |

---

## 💻 Hardware Requirements

| | Spec |
|---|---|
| Minimum VRAM | 8 GB |
| Recommended VRAM | 12 GB+ |

---

## 📸 Example

<!-- Add screenshots or GIFs of example outputs here -->
<!-- ![Example Output](assets/example_output.png) -->

---

## 🚀 Usage

1. Download an SDXL checkpoint and place it in `models/checkpoints/`
2. Drag `sdxl_txt2img_workflow.json` into ComfyUI
3. Write your positive and negative prompts
4. Choose your resolution in the EmptyLatentImage node
5. Click **Queue Prompt**
