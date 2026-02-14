# 🎨 ComfyUI Workflows Collection

A curated collection of production-ready ComfyUI workflows for image generation and video synthesis.

---

## 📋 Workflows

| Workflow | Type | Description | Model |
|----------|------|-------------|-------|
| [SVD img2vid](workflows/svd-img2vid/) | Image → Video | Animate a still image using Stable Video Diffusion | SVD XT 1.1 |
| [Wan 2.1 img2vid](workflows/wan21-img2vid/) | Image → Video | Text-guided video generation from an image | Wan 2.1 14B |
| [SDXL txt2img](workflows/sdxl-txt2img/) | Text → Image | Generate images from text prompts | SDXL 1.0 |
| [SDXL img2img](workflows/sdxl-img2img/) | Image → Image | Transform images with text-guided style transfer | SDXL 1.0 |

---

## 🚀 Getting Started

### Prerequisites

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) installed and running
- [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager) (recommended for installing custom nodes)
- [VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) (required for video workflows)

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/comfyui-workflows.git
   ```

2. Download the required models for the workflow(s) you want to use. See each workflow's README for specific model requirements.

3. Drag and drop the `.json` workflow file into your ComfyUI canvas.

---

## 📁 Repository Structure

```
comfyui-workflows/
├── README.md
├── .gitignore
├── workflows/
│   ├── svd-img2vid/
│   │   ├── README.md
│   │   ├── svd_img2vid_workflow.json
│   │   └── assets/
│   ├── wan21-img2vid/
│   │   ├── README.md
│   │   ├── wan21_i2v_workflow.json
│   │   └── assets/
│   ├── sdxl-txt2img/
│   │   ├── README.md
│   │   ├── sdxl_txt2img_workflow.json
│   │   └── assets/
│   └── sdxl-img2img/
│       ├── README.md
│       ├── sdxl_img2img_workflow.json
│       └── assets/
```

---

## 🖥️ Hardware Recommendations

| Workflow | Min VRAM | Recommended VRAM |
|----------|----------|------------------|
| SVD img2vid | 8 GB | 12 GB+ |
| Wan 2.1 img2vid | 16 GB | 24 GB |
| SDXL txt2img | 8 GB | 12 GB+ |
| SDXL img2img | 8 GB | 12 GB+ |

---

## 🤝 Contributing

1. Fork this repository
2. Create a feature branch (`git checkout -b workflow/new-workflow-name`)
3. Add your workflow following the existing folder structure
4. Include a README with model requirements and settings documentation
5. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
