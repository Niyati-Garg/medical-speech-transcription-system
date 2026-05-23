# Medical Speech Transcription System

An NLP and Automatic Speech Recognition (ASR) based system for transcribing medical audio recordings and evaluating transcription quality using multiple speech recognition models.

---

## Overview

This project processes medical audio recordings of patients describing symptoms and converts them into text using multiple ASR models. The generated transcripts are evaluated using Word Error Rate (WER) and further analyzed for transcription errors and medical keyword extraction.

---

## Features

- Medical audio preprocessing
- Speech-to-text transcription
- Multi-model ASR comparison
- Word Error Rate (WER) evaluation
- Error analysis of generated transcripts
- Medical keyword extraction
- Comparative performance analysis

---

## Models Used

- Whisper
- Wav2Vec2
- Vosk

---

## Tech Stack

- Python
- Transformers
- Librosa
- Pandas
- JiWER
- Google Colab

---

## Workflow

Audio Input  
→ Audio Preprocessing  
→ ASR Model Transcription  
→ WER Evaluation  
→ Error Analysis  
→ Medical Keyword Extraction

---

## Files Included

| File | Description |
|------|-------------|
| `Medical_Speech_Transcription.ipynb` | Main project notebook |
| `Medical_Speech_Transcription_Report.pdf` | Detailed project report |
| `Medical_Speech_Transcription_Outputs.docx` | Sample outputs and evaluation results |
| `requirements.txt` | Required Python libraries |

---

## Evaluation Metrics

- Word Error Rate (WER)
- Word Accuracy
- Missing Word Analysis
- Extra Word Analysis

---

## Dataset

Medical Speech Transcription and Intent Dataset from Kaggle.

---

## Future Improvements

- Real-time transcription support
- Medical entity recognition
- Speaker diarization
- Deployment as a web application

---

## Status

Academic NLP project developed as part of coursework and currently being organized for further improvements and documentation.
