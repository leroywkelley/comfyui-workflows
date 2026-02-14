# SDXL Image-to-Image Workflow

Transform existing images with text-guided style transfer and modifications using **Stable Diffusion XL**. The **denoise strength** controls how much the output deviates from your input image.

---

## 🎬 Pipeline

```
Load Image → VAE Encode → KSampler (with text prompts) → VAE Decode → Save + Preview
```

---

## 📦 Required Models

| File | Location | Size | Source |
|------|----------|------|--------|
| `sd_xl_base_1.0.safetensors` | `models/checkpoints/` | ~6.5 GB | [Stability AI - HuggingFace](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |

> 💡 You can swap the base checkpoint for any SDXL-compatible model such as RealVisXL, Juggernaut XL, DreamShaper XL, etc.

## 🔌 Required Custom Nodes

None required. Optional: `ImageCompare` node for before/after comparison (muted by default).

---

## ⚙️ Default Settings

| Parameter | Value | Notes |
|-----------|-------|-------|
| CFG Scale | 7.0 | Standard starting point (4–10 range) |
| Denoise | 0.65 | **Key control** — how much to change the image |
| Sampler | euler / normal | 25 steps |
| Seed | randomize | Switch to "fixed" to reproduce results |

---

## 🎛️ Denoise Strength Guide

This is the most important setting in img2img. It controls the balance between your original image and the prompt.

| Denoise | Effect | Best For |
|---------|--------|----------|
| 0.1–0.3 | Subtle | Light color correction, minor style adjustments, fixing small details |
| 0.4–0.6 | Moderate | Style transfer while keeping composition, enhancing AI images |
| 0.65–0.8 | Strong | Heavy restyling, significant changes while keeping general layout |
| 0.9–1.0 | Near-full | Almost complete regeneration, only vague structure remains |

---

## 📝 Prompting Guide

### Key Principle
Your prompt should describe **what you want the output to look like**, not what the input image is.

### Example Use Cases

**Style Transfer:**
- Input: A photograph of a city street
- Prompt: `"Oil painting of a city street, impressionist style, thick brushstrokes, vibrant warm colors, masterpiece"`
- Denoise: `0.5–0.7`

**Photo Enhancement:**
- Input: A slightly dull landscape photo
- Prompt: `"Stunning landscape photography, golden hour lighting, vivid colors, sharp details, professional, 8k"`
- Denoise: `0.2–0.4`

**Character Restyling:**
- Input: A portrait photo
- Prompt: `"Anime style portrait, studio ghibli, soft colors, detailed eyes, beautiful"`
- Denoise: `0.6–0.8`

**Fixing AI Images:**
- Input: A previous AI-generated image with small artifacts
- Prompt: Same or similar prompt used to generate the original
- Denoise: `0.15–0.3`

### Negative Prompt
Pre-filled with common quality negatives:
```
blurry, low quality, distorted, deformed, watermark, text, ugly,
worst quality, low resolution, jpeg artifacts
```

---

## 🔄 Before/After Comparison

This workflow includes a muted `ImageCompare` node group on the right side. To use it:

1. Right-click the muted nodes and select **Unmute**
2. Load the same input image in the comparison LoadImage node
3. Run the workflow — the ImageCompare node will show a side-by-side view

> Requires the `ImageCompare` custom node. Install via ComfyUI Manager if needed.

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
2. Drag `sdxl_img2img_workflow.json` into ComfyUI
3. Load your input image in the LoadImage node
4. Write your positive prompt describing the desired output style
5. **Set your denoise strength** — start at 0.5 and adjust up/down
6. Click **Queue Prompt**
