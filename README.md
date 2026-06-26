# 🎙️ Whisper Audio Analysis

> Explore how OpenAI Whisper transcribes speech and visualizes cross-attention between audio and generated text.

This project demonstrates automatic speech recognition (ASR) using **OpenAI Whisper** and provides an in-depth look at how the model aligns spoken audio with transcribed text using **cross-attention** and **Dynamic Time Warping (DTW)**.

It is designed for developers, researchers, and students interested in understanding the internal workings of Whisper beyond simple transcription.

---

## ✨ Features

* 🎧 Speech-to-Text using OpenAI Whisper
* 📝 Automatic transcription of audio files
* 📊 Audio spectrogram visualization
* 🧠 Cross-attention extraction from Whisper
* 🔍 Token-to-audio alignment
* 📈 Dynamic Time Warping (DTW) visualization
* ⚡ PyTorch hook-based attention analysis
* 📓 Interactive Jupyter Notebook

---

## Demo Workflow

```text
Audio File
     │
     ▼
OpenAI Whisper
     │
     ▼
Speech Transcription
     │
     ▼
Cross-Attention Extraction
     │
     ▼
Dynamic Time Warping
     │
     ▼
Word-to-Audio Alignment
     │
     ▼
Visualization
```

---

## Technologies Used

* Python
* OpenAI Whisper
* PyTorch
* NumPy
* Matplotlib
* DTW-Python
* FFmpeg
* Jupyter Notebook

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/whisper-audio-analysis.git

cd whisper-audio-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

If FFmpeg is not installed, install it first.

---

## Usage

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
whisper-audio-analysis.ipynb
```

Run all cells to:

* Load the Whisper model
* Download or load an audio file
* Generate transcription
* Visualize attention maps
* Analyze word alignment

---

## Project Highlights

* Understand how Whisper attends to different parts of an audio signal.
* Learn how transformer attention contributes to transcription quality.
* Visualize token alignment using Dynamic Time Warping.
* Inspect intermediate model outputs for research and experimentation.

---

## Repository Structure

```text
.
├── whisper-audio-analysis.ipynb
├── README.md
├── requirements.txt
└── sample_audio/
```

---

## Use Cases

* Speech Recognition Research
* Transformer Model Visualization
* AI Education
* Audio Processing
* NLP & ASR Experiments

---

## Future Improvements

* Support larger Whisper models
* Real-time audio transcription
* Speaker diarization
* Multilingual alignment
* Interactive attention visualizations
* Export attention maps as images

---

## License

MIT License

---

## Acknowledgements

* OpenAI Whisper
* PyTorch
* DTW-Python
* FFmpeg

---

## ⭐ Support

If you found this project useful, consider giving it a **Star** on GitHub. It helps others discover the project and supports future development.
