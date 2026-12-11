# VoxCPM2 TTS & Custom Fine-Tuning (Full SFT + LoRA) — Anti-AI B2B Edition

Repository ini berisi notebook Google Colab siap pakai untuk menghasilkan Voice Over **Bahasa Indonesia 48 kHz yang alami seperti manusia asli** untuk kebutuhan video bisnis B2B.

## Buka Langsung di Google Colab

| Notebook | Kegunaan | GPU | Link |
| :--- | :--- | :--- | :--- |
| **VoxCPM2 TTS Studio** | Voice Cloning (`reference_wav_path` + `prompt_wav_path`), Batch Render 7 Scene, Broadcast Mastering (`-16 LUFS`), & Gradio UI | T4 / L4 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farismnrr/VoxCPM2-TTS-and-LoRA-Custom/blob/main/VoxCPM2_TTS_Studio.ipynb) |
| **VoxCPM2 Full SFT** | Training penuh seluruh bobot 2B (`conf/voxcpm_v2/voxcpm_finetune_all.yaml`), `lr=1e-5`, auto-dataset `FLEURS Speaker 05` / Custom | **A100 (40GB+)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farismnrr/VoxCPM2-TTS-and-LoRA-Custom/blob/main/VoxCPM2_Full_SFT_Finetune.ipynb) |
| **VoxCPM2 LoRA Fine-Tune** | Alternatif hemat VRAM dengan LoRA (`r=32`, `lr=1e-4`) & komparasi checkpoint per 250 step | L4 (24GB) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farismnrr/VoxCPM2-TTS-and-LoRA-Custom/blob/main/VoxCPM2_LoRA_Finetune.ipynb) |

## Model & Dataset Releases (`v1.0-speaker05-lora`)

Model LoRA **Speaker 05 Indonesia (B2B Presenter, step 250)** dan dataset latihnya sudah tersedia di **[GitHub Releases v1.0-speaker05-lora](https://github.com/farismnrr/VoxCPM2-TTS-and-LoRA-Custom/releases/tag/v1.0-speaker05-lora)** — buka `VoxCPM2_TTS_Studio.ipynb` dan langsung jalankan tanpa perlu *retrain*:
- `voxcpm2_lora_speaker05_step250_inference.zip` — Bobot LoRA `step_0000250` siap pakai untuk inferensi (`r=32, alpha=32`)
- `voxcpm2_lora_speaker05_step250_resume_full.zip` — Checkpoint penuh termasuk `optimizer.pth`, `scheduler.pth`, & `train.log` untuk lanjut training
- `dataset_fleurs_speaker05_214clips_36min.tar.gz` — 214 klip bersih Speaker 05 (36,06 menit, 16 kHz mono + `train_rel.jsonl`/`val_rel.jsonl`)
- `v4_speaker05_audio_samples_48khz.zip` — Sampel hasil 48 kHz (`-16 LUFS`) untuk komparasi

## Best Practices: Zero-Shot vs LoRA vs Full SFT

| Metode | Kebutuhan Audio | VRAM Minimum | Learning Rate | Kapan Dipakai |
| :--- | :--- | :--- | :--- | :--- |
| **Zero-Shot Ultimate Cloning** | 5–15 detik bersih + transkrip | ~8–16 GB (T4) | — | Tes cepat & kloning instan tanpa training |
| **LoRA Fine-Tuning** | 5–15 menit single-speaker | ~20 GB (L4) | `1e-4` (`0.0001`) | Suara khusus hemat biaya & anti-overfit |
| **Full Fine-Tuning (SFT)** | 15–60+ menit (resmi 1+ jam) | ~40 GB (A100) | `1e-5` (`0.00001`) | Adaptasi maksimal seluruh model (timbre + aksen Indonesia) |

## Catatan Penting Teknis
1. **Jangan cek `inspect.signature(model.generate)`** — `VoxCPM.generate` membungkus argumen lewat `**kwargs`, sehingga `reference_wav_path`, `prompt_wav_path`, dan `prompt_text` harus dikirim langsung.
2. **Sample Rate Training:** `sample_rate: 16000` (input AudioVAE encoder) dan `out_sample_rate: 48000` (output).
3. **Inferensi Natural Anti-AI:** Gunakan `cfg_value=1.6`, `inference_timesteps=25`, lalu mastering `-16 LUFS` (`highpass 80 Hz` + EQ hangat).
4. **Lisensi & Atribusi:** Model `openbmb/VoxCPM2` berlisensi Apache-2.0. Jika memakai referensi suara `google/fleurs` (CC-BY-4.0), cantumkan atribusi: *"Audio reference adapted from Google FLEURS dataset (CC BY 4.0)"*.
