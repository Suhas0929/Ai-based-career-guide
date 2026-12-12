# 🚀 AI-Based Career Guidance System

An intelligent web-based career guidance platform that helps students and job seekers explore career opportunities, understand their interests, evaluate their skills, and discover suitable career paths.

The system provides career recommendations, assessments, career comparisons, and an AI-powered chatbot through a user-friendly web interface.

## 📌 Project Overview

Choosing the right career can be challenging. Students often struggle to identify suitable career options based on their interests, skills, and educational background.

The **AI-Based Career Guidance System** aims to simplify this process by providing personalized career suggestions and useful career-related resources.

Users can explore different career paths, take assessments, compare career options, and receive guidance to make informed career decisions.

## ✨ Key Features

### 👤 User Management
- User registration and login.
- Secure password handling.
- Personalized user dashboard.
- User account management.

### 🎯 Career Recommendations
- Personalized career suggestions.
- Interest-based career exploration.
- Career matching using recommendation techniques.
- Career information and descriptions.

### 🧠 Career Assessments
- Interactive career quizzes.
- Psychometric assessment.
- IQ-style assessment.
- Assessment results and performance tracking.

### 📊 Career Exploration
- Browse career categories.
- Search and filter career options.
- View detailed career information.
- Compare different career paths.

### 🤖 AI Career Chatbot
- Interactive career guidance chatbot.
- Career-related question support.
- Helps users explore career possibilities.

### 🛠️ Admin Dashboard
- Administrative dashboard.
- User management.
- Career information management.

## 🧰 Technologies Used

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Styling | CSS, Bootstrap (if configured) |
| Database | SQLite |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Recommendation | TF-IDF, Cosine Similarity |
| Deployment | Gunicorn, Render |
| Containerization | Docker |

## 🏗️ Project Architecture

```text
AI-Based-Career-Guidance/
│
├── app.py
├── database.py
├── ai_summary.py
├── career.csv
├── requirements.txt
├── Dockerfile
├── render.yaml
├── wsgi.py
│
├── instance/
│   └── career_guide.db
│
├── static/
│   ├── css/
│   │   ├── style.css
│   │   └── mobile.css
│   │
│   └── js/
│       ├── main.js
│       ├── chatbot.js
│       └── quiz.js
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── career.html
│   ├── categories.html
│   ├── compare.html
│   ├── quiz.html
│   ├── psychometric_test.html
│   ├── iq_test.html
│   └── admin_dashboard.html
│
└── utils/
    ├── chatbot_ai.py
    ├── data_processor.py
    ├── helpers.py
    └── recommendation.py
```

*This is a representative structure. Some additional files and templates may exist in the project.*

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Suhas0929/Ai-based-career-guide.git
```

### 2. Navigate to the Project Folder

```bash
cd Ai-based-career-guide
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file if required by your application and configure the necessary environment variables.

Do not upload passwords, API keys, secret keys, or other sensitive information to GitHub.

### 7. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🧠 Recommendation Approach

The project uses recommendation techniques to help users discover relevant career options.

- **TF-IDF:** Converts career-related text into numerical feature representations.
- **Cosine Similarity:** Measures similarity between user-related information and career descriptions.
- **Rule-Based Matching:** Supports recommendations based on predefined criteria.

The recommendation results are intended to support career exploration, not replace professional career counselling.

## 🔮 Future Enhancements

- Resume analysis and skill extraction.
- Skill gap analysis.
- Personalized learning roadmaps.
- Job and internship recommendations.
- Integration with external job platforms.
- Advanced recommendation models after evaluation.
- Improved chatbot responses.
- Career progress tracking.
- Downloadable career guidance reports.

## 🔐 Security Considerations

- Protect user credentials.
- Store secret keys in environment variables.
- Validate and sanitize user inputs.
- Apply appropriate access controls to admin pages.
- Avoid exposing private user information.
- Keep dependencies updated.

## 🎯 Project Objectives

1. Help students identify suitable career opportunities.
2. Provide personalized career recommendations.
3. Evaluate user interests and abilities through assessments.
4. Make career exploration easier and more accessible.
5. Support informed career planning and decision-making.

## 👨‍💻 Developer

**Suhas H.**

- GitHub: [@Suhas0929](https://github.com/Suhas0929)
- Project: [AI-Based Career Guidance System](https://github.com/Suhas0929/Ai-based-career-guide)

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

*AI-Based Career Guidance System — Discover Your Interests. Explore Your Opportunities. Build Your Future.*