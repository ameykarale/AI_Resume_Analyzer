# 📄 AI-Powered Resume Analyzer

This is a Streamlit application that analyzes how well your resume matches a given job description using keyword comparison, simulating an ATS (Applicant Tracking System).

---

## ✅ Features

- Upload resume in PDF format
- Paste job description manually
- Extract and display resume text
- Compare with job description using keyword matching
- Display:
  - Matching keywords
  - Missing keywords
  - Fit percentage
- Provides visual feedback on fit (Good / Fair / Poor)

---

## 🧠 Tech Stack

- Python
- Streamlit
- PyMuPDF (`fitz`)
- dotenv

---

## ▶️ How to Run

1. Install dependencies:
   ```bash
   pip install streamlit pymupdf python-dotenv
2. Run the app:
  streamlit run resume_ai.py

📝 Usage
Upload your resume in PDF format.
Paste the job description in the input area.
Click Analyze to get matching and missing keywords.
Review the Fit Percentage and feedback.

📌 Notes
Only English resumes supported.
Works best with well-formatted resumes (no scanned images).
Analysis is based on direct keyword matches (not semantic).
