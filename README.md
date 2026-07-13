# EDUNET-FOUNDATION-in-collaboration-with-IBM-
# EduMentor: AI-Powered Career & Course Guidance Assistant

EduMentor is an intelligent, multi-agent AI system designed to provide personalized academic and career guidance to students. Leveraging the power of **IBM Granite models** and **LangFlow**, the platform delivers data-driven insights to help students navigate their educational journeys.

## 🚀 Project Overview
Students often face a scattered, "one-size-fits-all" approach to career planning. EduMentor solves this by:
*   **Personalized Learning Paths:** Recommending courses based on individual aptitude and interests.
*   **RAG-Based Retrieval:** Using a Retrieval-Augmented Generation (RAG) pipeline to fetch verified information from trusted databases (UGC, AICTE, etc.).
*   **Skill Gap Tracking:** Analyzing student progress and identifying areas for improvement.
*   **Multi-Agent Reasoning:** Specialized agents (Career, Course, Skill, Progress) working in harmony.

## 🛠️ Technology Stack
*   **Platform:** LangFlow
*   **Model:** IBM Granite (granite-4.0-8b-instruct)
*   **Infrastructure:** IBM Cloud
*   **AI Engine:** IBM watsonx.ai
*   **Database:** FAISS / Chroma (Vector Store)

## 🏗️ Architecture
The system follows a modular architecture:
1.  **Input:** Student data (chat, documents, marks).
2.  **Orchestration:** LangFlow orchestrates the multi-agent workflow.
3.  **Retrieval:** RAG layer fetches verified data from Vector DB.
4.  **Reasoning:** IBM Granite models analyze and generate personalized guidance.
5.  **Output:** Dashboard visualizing progress and recommendations.

## 📁 Repository Contents
*   `app.json`: LangFlow workflow configuration.
*   `EduMentor_Project_Submission.pptx`: Detailed project presentation.
*   `README.md`: Project documentation.

## 🎓 About
This project was developed as part of the **IBM SkillsBuild Internship Program**.

---
*Built with ❤️ for student academic success.*
