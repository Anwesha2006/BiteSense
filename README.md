## BiteSense - AI-Powered Food Ingredient Analysis Platform

##  Overview
BiteSense is an *AI-driven food analysis platform* that helps users understand *food ingredients, nutritional value, and potential health impacts* in a simple, explainable, and intelligent way.  
The system focuses on *reasoning-first AI*, ensuring that insights are not just data-heavy but meaningful and user-friendly.

## 📌 Problem Statement
Food labels often contain complex ingredient names that are difficult for consumers to understand.
People with dietary restrictions, allergies, or health concerns struggle to quickly interpret whether a product is safe or suitable for them.
Additionally, most existing tools:
Provide one-time analysis only
Do not support contextual follow-up questions
Lack continuity between image analysis and chat-based interaction

## 💡 Proposed Solution
BiteSense provides an AI-powered, session-based food label analysis system that allows users to:
Upload food label images
Receive ingredient explanations
Automated Allergen detection
Ask follow-up questions in a continuous conversation
The backend maintains the full context of each session, ensuring natural and uninterrupted interaction.
## 🎯 Objectives
Simplify food label interpretation using AI
Enable image-based ingredient analysis
Maintain conversational continuity using session management
Provide clear and explainable AI responses
Keep frontend lightweight and stateless
## 🚀 Key Features
📸 Image upload for food label analysis

💬 Follow-up questions with memory retention

🧠 Session-based AI context handling

🗂️ Persistent storage using MongoDB

⚡ REST API-based communication

## 🛠️ Tech Stack
*Frontend*

React (Vite)

Tailwind CSS

*Backend*

Node.js

Express.js

MongoDB (Mongoose)

Multer (file upload handling)

*AI*

Groq API (Large Language Model)

## 🏗️ System Architecture

<img width="3732" height="4762" alt="Untitled diagram-2026-01-05-065936" src="https://github.com/user-attachments/assets/bbe7ba40-a52c-4f85-b0fa-dfdd3d47e780" />

## 🔄 Backend Workflow

<img width="6899" height="2670" alt="Untitled diagram-2026-01-05-070927" src="https://github.com/user-attachments/assets/1166d8d0-1d45-4bbf-a706-ce68a10e9204" />

## 🔗 API Endpoints
GET /greet
Health-check endpoint to verify backend availability.
POST /uploadfile
Uploads a food label image and initiates analysis.
POST /chat
Handles follow-up queries using stored session context.

## 🧠 Session Management
Each user interaction is tied to a unique session_id
The frontend stores only the session ID
All AI context and history are maintained on the backend
## 🌍 Impact & Use Cases
Helps consumers make informed food choices
Assists individuals with allergies or dietary needs
Improves transparency in food consumption
Demonstrates real-world application of AI in healthcare and nutrition
▶️ How to Run Locally
*Backend*
Copy code
Bash
cd backend
npm install
npm run dev
*Frontend*
Copy code
Bash
cd frontend
npm install
npm run dev
## 📦 Environment Variables
*Backend*
Copy code

Env

MONGO_URI=your_mongodb_uri

GROQ_API_KEY=your_groq_api_key

PORT=5000

*Frontend*
Copy code

Env

VITE_API_BASE_URL=https://your-backend-url

## 🔮 Future Enhancements
Nutritional score visualization
User authentication
Multi-language label analysis
## 📄 License
This project is developed for educational and demonstration purposes.
