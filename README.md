<img src="./assets/harrison.svg" width="100%" alt="Harrison · Medical AI and computer vision">

**English** · [简体中文](https://github.com/ccchj1128/ccchj1128/blob/main/README.zh-CN.md)

I work on medical image analysis, from 3D scans to microscopy.

**When a model gets the answer right, is it looking in the right place?**

### Research interests

- **Vision and language** — I study whether a model can answer a question about a scan and outline the region that supports its answer.
- **Computational pathology** — I build tools that let a reviewer trace a measurement back to the tissue boundary it came from.
- **Segmentation** — I look for small structures that models miss even when their overall scores look good.

<details>
<summary><strong>A visual example</strong> · Two predictions, the same score, different mistakes</summary>

<br>
<img src="./assets/overlap.svg" width="100%" alt="A misses a small square. B misses four pixels along a larger square’s edge. Both score 94.7% Dice.">

The reference contains two squares. Teal marks the pixels each prediction found. The striped cells show what it missed.

**A** misses the entire small square. **B** keeps both squares but cuts into the lower edge of the larger one. Each finds 36 of 40 pixels with no extra pixels, so both get the same Dice overlap score of **94.7%**.

If the goal is to find every structure, I’d also count how many were detected. A found one of two. B found both.

</details>

### Tools I use

`Python` `PyTorch` `NumPy` `SimpleITK` `Linux` `Git`

Outside of research, I write software for jazz guitar practice and synthesizer sound design.
