
---

# 🚀 Google ADK GenAI – Multi-Agent EduTech & System AI Platform

> **A production-grade, multi-agent AI system built with Google ADK**
> Designed for **students, teachers, and system-level automation**
> 🔥 Hackathon-ready | 🎓 Academic-grade | 🧠 Enterprise architecture

---

## ⭐ GitHub Repository

🔗 **Clone the project from here:**
👉 **[https://github.com/Aryaswapnil07/Google_ADK_GENAI.git](https://github.com/Aryaswapnil07/Google_ADK_GENAI.git)**

```bash
git clone https://github.com/Aryaswapnil07/Google_ADK_GENAI.git
cd Google_ADK_GENAI
```

---

## 🧠 What Is This Project?

This is **NOT a normal chatbot**.

This project is a **full-fledged multi-agent AI platform** built using **Google ADK (Agent Development Kit)** that demonstrates how **real-world AI systems** are architected using:

* 🧩 Strict agent separation
* 🧠 Orchestrator-based routing
* 🛠️ Tool-only execution
* 🎯 Role-based intelligence boundaries

It solves **real problems** in:

* 🎓 Education (Students)
* 🧑‍🏫 Teaching & pedagogy
* 📁 File system & OS automation

---

## ❗ Problems This Project Solves

### 🎓 Student Problems

❌ One-size-fits-all explanations
❌ No diagnosis before teaching
❌ No language adaptability
❌ Poor exam planning
❌ No structured revision

✅ **Solved by:**

* Diagnostic-first learning
* Personalized exam planners
* Language-aware tutoring
* Smart quizzes & papers
* Math step-by-step solver

---

### 🧑‍🏫 Teacher Problems

❌ Time-consuming planning
❌ Manual homework creation
❌ Repetitive question paper setting
❌ No auto-evaluation support

✅ **Solved by:**

* AI teaching planner
* Pedagogy suggestion agent
* Homework designer (Easy/Medium/Hard)
* Auto answer checker
* PDF export tools

---

### 💻 System / Developer Problems

❌ Unsafe file operations
❌ Hallucinated system actions
❌ No control over OS access

✅ **Solved by:**

* Tool-only filesystem agent
* No simulated operations
* Safe, explicit execution
* Verbatim tool outputs

---

## 🏗️ High-Level Architecture

```
                    ┌─────────────────────────┐
                    │        ROOT AGENTS       │
                    └───────────┬─────────────┘
                                │
        ┌───────────────────────┼────────────────────────┐
        │                       │                        │
┌───────────────┐     ┌──────────────────┐     ┌────────────────────┐
│ FileSystem AI │     │ Student EduTech  │     │ Teacher EduTech AI │
│ Orchestrator  │     │ Orchestrator     │     │ Orchestrator       │
└───────┬───────┘     └─────────┬────────┘     └──────────┬─────────┘
        │                       │                        │
  FunctionTools          AgentTools +               AgentTools +
 (Safe OS Ops)         FunctionTools             FunctionTools
```

---

## 📁 1. FileSystem AI Assistant

### 🔐 What It Does

A **safe conversational filesystem manager** that can:

* 📂 Navigate directories
* 📄 Create / delete files
* 🗂️ Copy / move folders
* 🧭 Resolve paths
* 🛠️ Run system commands (explicit only)

### 🛡️ Safety Guarantees

* ❌ No hallucinated filesystem actions
* ❌ No guessing paths
* ❌ No simulated output
* ✅ 100% tool-based execution

### 🛠️ Technologies Used

* `FunctionTool`
* `os`, `shutil`
* Google ADK tool orchestration

---

## 🎓 2. Student EduTech AI System

### 🧠 Root Agent: `EduTechOrchestrator`

This agent:

* NEVER teaches directly
* ONLY routes requests
* Enforces learning rules
* Coordinates **10+ specialized agents**

---

### 🤖 Student Agents & Features

| Agent                   | Feature                     |
| ----------------------- | --------------------------- |
| ExamPlanner             | Personalized exam schedules |
| StudyBuddy              | Concept explanations        |
| DiagnosticAgent         | Misconception detection     |
| NotesSummarizer         | Exam-focused notes          |
| FlashcardGenerator      | Active recall               |
| LearningRoadmap         | Learn-from-scratch plans    |
| QuizMaster              | Tests & evaluations         |
| QuestionPaperGenerator  | University-style papers     |
| MathSolverAgent         | Step-by-step math           |
| LanguagePreferenceAgent | Hindi / Hinglish / English  |

---

### 🔥 Advanced Learning Rules (Top 1%)

#### 🧪 Diagnostic-First Learning

If user input looks like:

* A formula
* An answer
* A definition

➡️ **DiagnosticAgent is called FIRST**
➡️ No explanation until diagnosis

---

#### 🌐 Automatic Language Sync

* Detects language once
* Applies everywhere
* User never repeats preference

---

#### 📅 Date Intelligence

* Absolute dates → Calendar aware planning
* Relative dates → Logical assumptions
* Prevents wrong exam schedules

---

#### 🖨️ Print & PDF Export

```text
Study Plan → Printable Format → PDF Download
```

---

## 🧑‍🏫 3. Teacher-Only EduTech AI System

> ⚠️ Strictly for teachers. Students are blocked by design.

### 🧠 Root Agent: `TeacherOrchestratorAgent`

Routes requests to:

| Teacher Agent               | Purpose                  |
| --------------------------- | ------------------------ |
| TeacherPlannerAgent         | What/How/When to teach   |
| PedagogyAgent               | Teaching methodology     |
| HomeworkDesignerAgent       | Differentiated homework  |
| AutoCheckerAgent            | Answer evaluation        |
| DetailedNotesGeneratorAgent | Structured notes         |
| QuestionPaperGenerator      | Exam papers              |
| PDF Tool                    | Export teaching material |

---

### 🧱 Strict Role Separation

| Role           | Allowed               |
| -------------- | --------------------- |
| Orchestrator   | Routing only          |
| Teacher Agents | Planning & evaluation |
| Student Agents | Learning              |
| Tools          | Execution only        |

❌ No overlap
❌ No shortcuts
❌ No leakage

---

## ⚙️ Tech Stack

* **Python 3.10+**
* **Google ADK**
* **Gemini Models**
* **ReportLab (PDF)**
* **PyPDF2**
* **dotenv**

---

## 🛠️ Setup Instructions

```bash
pip install google-adk python-dotenv reportlab PyPDF2
```

Create `.env`:

```env
MODEL_NAME=gemini-2.5-flash
```

---

## 🏆 Why This Repo Is Special (Top 1%)

✅ Real multi-agent orchestration
✅ Enterprise-style AI governance
✅ Pedagogically correct AI
✅ Hackathon-winning architecture
✅ Interview-ready system design

Perfect for:

* 🏆 Hackathons
* 🎓 Final-year projects
* 🔬 AI research demos
* 💼 AI/ML interviews

---

## 🚀 Future Roadmap

* Student memory agent
* Performance analytics
* LMS integration
* Voice-based tutoring
* Multilingual PDFs

---

## 👨‍💻 Author

**Swapnil Arya**
🔗 GitHub: [https://github.com/Aryaswapnil07](https://github.com/Aryaswapnil07)

---

## ⭐ Final Thought

> This repo doesn’t show **what AI can say**.
> It shows **how AI systems should be built**.
