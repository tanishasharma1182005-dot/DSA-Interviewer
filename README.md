# 🤖 DSA Interviewer – AI-Powered Technical Interview Platform

An AI-powered DSA Interview Preparation Platform that simulates real-world technical interviews using Large Language Models (LLMs). It evaluates candidate responses, generates intelligent follow-up questions, provides personalized feedback, and tracks interview performance.

## 🚀 Overview

Preparing for technical interviews requires more than memorizing Data Structures and Algorithms. Candidates need to explain their approach, demonstrate conceptual understanding, and handle follow-up questions.

**DSA Interviewer** addresses this challenge by providing an interactive AI-driven interview experience. It acts as a virtual technical interviewer, asking questions, analyzing responses, evaluating technical knowledge, and suggesting areas for improvement.

## ✨ Key Features

- **AI-Powered Interview Simulation:** Conducts interactive technical interviews focused on Data Structures and Algorithms.
- **Automated Answer Evaluation:** Analyzes candidate responses for technical accuracy, depth, and concept coverage.
- **Intelligent Scoring:** Assigns scores out of 10 based on answer quality.
- **Concept Analysis:** Identifies correctly explained concepts and missing key concepts.
- **Dynamic Follow-Up Questions:** Generates relevant follow-up questions based on candidate responses.
- **Personalized Feedback:** Provides constructive feedback and actionable improvement suggestions.
- **Interview Performance Tracking:** Stores questions, answers, scores, and feedback during the interview.
- **Final Performance Summary:** Generates an overall assessment with strengths, weaknesses, and recommendations.

## 🧠 DSA Topics Covered

The current question bank includes:

- Arrays and Linked Lists
- Cycle Detection
- Binary Search
- Dynamic Programming
- Hash Tables and Collision Resolution

Questions are organized by difficulty level: Easy, Medium, and Hard.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and prompt management |
| OpenAI LLM integration | AI-based answer evaluation and feedback |
| Chainlit | Interactive conversational interface |
| Hugging Face Transformers | NLP and model-related dependencies |
| Python Regex | Parsing structured AI evaluation results |
| python-dotenv | Environment variable management |

## ⚙️ How It Works

1. **Interview Initialization:** The system welcomes the candidate and starts the interview.
2. **Question Generation:** Presents a predefined DSA question.
3. **Answer Submission:** The candidate submits an answer through the chat interface.
4. **AI Evaluation:** The LLM evaluates the answer based on expected concepts, accuracy, and technical depth.
5. **Scoring and Feedback:** Generates a score, identifies missing concepts, and provides improvement suggestions.
6. **Follow-Up Questions:** Generates additional questions to test deeper understanding.
7. **Next Question:** Continues the interview with the next DSA question.
8. **Final Assessment:** Generates a performance summary with scores and recommendations.

## 📂 Project Structure

```text
DSA-Interviewer/
│
├── backend/
├── frontend/
├── main.py
├── requirements.txt
├── start_all.sh
├── .gitignore
└── README.md
```

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/tanishasharma1182005-dot/DSA-Interviewer.git
```

### 2. Navigate to the project directory

```bash
cd DSA-Interviewer
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
pip install chainlit openai
```

### 5. Configure API Key

Create a `.env` file in the project root directory.

```env
OPENAI_API_KEY=your_api_key_here
```

Replace the placeholder with your actual API key.

### 6. Run the application

```bash
chainlit run main.py
```

Open the local URL displayed in the terminal to interact with the AI interviewer.

## 🎯 Project Objectives

- Make technical interview preparation more interactive and effective.
- Provide instant AI-powered evaluation of DSA answers.
- Help candidates identify knowledge gaps.
- Improve technical communication and problem-solving explanations.
- Simulate real-world technical interview scenarios.

## 🔮 Future Enhancements

- Expand the DSA question bank with more topics and difficulty levels.
- Add coding-based questions with automated code execution.
- Introduce candidate performance dashboards and visual analytics.
- Implement personalized interview sessions based on skill level.
- Add interview history and progress tracking.
- Integrate voice-based interview capabilities.

## 👩‍💻 Author

**Tanisha Sharma**

GitHub: [tanishasharma1182005-dot](https://github.com/tanishasharma1182005-dot)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Python, LangChain, and AI to make technical interview preparation smarter.**
