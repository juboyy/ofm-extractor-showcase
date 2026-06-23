# 🧾 OFM Extractor — AI OCR for Brazilian Fiscal Documents

![Accuracy](https://img.shields.io/badge/accuracy-99%25-success)
![Vision](https://img.shields.io/badge/vision-Llama%203.2%20%7C%20Claude-blue)
![OCR](https://img.shields.io/badge/OCR-Tesseract%20pt--BR-green)

> **Case study / showcase.** Public code is linked below; this page is the project write-up.

Reads **Brazilian fiscal documents (*notas fiscais*) from across the country at 99% accuracy**, replacing manual data entry.

---

## ❓ Problem

High-volume manual data entry of Brazilian fiscal documents is slow, costly and error-prone — and the documents vary widely in layout and scan quality.

## 💡 Solution

A **vision-first extraction pipeline** with an OCR safety net:

- **Llama 3.2 Vision (Groq)** / **Claude vision** for primary structured extraction
- **Tesseract OCR (pt-BR)** as fallback
- **OpenCV** pre-processing (deskew, denoise, threshold)
- **WER (word-error-rate, via `jiwer`)** to measure extraction accuracy objectively

## 📊 Results

- **99%** extraction accuracy (WER-measured)
- Deployed as a live app and run across client + internal operations

## 🔗 Live & code

- **Live app:** https://ofmtesseract.streamlit.app
- **Code (public):** [`tesseract-AI`](https://github.com/juboyy/tesseract-AI) · [`invoice-extractor`](https://github.com/juboyy/invoice-extractor)

## 🛠️ Tech

Python · Groq (Llama 3.2 Vision) · Anthropic Claude · Tesseract (pt-BR) · OpenCV · Streamlit · jiwer.
