# Tutorial 06 — Denoising Diffusion Probabilistic Models (DDPM)
## How Neural Networks Learn to Generate Images by Reversing Chaos

**University of Hertfordshire | MLNN Assignment 2025**  
**Colour theme:** Slate Blue (`#4A6FA5`) / Burnt Orange (`#C8622A`)  
**GitHub:** https://github.com/yourusername/ml-tutorials/tree/main/tutorial-06

---

## Overview

This tutorial covers Denoising Diffusion Probabilistic Models (DDPMs) — the architecture that powers
Stable Diffusion, DALL-E 2 and Imagen. Topics include:

- The forward noising process and closed-form reparameterisation
- Cosine vs linear noise schedules
- The DDPM training objective (MSE on predicted noise)
- U-Net architecture with timestep embeddings and skip connections
- The reverse sampling loop (1000-step and DDIM 50-step)
- Comparison with GANs and VAEs using FID scores
- Latent Diffusion Models (Stable Diffusion) and classifier-free guidance

---

## Files

| File | Description |
|------|-------------|
| `tutorial_06_ddpm.ipynb` | Main Jupyter notebook — all code, figures, and explanations |
| `tutorial_06_ddpm.docx`  | Word document — under 2000 words, 5 embedded figures |
| `README.md`              | This file |
| `LICENSE`                | MIT Licence |
| `fig1_forward_process.png`   | Noise schedule comparison — line + bar chart |
| `fig2_training_dynamics.png` | Training loss curve + objective flow diagram |
| `fig3_unet_architecture.png` | U-Net encoder-decoder diagram |
| `fig4_model_comparison.png`  | FID bar chart + quality/speed scatter plot |
| `fig5_reverse_diffusion.png` | Simulated reverse diffusion strip |

---

## How to Run

### Prerequisites

```bash
pip install numpy matplotlib torch torchvision jupyter
```

> **Note:** Full DDPM training on CIFAR-10 requires a GPU and ~4–8 hours. The notebook uses
> lightweight simulations and pre-computed values so all cells run in under 2 minutes on CPU.

### Launch

```bash
jupyter notebook tutorial_06_ddpm.ipynb
```

Run all cells top to bottom (`Kernel → Restart & Run All`). All 5 figures will be generated and
saved as `.png` files in the same directory.

### Expected Outputs

All five figures are saved automatically:

```
fig1_forward_process.png
fig2_training_dynamics.png
fig3_unet_architecture.png
fig4_model_comparison.png
fig5_reverse_diffusion.png
```

---

## Accessibility Notes

This tutorial is designed to meet WCAG 2.1 AA accessibility guidelines:

- **Colourblind-safe palette** — Slate blue (`#4A6FA5`) and burnt orange (`#C8622A`) are
  distinguishable under deuteranopia, protanopia and tritanopia.
- **Hatch patterns on all bar charts** — Information is never conveyed by colour alone.
  Each bar series uses a unique hatch (`xx`, `x`, `//`, `/`, `..`).
- **Distinct marker shapes on scatter plots** — circle `o`, square `s`, triangle `^`,
  diamond `D`, down-triangle `v`, and plus `P` — each series visually distinct without colour.
- **Alt-text captions** — Every figure cell in the notebook prints a full alt-text description
  immediately after the figure.
- **Structured headings** — H1 → H2 → H3 hierarchy throughout the notebook for screen-reader
  navigation.
- **High-contrast text** — All text uses dark (`#1E1E2E`) on light (`#F7F5F2`) background.

---

## References

1. Ho, J., Jain, A. and Abbeel, P. (2020) 'Denoising diffusion probabilistic models', *NeurIPS 2020*. https://arxiv.org/abs/2006.11239
2. Nichol, A. and Dhariwal, P. (2021) 'Improved denoising diffusion probabilistic models', *ICML 2021*. https://arxiv.org/abs/2102.09672
3. Ronneberger, O., Fischer, P. and Brox, T. (2015) 'U-Net: Convolutional networks for biomedical image segmentation', *MICCAI 2015*. https://arxiv.org/abs/1505.04597
4. Rombach, R. et al. (2022) 'High-resolution image synthesis with latent diffusion models', *CVPR 2022*. https://arxiv.org/abs/2112.10752
5. Song, J., Meng, C. and Ermon, S. (2020) 'Denoising diffusion implicit models', *arXiv:2010.02502*. https://arxiv.org/abs/2010.02502
6. Krizhevsky, A. (2009) *Learning multiple layers of features from tiny images*. University of Toronto. https://www.cs.toronto.edu/~kriz/cifar.html

---

**Licence:** MIT — see `LICENSE`
