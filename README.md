# Resume Skill Gap Analyzer

A rule-based web application that compares resumes with job descriptions to identify matched skills, missing skills, and provide actionable improvement suggestions.

🔗 **Live Demo:** https://resumeskillgapfinder.lovable.app

---

## 🚀 Features

- Paste resume text or upload resume file
- Paste job description
- Keyword and regex-based skill extraction
- Identifies:
  - ✅ Matched skills
  - ❌ Missing skills
  - ➕ Extra skills
- Weight-based skill matching score
- Rule-based resume improvement suggestions
- Clean, responsive UI
- No AI APIs or external LLM services used

---

## 🧠 How It Works

1. User provides resume content and job description
2. Text is cleaned and normalized
3. Skills are extracted using:
   - Keyword matching
   - Regex patterns
   - NLP-lite techniques (tokenization, stopword removal)
4. Skills are compared using weighted scoring
5. Results are displayed with visual indicators and suggestions

---

## 🛠 Tech Stack

| Layer       | Technology |
|------------|------------|
| Frontend   | React |
| Backend    | Node.js |
| Database   | SQLite / Lovable built-in DB |
| Styling    | CSS / Modern UI components |

---

## ❌ No AI APIs Used

This project intentionally avoids:
- OpenAI / Gemini / Claude APIs
- Any paid or external AI services

All logic is deterministic and rule-based.

---

## 📊 Scoring Logic

- Core skills are weighted higher than secondary skills
- Overall match percentage is calculated based on:
