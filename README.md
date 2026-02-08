# Autonomous Insurance Claims Processing Agent

## Overview

This project implements a lightweight rule-based agent that processes First Notice of Loss (FNOL) documents.

The system:
- Extracts key claim fields from PDF documents
- Identifies missing mandatory fields
- Classifies and routes claims based on predefined business rules
- Produces structured JSON output with routing explanation

---

## Features

### 1. Field Extraction
Extracts the following fields from FNOL documents:
- Policy Number
- Date of Loss
- Estimated Damage
- Description of Accident

### 2. Missing Field Detection
Identifies mandatory fields that are missing or empty.

### 3. Rule-Based Routing Engine

Routing Rules:
- Missing mandatory fields → Manual Review
- Suspicious keywords (fraud, inconsistent, staged) → Investigation
- Injury-related description → Specialist Queue
- Estimated damage < 25,000 → Fast-track
- Otherwise → Standard Processing

---

main.py → Entry point
extractor.py → PDF parsing and field extraction logic
router.py → Rule-based routing engine
sample_data/ → Sample test PDF


---

## Installation

Install dependencies:

pip install -r requirements.txt

How to Run

Place FNOL PDF inside sample_data/

Update file path in main.py if needed

Run:
python main.py

## Approach

- Used `pdfplumber` for PDF text extraction  
- Applied regular expressions for structured field detection  
- Implemented deterministic rule-based classification logic  
- Designed modular architecture for clarity and extensibility  


