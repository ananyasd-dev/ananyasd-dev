# Hi, I'm Ananya 👋

Full-stack + AI engineer. I build and ship ML-powered web apps.

Currently exploring: vector search, embedding models, LLM evaluation pipelines, and safety/social-impact applications of AI.

---

## Tech Stack & Tools

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**Frontend Development**

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![i18next](https://img.shields.io/badge/i18next-26A69A?style=flat&logo=i18next&logoColor=white)

**Backend Development & Database**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

**ML / AI**

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence--Transformers-FFB000?style=flat)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat)

**APIs & Integration**

![OpenWeather](https://img.shields.io/badge/OpenWeather-EB6E4B?style=flat&logo=openweathermap&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)

**DevOps & MLOps**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat&logo=render&logoColor=white)

**Frameworks & Tools**

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Git LFS](https://img.shields.io/badge/Git_LFS-F64935?style=flat&logo=gitlfs&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)

---

## Featured Projects

### 🔹 [Smart Agricultural Advisory & Assistance System](https://github.com/ananyasd-dev/smart-agricultural-advisory-system)

A multilingual, AI-powered agricultural support platform designed to help farmers with plant disease detection, crop advisory, weather updates, and government scheme information. Supports Paddy, Banana, Ragi, and Coconut through external AI services and local TensorFlow models.

**Key Features:**
- AI-assisted plant disease detection for four crops.
- AI-powered agricultural advisory using Groq API.
- Weather updates and rule-based risk alerts.
- Farmer authentication and profile management.
- Government schemes information.
- English, Kannada, Tamil, and Telugu language support.

**Tech:** React.js, i18next, Node.js, Express.js, MongoDB, JWT, Python, TensorFlow/Keras, Kindwise Crop Health API, Plant.id API, Groq API, OpenWeather API.

**Source Code:** [GitHub Repository](https://github.com/ananyasd-dev/smart-agricultural-advisory-system)

### 🔹 [DevOps Troubleshooting Assistant](https://github.com/ananyasd-dev/devops-rag-assistant)
A RAG app that takes an error message, finds the matching troubleshooting note, and suggests a fix with its source. A trained model also predicts the error type.

**Key Features:**
- Note retrieval using TF-IDF, with fix suggestions from an LLM through the Groq API.
- Error classification using Scikit-learn, with runs tracked in MLflow.
- Separate FastAPI backend and Streamlit frontend.
- GitHub Actions runs tests, an accuracy check, model training and a Docker image build on each push.

**Tech:** Python, FastAPI, Streamlit, Scikit-learn, MLflow, Docker, GitHub Actions, Groq API (`openai/gpt-oss-120b`)  
**Live demo:** [streamlit.app link](https://devops-rag-assistant-kscs62zxfntfdou7hnxjjm.streamlit.app)

### 🔹 [Automated Talent Analyzer](https://github.com/ananyasd-dev/Automated-Talent-Analyzer)
An AI-powered resume evaluation tool that matches candidate resumes against job descriptions using semantic similarity, and generates structured, LLM-scored skill-gap reports with personalized interview prep tips.
**Tech:** Python, Streamlit, pdfminer, Sentence-Transformers (`all-mpnet-base-v2`), Groq API (`llama-3.3-70b-versatile`)  
**Live demo:** [streamlit.app link](https://automated-talent-analyzer-52wtvwmcjvgazfvsaqmpkj.streamlit.app/)

### 🔹 [AlertHer](https://github.com/lathish162/Hackathon1)
A women's safety dashboard combining historical crime data with ML-driven threat analysis — using semantic search over threat reports to surface patterns traditional keyword search misses.
**Tech:** Python, Streamlit, scikit-learn, PyTorch, Sentence-Transformers  
**Live demo:** [render.com link](https://hackathon1-687i.onrender.com)

### 🔹[RetailPulse AI](https://github.com/ananyasd-dev/retailpulse-ai)
  An AI-powered retail intelligence and customer segmentation dashboard that provides predictive analytics, behavior modeling, and data-driven insights.
  **Tech:** Python, Streamlit, Pandas, Scikit-Learn. 
  **Live demo:** [Streamlit app link](https://retailpulse-ai.streamlit.app)

---

## Let's Connect

[LinkedIn](https://www.linkedin.com/in/ananya-s-d-497136307) · [Email](mailto:ananyasd368@gmail.com)
