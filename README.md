AI Resume Screening System 🚀

An AI-powered Resume Screening & ATS Analysis System built using Streamlit, LangChain, and Groq LLMs.
The application analyzes resumes against job descriptions, extracts skills, performs candidate matching, calculates ATS-style fit scores, and generates intelligent hiring recommendations using LLM-based prompt pipelines.

✨ Features

✅ Resume Skill Extraction
✅ ATS-style Resume Analysis
✅ AI-Based Candidate Matching
✅ Resume vs Job Description Comparison
✅ Fit Score Generation
✅ Intelligent Hiring Recommendation
✅ Modern Streamlit UI
✅ Powered by Groq Llama Models
✅ Fast LLM Inference

🛠️ Tech Stack
Python
Streamlit
LangChain
Groq API
Prompt Engineering
LLM Pipelines
dotenv
📂 Project Structure
AI-RESUME-SCREENING-SYSTEM/
│
├── app.py
├── main.py
├── requirements.txt
├── .env
│
├── chains/
│   ├── screening_chains.py
│
├── prompts/
│   ├── templates.py
│
├── data/
│   ├── resumes.py
│
├── utils/
│   ├── display.py
│
└── README.md
⚙️ Installation
1️⃣ Clone Repository
git clone https://github.com/your-username/AI-Resume-Screening-System.git
cd AI-Resume-Screening-System
2️⃣ Install Dependencies
pip install -r requirements.txt
3️⃣ Create .env File

Create a .env file in the root folder:

GROQ_API_KEY=your_groq_api_key
LANGCHAIN_TRACING_V2=false
🔑 Get Groq API Key

Generate your Groq API key from:

Groq Console

▶️ Run Application
Streamlit UI
python -m streamlit run app.py
🧠 How It Works
User pastes/upload resume
User pastes job description
AI extracts skills and experience
Resume is matched against job description
ATS score is generated
Final hiring recommendation is displayed
📸 UI Preview
Dark Modern UI
Resume Analysis Dashboard
ATS Match Score
AI Recommendation Engine
🚀 Future Enhancements
PDF Resume Upload
Multiple Resume Ranking
Download PDF Reports
Skill Match Visualization
Recruiter Dashboard
Authentication System
Database Integration
💼 Use Cases
Recruitment Automation
ATS Resume Screening
HR Candidate Analysis
AI Hiring Assistance
Resume Evaluation Systems


👨‍💻 Author
Kiran Kumar R

⭐ Support
If you like this project, give it a ⭐ on GitHub!