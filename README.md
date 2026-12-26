<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/tidesvc_logo_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/tidesvc_logo_light.svg">
  <img src="docs/tidesvc_logo_light.svg" width="360" alt="TideSVC Logo">
</picture>

# TideSVC

*Single-checkpoint 44.1 kHz bilingual (Mandarin & English) zero-shot singing voice conversion for offline synthesis and low-latency streaming.*

[![arXiv](https://img.shields.io/badge/📄%20arXiv-2612.45736-b31b1b)](https://arxiv.org/abs/2612.45736)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-ABLingss%2FTideSvc-yellow)](https://huggingface.co/ABLingss/TideSvc)
[![ModelScope](https://img.shields.io/badge/🔮%20ModelScope-ABLingsss%2FTideSvc-purple)](https://www.modelscope.cn/models/ABLingsss/TideSvc)
[![Demo Page](https://img.shields.io/badge/🎧%20Audio%20Demo-Live-brightgreen)](https://ablingss.github.io/TideSvc-Demo/)
[![HF Space](https://img.shields.io/badge/🚀%20HF%20Space-Gradio%20Demo-blue)](https://huggingface.co/spaces/ABLingss/TideSvc)
[![License](https://img.shields.io/badge/⚖️%20Code%20License-MIT-green)](LICENSE)

<br><br>
<img src="docs/tidesvc_pixel_banner.gif" width="680" alt="TideSVC Pixel Banner">

</div>

---

## Overview

**TideSVC** is a unified zero-shot bilingual (Mandarin & English) singing voice conversion framework running at 44.1 kHz from a single checkpoint (`TideSVC-1226.pth`).

- **Single Checkpoint, Unified Modes**: Powers both offline file conversion and low-latency real-time streaming from one checkpoint.
- **Flexible `quality` & `speed` Presets**: Both presets work for either offline or streaming inference (`quality` for highest fidelity; `speed` for faster throughput and lower latency).
- **Bilingual Zero-Shot SVC**: Supports unseen Mandarin and English singers with semitone pitch shifting and deterministic seed control.

---

## Getting Started

### 1. Installation

Tested with **Python 3.12** and a **CUDA GPU**:

```bash
git clone https://github.com/ABLingss/TideSvc.git
cd TideSvc
python -m pip install --extra-index-url https://download.pytorch.org/whl/cu128 -r requirements.txt
```

### 2. Download Pretrained Weights

```bash
# Option A: Hugging Face
python -m pip install huggingface_hub
python scripts/download_assets.py --repo-id ABLingss/TideSvc --dest .

# Option B: ModelScope Mirror
# python -m pip install modelscope && modelscope download --model ABLingsss/TideSvc --local_dir .
```

### 3. CLI Inference

```bash
python infer.py \
  --source examples/zh/source.wav \
  --prompt examples/zh/prompt.wav \
  --output output.wav \
  --checkpoint checkpoint/TideSVC-1226.pth \
  --assets-dir assets/hqsvc \
  --preset quality \
  --seed 2026121500 \
  --f0-shift-semitones 0
```

- Switch `examples/zh/` to `examples/en/` to run the bundled English example.
- Switch `--preset quality` to `--preset speed` for faster throughput or lower streaming latency.
- Set `--f0-shift-semitones` (e.g., `+3`, `-6`) for semitone pitch shifting.

### 4. Streaming Python API

```python
from pathlib import Path
from tidesvc.engine.stream_engine import FastPCMStreamingEngineV2
from tidesvc.engine.accel import AccelPCMStreamingEngineV2

common = dict(
    root=Path("assets/hqsvc"), recipe_path=Path("config.json"),
    checkpoint=Path("checkpoint/TideSVC-1226.pth"), device_name="cuda",
    base_seed=2026121500, emit_frames=16, history_frames=144, window_frames=160,
    ola_frames=0, lookahead_frames=8, f0_tail_mode="reflect", f0_slice_frames=260,
    f0_left_ctx=128, content_stretch=0.0, content_tail_mode="reflect",
    denoise_dtype="fp16", steps=10, pair_emit=True,
)
engine = FastPCMStreamingEngineV2(**common)
# Speed preset: AccelPCMStreamingEngineV2(**common, accel=True, low_latency=True)

session = engine.start_session(Path("examples/zh/prompt.wav"), 2026121500)
factor = 2.0 ** (0.0 / 12.0)
for chunk in source_chunks:  # float32 mono, 44.1 kHz
    for out_block in session.push_pcm(chunk, f0_factor=factor):
        consume(out_block)
for out_block in session.flush(f0_factor=factor):
    consume(out_block)
engine.close()
```

---

## Citation

```bibtex
@article{ma2026tidesvc,
  title   = {TideSVC: Disentangled Bilingual Singing Voice Conversion with Pitch-Aware Interaction and Unified Streaming},
  author  = {Ma, Yingzhe and Liang, Yuzhe and Zheng, Qixi and Zhu, Haina and Zhou, Kangwen and Yu, Jianwei and Chen, Xie},
  journal = {arXiv preprint arXiv:2612.45736},
  year    = {2026}
}
```

---

## Acknowledgements & License

- Built upon [HQ-SVC](https://github.com/ShawnPi233/HQ-SVC), [FACodec / Amphion](https://github.com/open-mmlab/Amphion), [RMVPE](https://github.com/Dream-High/RMVPE), and [NSF-HiFiGAN](https://github.com/openvpi/DiffSinger). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Code is released under the [MIT License](LICENSE). Model weights (`TideSVC-1226.pth`) are restricted to **non-commercial academic research use**. Users must obtain lawful authorization and performer consent for source and target voices.
