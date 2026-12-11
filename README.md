# VoxCPM2 TTS & LoRA Custom — Anti-AI B2B Edition

Repository ini berisi notebook Google Colab siap pakai untuk menghasilkan Voice Over **Bahasa Indonesia yang terdengar alami seperti manusia asli** (bebas kesan AI/robotik) untuk kebutuhan video bisnis B2B.

## Buka Langsung di Google Colab

| Notebook | Kegunaan | Link |
| :--- | :--- | :--- |
| **VoxCPM2 TTS Studio** | Inferensi natural (`cfg=1.6`, `steps=25`), Batch Render 7 Scene Monitoring Gardu, Broadcast Mastering (`-16 LUFS`), & Gradio UI | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farismnrr/VoxCPM2-TTS-and-LoRA-Custom/blob/main/VoxCPM2_TTS_Studio.ipynb) |
| **VoxCPM2 LoRA Fine-Tune** | Auto-prepare dataset (`faster-whisper` + padding napas), training LoRA (`sample_rate: 16000`), & komparasi checkpoint per 250 step | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farismnrr/VoxCPM2-TTS-and-LoRA-Custom/blob/main/VoxCPM2_LoRA_Finetune.ipynb) |

## Ringkasan Rahasia Agar Tidak Terdengar Seperti AI
1. **Dataset Bersih & Ekspresif (5–15 menit):** Rekam suara manusia asli di ruangan kedap/minim gema dengan intonasi bercerita (ada koma, titik, nada tanya), bukan membaca datar.
2. **Jangan Overfit:** Bandingkan checkpoint step `250`, `500`, `750`, dan `1000` di sel terakhir `VoxCPM2_LoRA_Finetune.ipynb` — biasanya step `500–750` paling manusiawi.
3. **Parameter Inferensi Natural:** Gunakan `CFG_VALUE = 1.6` (bukan 2.0+) dan `INFERENCE_TIMESTEPS = 25` (bukan 10) agar intonasi dan jeda napas mulus.
4. **Broadcast Mastering:** Gunakan fitur mastering bawaan (`-16 LUFS`, HPF 80 Hz, EQ hangat) agar suara setara rekaman studio.
