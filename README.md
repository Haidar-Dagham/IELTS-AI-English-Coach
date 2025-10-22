# 🎓 IELTS AI English Coach 🎓

<p align="center">
  <strong>An advanced, full-stack web application that leverages Google's Gemini AI to provide a hyper-realistic IELTS testing and training experience.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI_Engine-Gemini_2.5_Pro-blueviolet?logo=google" alt="Gemini AI Engine">
  <img src="https://img.shields.io/badge/Backend-Flask_&_Python-blue?logo=flask" alt="Flask Backend">
  <img src="https://img.shields.io/badge/Frontend-JavaScript-yellow?logo=javascript" alt="JavaScript Frontend">
  <img src="https://img.shields.io/badge/Database-SQLAlchemy-red?logo=sqlalchemy" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/API-SendGrid-9cf?logo=sendgrid" alt="SendGrid API">
</p>

---

## 🌟 About The Project

**IELTS AI English Coach** is a comprehensive, AI-driven platform designed to democratize elite English language coaching. Built for aspiring IELTS candidates, this application simulates the official exam with unparalleled accuracy across all test types: **Academic**, **General Training**, and **Life Skills (A1, A2, B1)**.

The core of the application is its integration with Google's Gemini AI, which powers a sophisticated feedback system. It doesn't just score users; it provides instant, detailed analysis grounded in official IELTS assessment criteria. The AI evaluates speaking fluency, writing coherence, reading comprehension, and listening accuracy, delivering personalized feedback in multiple languages to help users transform their weaknesses into strengths.

---

## 📸 Key Features & Screenshots

The application provides a seamless and intuitive user experience, from structured coaching lessons to a full-blown simulated test environment.

<p align="center">
  <strong>1. Structured English Coaching</strong><br>
  <em>Users can access a comprehensive curriculum of lessons designed to build skills from foundational (A1) to proficient (C2) levels.</em><br>
  <img src="screenshots/01-screencapture-english-coach-list.png" width="600" alt="The main English Coach page showing a list of lesson parts.">
</p>
<br>

<p align="center">
  <strong>2. Detailed Lesson Progression</strong><br>
  <em>Each part expands to show individual lessons, with locked progression to ensure a structured learning path.</em><br>
  <img src="screenshots/02-screencapture-english-coach-list-p1.png" width="600" alt="Expanded view of Part 1 lessons, showing completed and locked lessons.">
</p>
<br>

---

<p align="center">
  <strong>3. Multi-Language AI Feedback</strong><br>
  <em>Before starting a test, users can choose to receive their detailed AI analysis in one of several languages, making the feedback accessible to a global audience.</em><br>
  <img src="screenshots/03-screencapture-ielts-english-test-languages.png" width="600" alt="Homepage where users select their exam type and feedback language.">
</p>
<br>

<p align="center">
  <strong>4. Dynamic UI Language Support</strong><br>
  <em>The UI provides helpful notes that dynamically change based on the selected feedback language, here shown in Arabic.</em><br>
  <img src="screenshots/04-screencapture-ielts-english-test-ar.png" width="600" alt="Homepage with Arabic selected, showing a dynamically translated note.">
</p>
<br>

---

<p align="center">
  <strong>5. Simulated Test Environment - Listening Task Guide</strong><br>
  <em>The test session begins with a clean, focused interface. This is the task guide for the first section, Listening, providing clear instructions.</em><br>
  <img src="screenshots/05-screencapture-test-session-s1-tg.png" width="600" alt="Task guide for the Listening section of the IELTS test.">
</p>
<br>

<p align="center">
  <strong>6. Interactive Listening Questions</strong><br>
  <em>Users listen to an audio recording and answer questions in real-time. The interface includes timers and clear question formatting.</em><br>
  <img src="screenshots/06-screencapture-test-session-s1-p1.png" width="600" alt="Answering multiple-choice questions during the Listening section.">
</p>
<br>

---

<p align="center">
  <strong>7. Reading Section Task Guide</strong><br>
  <em>The guide for the Reading section outlines the task, which involves reading a passage and answering related questions within a time limit.</em><br>
  <img src="screenshots/07-screencapture-test-session-s2-tg.png" width="600" alt="Task guide for the Reading section of the IELTS test.">
</p>
<br>

<p align="center">
  <strong>8. Reading Comprehension & AI Analysis</strong><br>
  <em>After submitting answers for the reading passage, the user immediately receives a score and detailed, constructive feedback from the AI.</em><br>
  <img src="screenshots/08-screencapture-test-session-s2-res.png" width="600" alt="AI-generated results and feedback for the Reading section.">
</p>
<br>

---

<p align="center">
  <strong>9. Writing Section Task Guide</strong><br>
  <em>The Writing section guide presents the prompt—in this case, analyzing and describing a data chart for Writing Task 1.</em><br>
  <img src="screenshots/09-screencapture-test-session-s3-tg.png" width="600" alt="Task guide for Writing Task 1, showing a bar chart to be analyzed.">
</p>
<br>

<p align="center">
  <strong>10. Writing Task 1 Interface</strong><br>
  <em>Users compose their response in a text editor with a dedicated timer to simulate real exam conditions.</em><br>
  <img src="screenshots/10-screencapture-test-session-s3-p1.png" width="600" alt="The user interface for composing the Writing Task 1 response.">
</p>
<br>

<p align="center">
  <strong>11. AI Feedback on Writing Task 2</strong><br>
  <em>The AI provides an in-depth analysis of the user's essay, assessing it against official criteria like Task Achievement, Cohesion, and Grammar, and provides a band score.</em><br>
  <img src="screenshots/11-screencapture-test-session-s3-p2.png" width="600" alt="Detailed AI feedback and band score for Writing Task 2.">
</p>
<br>

---

<p align="center">
  <strong>12. Speaking Section Task Guide</strong><br>
  <em>The final section, Speaking, begins with instructions for the user to record their spoken response to a series of prompts.</em><br>
  <img src="screenshots/12-screencapture-test-session-s4-tg.png" width="600" alt="Task guide for the Speaking section of the IELTS test.">
</p>
<br>

<p align="center">
  <strong>13. Real-Time Audio Recording</strong><br>
  <em>The application captures audio directly from the user's microphone, providing a seamless experience for the speaking test.</em><br>
  <img src="screenshots/13-screencapture-test-session-s4-p2.png" width="600" alt="The interface for recording audio for the Speaking test.">
</p>
<br>

<p align="center">
  <strong>14. AI-Powered Speaking Analysis</strong><br>
  <em>Once submitted, the audio is transcribed and analyzed by Gemini AI, which provides detailed feedback on pronunciation, fluency, and vocabulary, along with a band score.</em><br>
  <img src="screenshots/14-screencapture-test-session-s4-res.png" width="600" alt="AI-generated feedback for the Speaking section, including a transcript and score.">
</p>
<br>

<p align="center">
  <strong>15. Comprehensive Final Results</strong><br>
  <em>At the end of the session, the user receives an overall band score and a complete breakdown of their performance in each section, with actionable advice for improvement.</em><br>
  <img src="screenshots/15-screencapture-test-session-final-results.png" width="600" alt="The final results page showing the overall band score and a detailed breakdown by section.">
</p>
<br>

---

## 🛠️ Technical Architecture & Skills Demonstrated

This project showcases a deep understanding of modern web technologies, software architecture, and advanced AI integration.

* **AI Integration & Prompt Engineering (Google Gemini)**:
    * **Gemini 2.5 Pro**: The core AI engine for all intelligent features, including task generation, response analysis, and feedback creation.
    * **Advanced Prompt Engineering**: Crafted sophisticated, multi-part prompts to guide the AI in evaluating submissions against the official IELTS Public Band Descriptors.
    * **Retrieval-Augmented Generation (RAG)**: Utilized a structured JSON file with detailed IELTS criteria (`Retrieval-Augmented-Generation.JSON`) to ground the AI's responses, ensuring accuracy and consistency in feedback.
    * **Multimodal Analysis**: Implemented audio processing capabilities, where the AI transcribes user-uploaded `.wav` files and analyzes the content for fluency, pronunciation, and lexical resource.

* **Backend & Core Logic (Python / Flask)**:
    * **Flask Framework**: The foundation for the web application, handling routing, user session management, and request processing.
    * **Flask-SQLAlchemy**: Manages all database interactions through an Object-Relational Mapper (ORM), with clearly defined models for Users, Test Sessions, and Task Results.
    * **Flask-Login**: Provides a robust solution for user authentication, password hashing (Werkzeug), and route protection.
    * **API Integration (SendGrid)**: Integrated the SendGrid API for transactional emails, including automated user email verification and secure password resets.

* **Frontend Development (JavaScript, HTML5, CSS3)**:
    * **Vanilla JavaScript (ES6+)**: Powers all client-side interactivity, including the dynamic test interface, section timers, audio recording logic, and asynchronous API calls to the backend.
    * **DOM Manipulation**: Dynamically renders test questions, user responses, and AI feedback without requiring page reloads, creating a smooth and responsive user experience.
    * **Jinja2 Templating**: Leveraged Flask's templating engine to dynamically generate HTML pages with data from the backend.
    * **Modern & Responsive CSS**: Utilized Flexbox and custom CSS variables to build a clean, professional, and fully responsive layout that works seamlessly on both desktop and mobile devices.

* **Database Management (SQLAlchemy & SQLite)**:
    * **Relational Database Design**: Features a well-structured SQLite database with models for Users, Test Sessions, Task Results, and Usage Logs, enabling detailed analytics and state persistence.
    * **Data Persistence**: Stores user progress, test answers, AI feedback, and session timers, allowing users to pause and resume tests.

---

## 🚀 Project Status & Contact

IELTS AI English Coach is a complete, fully functional portfolio project. While the source code is private to maintain its uniqueness, I am eager to provide a live demo or discuss the technical architecture and my development process in detail.

* **Developer**: Haidar Dagham
* **Website**: [DAGHAM.com](https://www.dagham.com/)
* **GitHub**: [@Haidar-Dagham](https://github.com/Haidar-Dagham)
