# AI-Powered Resume Analyzer

An end-to-end Machine Learning and NLP pipeline that reads, cleans, summarizes, extracts, categorizes, and scores resumes against job descriptions using transformer models like BART and Sentence-BERT.

---

## Overview

The AI Resume Analyzer automates resume evaluation by leveraging NLP and AI.  
It extracts information from resumes (PDF/DOCX/Image), summarizes them, categorizes skills, and generates a comprehensive similarity score between a resume and a job description.

This project can be used by:
- Recruiters for automated shortlisting  
- Students or professionals to benchmark their resumes  
- ML engineers as an applied NLP case study

---

## Objectives

| Goal | Description |
|------|--------------|
| Automated Resume Parsing | Extracts skills, emails, and phone numbers using regex + NER |
| AI-based Summarization | Uses `facebook/bart-large-cnn` to summarize resume content |
| Skill Categorization | Groups extracted skills into technical domains |
| Intelligent Scoring | Compares resumes with job descriptions using TF-IDF + Semantic Similarity |
| Output Generation | Produces a structured `resume_summary.json` file |

---

## Tech Stack

| Category | Tools / Libraries |
|-----------|------------------|
| Language | Python 3.10+ |
| NLP Models | `facebook/bart-large-cnn`, `dslim/bert-base-NER`, `all-MiniLM-L6-v2` |
| Libraries | Hugging Face Transformers, Sentence-Transformers, scikit-learn, LangChain |
| Text Extraction | pdfplumber, python-docx, pytesseract, Pillow |
| Data Handling | NumPy, pandas |
| Output Format | JSON + Console Summary |

---

## Key Features

- Extracts text from PDF, DOCX, and image-based resumes  
- Cleans and normalizes noisy OCR text  
- Summarizes long resumes using transformer models  
- Extracts contact details and key skills  
- Categorizes skills by domain (Programming, Analytics, Cloud, Business)  
- Scores resumes against JDs using hybrid TF-IDF + Semantic similarity  
- Returns a complete structured JSON report  

---

## Workflow

```mermaid
flowchart TD
A[Upload Resume] --> B[Clean & Normalize Text]
B --> C[Chunk Text for LLM]
C --> D[Summarize with BART]
D --> E[Extract Entities (NER + Regex)]
E --> F[Categorize Skills]
F --> G[Score with TF-IDF + BERT Similarity]
G --> H[Save JSON Output]
