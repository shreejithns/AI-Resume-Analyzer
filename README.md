# 🧠 AI Resume Analyzer using RoBERTa – Smart Matching & Skill Gap Detection

This is an **AI-powered resume checker** that semantically compares your resume to a job description using **RoBERTa**. It's like having a smart recruiter analyze your resume for the best job fit — with deep skill extraction, match scores, and improvement suggestions.

---

## ✅ What This Project Does

- 📄 Upload any **PDF resume**
- 📋 Paste the **job description**
- 🧠 AI calculates a **semantic match score** using RoBERTa
- 🔍 Highlights:
  - ✅ **Matched skills**
  - ❌ **Missing keywords**
  - 🛠 **Smart improvement suggestions**
- ⚡ Clean UI built with **Tailwind CSS**
- 🔎 AI model info provided for transparency

---

## 🔍 How It Works

This tool uses **RoBERTa (stsb-roberta-large)** from SentenceTransformers to understand meaning, not just keywords.

We also integrate a **Named Entity Recognition (NER)** model to extract:
- Technical skills
- Roles
- Experience terms

Then we match them against the job description to:
- Measure semantic similarity
- Spot skill gaps
- Recommend targeted changes

---

## 💡 Why It’s Better Than Keyword Matchers

Traditional tools just scan for **exact word matches**. This tool understands:

- ✅ **Synonyms** (e.g. "REST API" ≈ "Backend service")
- ✅ **Contextual roles** vs generic terms
- ✅ **Skill clusters** (e.g. full-stack, ML, DevOps)

Perfect for:
- 🎓 Students building their first tech resume
- 👨‍💻 Job seekers applying to top roles
- 👩‍💼 HR & recruitment teams looking for smarter parsing

---

## 🛠 Tech Stack

| Component          | Tech Used                           |
|--------------------|-------------------------------------|
| Frontend           | Tailwind CSS, HTML, Jinja2 Templates |
| Backend            | Flask (Python)                      |
| PDF Parsing        | PyMuPDF                             |
| NLP Engine         | RoBERTa (stsb-roberta-large)        |
| Skill Extraction   | Transformers NER Model              |
| Suggestion Engine  | Rule-based recommendation system    |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/ai-resume-analyzer.git
cd ai-resume-analyzer
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the App

```bash
python app.py
```

Then open `http://127.0.0.1:5000/` in your browser.

---

## 📂 Folder Structure

```
├── app.py
├── templates/
│   ├── index.html
│   └── result.html
├── static/
│   └── styles.css (Tailwind)
├── resume_parser/
│   ├── skill_matcher.py
│   └── ner_extractor.py
├── models/
│   └── roberta_model/
└── requirements.txt
```

---

## 📸 Demo

Coming soon...

---

## 📜 LICENSE

This project is released under the **MIT License**.

---

## 🙋‍♂️ AUTHOR

Built with ❤️ by **Shreejith N S**  
🔗 [linkedin.com/in/shreejithnsdev](https://linkedin.com/in/shreejithnsdev)  
💻 [github.com/shreejithns](https://github.com/shreejithns)

---

## 🤝 CONTRIBUTIONS

Feel free to fork, raise issues, and open PRs to enhance this project!
