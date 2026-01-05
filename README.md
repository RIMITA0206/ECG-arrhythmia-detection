ECG Arrhythmia Detection using MIT-BIH Database

🔍 Binary arrhythmia detection from single-lead ECG signals with a clinical focus on sensitivity (recall).

This project implements an end-to-end ECG signal processing and machine learning pipeline to detect abnormal heartbeats using the MIT-BIH Arrhythmia Database.
The work emphasizes realistic medical evaluation, record-wise data splitting, and clinically meaningful metrics such as abnormal-beat recall.

📌 Problem Statement

Early detection of cardiac arrhythmias from ECG signals is critical for patient safety.
However:

ECG signals are noisy and non-stationary

Arrhythmia datasets are highly imbalanced

Missing abnormal beats (false negatives) is clinically more dangerous than false alarms

Objective

Binary classification: Normal vs Arrhythmia

Primary metric: Recall (Sensitivity) for abnormal beats

Secondary goal: Control false positives via threshold tuning

🗂 Dataset

Source: MIT-BIH Arrhythmia Database (PhysioNet)

Records used: 48 patient recordings (IDs 100–234)

Sampling rate: 360 Hz

Lead used: MLII (single-lead ECG)

Beat types analyzed:

N – Normal

A – Atrial premature beats

V – Ventricular premature beats

⚠️ Note:
Raw PhysioNet data is not included in this repository.
Please download it from:
👉 https://physionet.org/content/mitdb/1.0.0/

⚙️ Methodology Pipeline

Raw ECG → Filtering → Beat Segmentation → Feature Extraction → Classification

1. Preprocessing

Bandpass filter: 0.5–40 Hz

Notch filter: 50 Hz

Noise and baseline wander removal

2. Beat Segmentation

R-peak centered window:

0.25 s before + 0.45 s after

252 samples per beat

3. Feature Extraction

Waveform features: Raw beat morphology (252 samples)

RR-interval features (rhythm context):

RR_prev

RR_next

RR_ratio

Heart rate

4. Data Split

Record-wise split (prevents patient-level data leakage)

Train: 38 records

Test: 10 records

🤖 Models Evaluated

Logistic Regression

Waveform only (baseline)

Waveform + RR features

Random Forest

Non-linear model on waveform + RR features

Threshold tuning

Adjust decision threshold to meet clinical recall targets

📊 Key Results (Abnormal Class)

| Model Variant                       | Recall         | F1-Score |
| ----------------------------------- | -------------- | -------- |
| Logistic Regression (waveform only) | ~0.45          | ~0.53    |
| + RR Features                       | ~0.56          | ~0.62    |
| + Threshold Tuning                  | ~0.70          | ~0.63    |
| Random Forest (tuned)               | ~0.70–0.80     | ~0.62    |

✔️ RR-interval features significantly improve sensitivity
✔️ Threshold tuning enables clinical recall–false alarm trade-offs
✔️ Non-linear models improve recall without exploding false positives

🔍 Error Analysis & Insights

Most missed arrhythmias are Atrial (A) beats

Ventricular (V) beats are detected more reliably

A-beats are difficult because:

Morphology resembles normal sinus rhythm

Abnormality lies mainly in timing, not shape

Key Takeaways

Rhythm context (RR features) is critical

Threshold tuning is essential in medical ML

Single-beat models reach a performance ceiling

Future work: Temporal / sequence-based models (LSTM, Transformers)

🏥 Clinical Relevance

Suitable for screening systems

High sensitivity with clinician-in-the-loop review

Aligns with real-world medical device evaluation practices

👤 Author

Rimita Dey
Biomedical AI / Computer Vision Engineer
🔗 LinkedIn: https://www.linkedin.com/in/rimita-dey-087b08221/

🔗 GitHub: https://github.com/RIMITA0206


