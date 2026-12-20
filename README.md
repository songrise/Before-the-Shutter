# [![Before the Shutter: Aesthetic and Actionable Portrait Photography Planning](Fig/cover.jpg)](https://arxiv.org/abs/2605.30318)

<p align="center">
  <strong>Ruixiang Jiang</strong> &nbsp; · &nbsp; <strong>Chang Wen Chen</strong><br>
  The Hong Kong Polytechnic University
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2605.30318"><strong>Paper</strong></a> ·
  <a href="https://arxiv.org/pdf/2605.30318"><strong>PDF</strong></a> ·
  <a href="https://physbooth.github.io/"><strong>PhysBooth</strong></a> ·
  <a href="https://github.com/songrise/PhysBooth"><strong>SDK</strong></a> ·
  <a href="https://huggingface.co/datasets/Ruixiang/PhysBooth"><strong>Scenes</strong></a>
</p>

**How do you photograph “urban solitude” on a busy street?** In the cover portrait, the subject leans against a railing while a quarter-second exposure turns passing traffic into streaks of light.

Before the Shutter turns a creative brief into a plan a photographer can carry out. An agent directs the subject, tries camera positions, shapes the light and sets exposure. It compares the results in the viewfinder before committing to a shot.

## “Touching the pagoda”

Could someone standing in the street appear to touch the top of a distant pagoda? The planner asks the subject to raise one hand, then looks for the camera angle that brings the fingertip and spire together.

![Three simulated portraits. The one-pass plan misses the spire. Without the lighting stage the sky washes out. The full plan aligns hand and spire while preserving cloud detail.](Fig/pagoda.jpg)

**A** · The hand misses the spire. **B** · The alignment works, but exposing for the face washes out the sky. **C** · The planner protects the highlights and adds soft fill to the subject.

## Three ways to shape a portrait

![Simulated portraits of a punch with radial motion trails, a figure in a dark corridor and a silhouette framed by a Ferris wheel.](Fig/portraits.jpg)

- **01 · Motion.** The lens zooms from 31 to 35 mm during the exposure. A rear-curtain flash freezes the fist against the streaking trees.
- **02 · Low-key light.** A low camera angle makes the figure loom overhead. Key and rim lights pick out the face and shoulders in the dark corridor.
- **03 · Silhouette.** The planner exposes for dusk and places a black flag to keep reflected light off the subject.

[Full comparison with baselines](Fig/comparison.jpg) · [Original teaser](Fig/fig_teaser.jpg)

## How the planner chooses a shot

The **Photographic Scene Graph** records where objects appear, how they are lit and how the photographer wants them to relate. Once the hand lines up with the spire, the agent can preserve that alignment while deciding how to light the face.

![The planner links observed and intended relationships, takes photographic actions, and receives viewfinder images and meter readings. The judge compares the results with saved candidates.](Fig/planning.svg)

**Aesthetic-Guided Comparative Planning** lets the agent try a change without losing a strong composition. A judge compares the new view with saved alternatives. The planner can keep the change, refine it or return to an earlier checkpoint.

## From simulation to a real camera

We evaluated **80 tasks across 34 scenes** in PhysBooth. For **eight real-world tasks** in four locations, a photographer followed the agent’s directions with a Sony α7 II and sent back live views, RAW photographs and camera settings.

Viewers chose our photograph over each alternative at the following rates.

| Unstructured Planner | Greedy | One-Pass |
| :---: | :---: | :---: |
| **63.64%** | **66.87%** | **82.24%** |

## PhysBooth

[![Explore PhysBooth scenes in 360 degrees, from Brooklyn and Kyoto to Hong Kong at night.](Fig/scenes.jpg)](https://physbooth.github.io/scenes/)

[PhysBooth](https://physbooth.github.io/) is the photography simulator we built for this research. The public release expands the library to **50 radiometrically calibrated scenes**. The Python SDK lets researchers test their own agents with simulated cameras, lenses and lighting.

**[Simulator on GitHub](https://github.com/songrise/PhysBooth)** · [Quick Start](https://physbooth.github.io/quickstart/) · [PyPI](https://pypi.org/project/physbooth/) · [Hugging Face](https://huggingface.co/datasets/Ruixiang/PhysBooth) · [360° Viewer](https://physbooth.github.io/scenes/)

## Citation

```bibtex
@article{jiang2026before,
  title   = {Before the Shutter: Aesthetic and Actionable Portrait Photography Planning},
  author  = {Jiang, Ruixiang and Chen, Chang Wen},
  journal = {arXiv preprint arXiv:2605.30318},
  year    = {2026}
}
```
