🎙️ Speaker Detection and Timestamping Tool
Speaker Diarization for Hindi & Bhojpuri Audio
📌 Project Overview

This project implements an end-to-end speaker diarization system that identifies who spoke when in conversational audio.
The system is specifically adapted and evaluated for Indian languages (Hindi & Bhojpuri), where speaker overlap, dialectal variation, and informal speech patterns pose significant challenges.

The project was developed as part of OJT in AI & Advanced System Development.

🎯 Objectives

Perform speaker diarization on Hindi and Bhojpuri audio
Adapt a pretrained diarization model for regional languages
Create a custom manually annotated dataset
Evaluate performance using Diarization Error Rate (DER)

🧠 Key Features

Multi-speaker detection
Speaker-wise start–end timestamps
Support for Hindi & Bhojpuri audio
Manual RTTM-based ground truth annotation
Quantitative evaluation using DER
Simple Streamlit-based UI for demonstration

🏗️ System Architecture

The diarization pipeline follows these steps:
Audio Input
   ↓
Speech Activity Detection
   ↓
Speaker Segmentation (PyAnnote)
   ↓
Speaker Embedding Extraction (ECAPA)
   ↓
Agglomerative Hierarchical Clustering
   ↓
Speaker Labels + Timestamps
   ↓
Evaluation using DER

📂 Dataset

Languages: Hindi & Bhojpuri
Type: Multi-speaker conversational audio
Total audio files: 89
Annotation format: RTTM (Rich Transcription Time Marked)
Split: Train / Development / Test

All RTTM files were manually annotated to ensure reliable ground truth.

🛠️ Tools & Technologies Used
Tool / Technology	Purpose
Python	Core programming language
PyTorch & PyTorch Lightning	Model training and fine-tuning
PyAnnote Audio	Speaker diarization pipeline
SpeechBrain (ECAPA)	Speaker embedding extraction
Torchaudio	Audio processing
RTTM Format	Manual speaker annotation
pyannote.metrics	DER computation
TensorBoard	Training visualization
Streamlit	User interface
Matplotlib / Pandas	Analysis and visualization

📊 Model Training & Fine-Tuning

Used a pretrained speaker segmentation model
Fine-tuned on Hindi & Bhojpuri RTTM annotations
Training performed using PyTorch Lightning
Focused on segmentation adaptation, not training from scratch
Multiple training runs were tracked using Lightning versioning (lightning_logs/version_x).

📈 Evaluation
Evaluation Metric: Diarization Error Rate (DER)
Total annotated speech: 230 seconds
Correct speech detection: ~89%
Missed speech: ~11%
Overall DER: ~59%

The relatively high DER highlights the challenges of:
Overlapping speech
Background noise
Regional language variations

🧪 Results & Analysis
The system successfully generates speaker-wise timestamps
Performance drops in noisy and overlapping conditions
Results emphasize the need for larger regional datasets
Nisha Sinha [@nishasinha9584@gmail.com]

📄 License

This project is intended for academic and research purposes.
