# 📄 AI Resume Builder

An AI-powered full-stack resume builder that enables users to create, edit, optimize, and manage professional resumes with the help of Generative AI. The platform supports PDF resume parsing, AI-assisted resume writing, ATS compatibility analysis, version management, and an intelligent resume assistant capable of autonomously updating resume sections through function calling.

Designed using the **MERN Stack**, **Google Gemini**, and **LangChain**, the application streamlines resume creation while helping users improve their chances of passing Applicant Tracking Systems (ATS).

---

# 🚀 Features

## 📝 Resume Builder

Create and manage professional resumes with multiple customizable sections:

* Personal Information
* Professional Summary
* Work Experience
* Education
* Skills
* Projects
* Certifications
* Languages
* Achievements

---

## 📄 PDF Resume Upload & Parsing

Upload an existing resume in PDF format and automatically extract structured information using AI.

Features include:

* PDF Upload
* Automatic Text Extraction
* AI-powered Resume Parsing
* Structured Resume Generation
* Resume Import

---

## 🤖 AI Resume Assistant

Chat with an intelligent AI assistant that helps improve your resume through natural conversation.

Capabilities include:

* Resume Suggestions
* Resume Editing
* Section Updates
* AI Function Calling
* Context-aware Guidance
* Autonomous Resume Modification

---

## ⭐ AI Resume Enhancement

Generate professional resume content with AI.

Features include:

* STAR Method Bullet Generation
* Professional Summary Generation
* Resume Review
* Resume Optimization
* Skill Recommendations
* Job Matching
* Skill Gap Detection

---

## 📊 ATS Score Analysis

Evaluate resumes using a hybrid AI + algorithmic ATS scoring engine.

Metrics include:

* Keyword Match
* Formatting
* Section Completeness
* Action Verbs
* Bullet Quality
* Skill Coverage
* Resume Length
* Contact Information
* Summary Strength
* Quantified Achievements

---

## 🕒 Resume Version Management

Users can:

* Save Resume Versions
* Restore Previous Versions
* Compare Resume Snapshots
* Track Resume Changes

---

## 🔐 Authentication

* Google OAuth Login
* JWT Authentication
* Secure Protected APIs
* User-specific Resume Management

---

# 🛠 Tech Stack

## Frontend

* React.js
* JavaScript
* HTML5
* CSS3
* Axios
* React Router

## Backend

* Node.js
* Express.js

## Database

* MongoDB Atlas
* Mongoose

## Authentication

* Google OAuth
* JWT

## Artificial Intelligence

* Google Gemini API
* LangChain
* Function Calling
* Prompt Engineering

## File Processing

* Multer
* PDF.js (pdfjs-dist)

---

# 📂 Project Structure

```text
AI-Resume-Builder/
│
├── client/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   └── assets/
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── models/
│   ├── services/
│   ├── config/
│   ├── utils/
│   └── uploads/
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/pradyumna-11/AI-Powered-Resume-Builder.git
```

```bash
cd ai-resume-builder
```

---

## Install Frontend

```bash
cd client
npm install
```

---

## Install Backend

```bash
cd server
npm install
```

---

# 🔑 Environment Variables

Create a `.env` file inside the **server** directory.

```env
# Server Configuration
PORT=5000

# Database
MONGODB_URI=your_mongodb_connection_string

# Application
appName=AI Resume Builder

# Authentication
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

# Frontend URL
CLIENT_URL=http://localhost:5173

# Google Gemini
GEMINI_API_KEY=your_google_gemini_api_key

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
```

### Environment Variables Description

| Variable           | Description                               |
| ------------------ | ----------------------------------------- |
| `PORT`             | Backend server port                       |
| `MONGODB_URI`      | MongoDB Atlas connection string           |
| `appName`          | Application name                          |
| `JWT_SECRET`       | Secret key used for JWT authentication    |
| `JWT_EXPIRES_IN`   | JWT token expiration time (e.g., `7d`)    |
| `CLIENT_URL`       | Frontend URL for CORS configuration       |
| `GEMINI_API_KEY`   | Google Gemini API key for AI features     |
| `GOOGLE_CLIENT_ID` | Google OAuth Client ID for authentication |

---

# ▶️ Running the Project

### Start Backend

```bash
npm run dev
```

### Start Frontend

```bash
npm run dev
```

---

# 📌 Core Functionalities

* Resume CRUD Operations
* AI Resume Parsing
* PDF Upload & Text Extraction
* AI Resume Chat
* LangChain Function Calling
* STAR Bullet Point Generation
* Professional Summary Generation
* ATS Score Analysis
* Resume Review
* Job Matching
* Skill Gap Detection
* Resume Version History
* Resume Restoration
* JWT Authentication
* Google OAuth Login
* REST APIs
* Responsive User Interface

---

# 🤖 AI Workflow

1. User creates a new resume or uploads an existing PDF.
2. PDF text is extracted and parsed into structured resume sections using Google Gemini.
3. Users interact with an AI resume assistant that autonomously updates resume sections through LangChain function calling.
4. AI generates STAR-based bullet points, professional summaries, and personalized resume improvements.
5. The ATS engine evaluates keyword matching, formatting, completeness, and AI-based quality metrics.
6. Users can save multiple resume versions and restore previous snapshots whenever required.

---

# 📈 Future Enhancements

* Cover Letter Generator
* LinkedIn Profile Import
* Resume Sharing via Public Links
* Real-time Collaborative Editing
* Portfolio Website Generator
* AI Career Roadmap
* Resume Translation
* Multi-language Support
* Company-specific Resume Optimization
* Resume Analytics Dashboard

---

# 📚 Learning Outcomes

* Full Stack MERN Development
* REST API Development
* MongoDB Atlas Integration
* JWT Authentication
* Google OAuth Integration
* Google Gemini API Integration
* LangChain Agents
* AI Function Calling
* Prompt Engineering
* PDF Parsing
* Resume Data Extraction
* ATS Algorithm Design
* Version Control Systems
* Responsive React Development

---

# 👨‍💻 Author

**Pradyumna Sikhakolli**

If you found this project useful, consider giving it a ⭐ on GitHub.
