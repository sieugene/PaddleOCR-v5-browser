# PaddleOCR v5 in Browser – Simple Demo

A minimal single-file HTML demo that runs **PP-OCRv5** (state-of-the-art OCR from PaddleOCR) directly in the browser using **WebAssembly** (no server needed).

### Features
- Upload any image
- Text detection + recognition (Japanese support in this example)
- Auto angle correction + layout analysis
- Outputs JSON with bounding boxes, text, confidence, etc.
- Fully offline after models are loaded

### Core Library
- **eSearch-OCR** (@latest on npm / jsDelivr)  
  → Lightweight OCR engine (~10 kB gzipped)  
  → Runs PaddleOCR models in ONNX format via **onnxruntime-web**  
  → Supports browser (ESM), Node.js, Electron  
  → Author: **xushengfeng**[](https://github.com/xushengfeng)  
  → GitHub: https://github.com/xushengfeng/eSearch-OCR  
  → npm: https://www.npmjs.com/package/esearch-ocr  
  → License: Apache-2.0  
  → Originally built as OCR backend for eSearch app (offline screenshot/search tool)

- **onnxruntime-web** v1.19.2  
  → WebAssembly backend for ONNX models in browser  
  → From Microsoft → https://onnxruntime.ai/

### Original Source & Models
- **PaddleOCR** (upstream project)  
  → https://github.com/PaddlePaddle/PaddleOCR  
  → Ultra-lightweight multilingual OCR toolkit (PP-OCR series)  
  → Models converted to ONNX by eSearch-OCR author using paddle2onnx or similar tools

- Models used in this demo (PP-OCRv5 mobile):  
  - Detection: `ppocr_v5_mobile_det.onnx` (universal)  
  - Recognition (Japanese): `japan_rec.onnx` + `japan_dict.txt`  
  - Download from Releases: https://github.com/xushengfeng/eSearch-OCR/releases/tag/4.0.0  
    → ppocr_v5_mobile.zip (det + rec + keys)  
    → japan.zip (Japanese-specific rec + dict)

### How It Works
1. Loads ONNX models via fetch  
2. Initializes eSearch-OCR with `ocr.init({ ort, det, rec })`  
3. Runs `instance.ocr(imageUrl, { angle: true, layout: true })`

### Related Projects
- Full eSearch app: https://github.com/xushengfeng/eSearch (offline OCR + screen search)  
- Older browser wrapper example: https://github.com/xulihang/paddleocr-browser (uses earlier esearch-ocr versions)
