#  SUCA – Student Counselling Analysis System  
###  Developer: **Sneha L.K**  
### Organization: **Algoarn**  
### Duration: **7 Months Internship**  
### Role: **Front-End and Back-End Developer**

---

## Overview
During my 7-month internship at **Algoarn**, I was responsible for developing the **complete Student Dashboard** module of the **SUCA (Student Counselling Analysis System)** project.  
I independently designed and implemented every part of the dashboard — including **UI/UX design, component development, backend integration, database management, and AI connectivity**.  

The project focuses on analyzing students’ academic and mental wellness performance using **AI-powered insights**.

---

## 🧩 Key Contributions

### **Front-End Development (React + Tailwind CSS)**
I built and designed the **entire Student Dashboard UI** from scratch using **React.js** and **Tailwind CSS**.  
Every page, layout, and visual component was created and styled by me with a modern, responsive, and professional approach.

#### Major Frontend Pages and Features:
1. **Dashboard Home Page**
   - Central hub summarizing student academic data and progress.  
   - Includes navigation to all other dashboard modules.  
   - Fully responsive and designed using Tailwind utility classes.

2. **Performance Page**
   - Visual representation of student performance using **Chart.js** (bar and line charts).  
   - Displays subject-wise test trends, academic risk indicators, and progress graphs.  
   - Dynamically fetches data from backend through FastAPI.

3. **Take Test Page**
   - Interactive interface for students to attempt dynamically generated AI-based tests.  
   - Fetches questions using FastAPI endpoint `/api/generate-test`.  
   - Submits test data to `/api/submit-test` and stores it in MongoDB.  
   - Displays detailed results with AI-based recommendations.

4. **Recommendation Page**
   - Shows **AI-generated weak topics and improvement suggestions**.  
   - Fetched via backend endpoint `/api/recommend`.  
   - Helps students focus on weak areas identified through test analysis.

5. **Upcoming Test Page**
   - Lists all upcoming tests and schedules retrieved from backend.  
   - Organized and responsive layout for smooth student experience.

6. **Test Feedback Page**
   - Displays detailed insights and analytics for previous tests.  
   - Includes accuracy, performance trend, and personalized improvement areas.

#### Additional Front-End Work:
- Designed all **cards, charts, modals, navigation bars, and sidebar** components.  
- Developed **sidebar navigation** for modular access across all dashboard sections.  
- Maintained a **clean, professional, and responsive layout** for all devices.  
- Implemented **React Router** for multi-page navigation.  
- Used **modern vector-style design** for enhanced visual appeal.  

---

## **Back-End Development (FastAPI + MongoDB)**
Besides the frontend, I implemented and connected the **backend** using **FastAPI** and **MongoDB** to ensure seamless data flow between the client and the server.

#### 🔹 Backend Features:
- **API Development**
  - `/api/generate-test` → Generates test questions dynamically based on syllabus topics stored in `topics.json`.  
  - `/api/submit-test` → Saves student test attempts to MongoDB (`attempts.json`).  
  - `/api/get-attempts` → Fetches previous test attempts.  
  - `/api/recommend` → Provides personalized AI-based recommendations.

- **Database Management**
  - Designed MongoDB collections for storing student data, test history, and performance.  
  - Integrated JSON-based data handling for topics and attempts.

- **AI & NLP Integration**
  - Connected AI models to generate and evaluate test questions.  
  - Implemented syllabus topic extraction using **NLP** from uploaded PDF syllabi.  
  - Integrated AI logic for identifying weak topics and performance trends.

---

## **AI & Analytics Integration**
- Integrated **AI-powered test generation and recommendation engine**.  
- Implemented **academic risk detection** based on student responses and scores.  
- Combined syllabus parsing and AI topic mapping for automated question generation.  

---

## **Project Structure**
| Module | Framework | Folder Path |
|--------|------------|--------------|
| **Frontend** | React.js + Tailwind CSS | `/suca-admin-dashboard/src/student` |
| **Backend** | FastAPI + MongoDB | `/suca-backend` |

#### 📄 Important Files:
- `DashboardContent.jsx`  
- `Performance.jsx`  
- `TakeTestPage.jsx`  
- `Recommendation.jsx`  
- `UpcomingTest.jsx`  
- `TestFeedback.jsx`  
- `main.py` (Backend Entry Point)  
- `attempts.json`, `topics.json` (Data Files)

---

## **Technologies Used**

| Category | Tools & Frameworks |
|-----------|--------------------|
| **Frontend** | React.js, Tailwind CSS, Chart.js |
| **Backend** | FastAPI |
| **Database** | MongoDB |
| **AI / NLP** | Python, Machine Learning, Topic Extraction |
| **Version Control** | Git & GitHub |
| **Design Tools** | Draw.io, VS Code |

---

## **Key Highlights**
- Designed and developed **complete SUCA Student Dashboard UI** independently.  
- Implemented full **frontend-backend-AI integration** pipeline.  
- Created real-time **data synchronization** between React and FastAPI.  
- Designed a professional, responsive, and intuitive dashboard interface.  
- Integrated analytics visualizations and performance monitoring tools.  

---

## **File**
**File Name:** `sneha.md`  
This file documents my full contribution and responsibilities during the 7-month internship at **Algoarn** as a **Full Stack Developer** for the **Student Dashboard module** of the SUCA Project.

---

## 🧾 **Acknowledgement**
I sincerely thank the **Algoarn team** for giving me the opportunity to work on a real-time AI-based project.  
This project allowed me to enhance my **frontend, backend, and AI integration skills**, and provided valuable industry-level experience in building end-to-end systems.

---
