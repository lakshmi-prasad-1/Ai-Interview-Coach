# 🤖 AI Interview Coach

An intelligent multi-agent interview coaching system built with LangChain, Groq LLMs, and Pydantic structured outputs. The application simulates a real technical interview by analyzing a candidate's resume, generating personalized interview questions, evaluating responses, adapting question difficulty, and providing detailed performance feedback.

---

## 🚀 Features

### 📄 Resume Analysis

* Extracts candidate information from resume text.
* Identifies:

  * Education
  * CGPA
  * Skills
  * Projects
  * Achievements
  * Experience
  * Target Role

### 🎯 Personalized Interview Planning

* Creates a customized interview roadmap based on the candidate profile.
* Prioritizes:

  1. Core Technical Skills
  2. Projects
  3. Achievements

### 🧠 Dynamic Question Generation

* Generates interview questions using AI.
* Questions are tailored to:

  * Candidate skills
  * Project experience
  * Achievement claims
* Supports difficulty levels:

  * Easy
  * Medium
  * Hard

### 📊 AI-Powered Answer Evaluation

* Evaluates candidate responses.
* Assigns scores based on:

  * Technical correctness
  * Clarity
  * Problem-solving ability
  * Completeness

### 📈 Adaptive Difficulty Adjustment

* Increases difficulty for strong answers.
* Reduces difficulty when the candidate struggles.
* Simulates real-world interview progression.

### 📝 Interview Record Management

* Stores:

  * Questions asked
  * Candidate answers
  * Scores
  * Feedback
  * Difficulty levels

### 📋 Final Interview Feedback

Provides:

* Overall performance score
* Strong areas
* Weak areas
* Interview result
* Improvement suggestions

---

## 🏗️ Architecture

Resume
↓
Resume Parsing Agent
↓
Candidate Profile
↓
Interview Planning Agent
↓
Question Generation Agent
↓
Candidate Answer
↓
Answer Evaluation Agent
↓
Interview Record Storage
↓
Feedback Generation Agent
↓
Final Interview Report

---

## 🛠️ Tech Stack

### AI & LLM

* LangChain
* Groq API
* Qwen 3 32B

### Data Validation

* Pydantic

### Backend

* Python

### Environment Management

* python-dotenv

---

## 📦 Project Structure

```text
AI-Interview-Coach/
│
├── main.py
├── .env
├── requirements.txt
│
├── agents/
│   ├── resume_parser.py
│   ├── interview_planner.py
│   ├── question_generator.py
│   ├── answer_evaluator.py
│   └── feedback_generator.py
│
├── models/
│   ├── profile.py
│   ├── interview_plan.py
│   ├── records.py
│   └── feedback.py
│
└── README.md
```

## 🔄 Workflow

### Step 1

Resume is provided by the candidate.

### Step 2

Resume Parsing Agent extracts structured profile information.

### Step 3

Interview Planning Agent creates a customized interview strategy.

### Step 4

Question Generation Agent asks personalized questions.

### Step 5

Candidate submits answers.

### Step 6

Evaluation Agent scores responses and adjusts interview difficulty.

### Step 7

All interview records are stored.

### Step 8

Feedback Agent generates a final interview assessment.

---

## 📊 Example Output

### Candidate Profile

```json
{
  "role": "Software Engineer",
  "cgpa": 8.52,
  "skills": [
    "Java",
    "DSA",
    "LangChain",
    "MERN Stack"
  ]
}
```

### Interview Plan

```json
{
  "topics_focused": [
    "Core Skills",
    "Projects",
    "Achievements"
  ],
  "estimated_questions": 11
}
```

### Final Feedback

```json
{
  "strong": [
    "Java",
    "Problem Solving"
  ],
  "weak": [
    "Dynamic Programming"
  ],
  "overall_points": 82,
  "results": "Passed"
}
```

---

## 🎯 Future Improvements

* Streamlit UI
* Voice-based interviews
* PDF Resume Upload
* Interview Report Export
* Real-time Performance Dashboard
* LangGraph Workflow Integration
* Retrieval-Augmented Question Generation
* Multi-Round Interview Simulation
* Behavioral Interview Module

---

## 📚 Key Concepts Demonstrated

* Agentic AI
* Structured Output Generation
* Multi-Agent Systems
* Prompt Engineering
* Adaptive Learning Systems
* AI Evaluation Pipelines
* LLM Orchestration
* Interview Automation

---

## 👨‍💻 Author

Prasad

Passionate about AI Engineering, LangChain, Large Language Models, and Building Intelligent Applications.

If you found this project useful, consider giving it a ⭐ on GitHub.
