# Live Session Toolkit

A full-stack web application designed to provide a centralized platform for creating, managing, and conducting interactive live sessions. The system supports session management, interactive activities, participant engagement, real-time communication, analytics, resources, and AI-assisted activity generation.

## Features

* **User Authentication** – Secure signup, login, JWT-based authentication, and profile management.
* **Session Management** – Create, update, view, and manage live sessions with unique join codes.
* **Interactive Activities** – Create and manage polls, quizzes, MCQs, and other session activities.
* **Participant Management** – Allow participants to join sessions and track their participation.
* **Real-Time Communication** – WebSocket-based communication for live session events and updates.
* **Live Session Controls** – Support for camera, microphone, and screen-sharing controls.
* **AI Assistant** – AI-powered assistance for session planning and activity generation.
* **AI Activity Generation** – Generate interactive activities based on topic, audience, and activity type.
* **Resources Management** – Add, manage, and organize session resources.
* **Analytics** – Track participants, responses, activities, accuracy, participation, and engagement.
* **RESTful API** – Structured backend APIs for communication between the frontend and backend.
* **Database Integration** – SQLAlchemy-based database architecture with SQLite support.

## Technology Stack

### Frontend

* React.js
* JavaScript
* HTML5
* CSS3
* Vite

### Backend

* Python
* FastAPI
* SQLAlchemy
* Pydantic
* Alembic
* JWT Authentication
* WebSockets

### Database

* SQLite
* SQLAlchemy ORM

## App Preview
<img width="1215" height="544" alt="landing-page" src="https://github.com/user-attachments/assets/9d4ebf35-e619-4683-945f-34c0c3156d86" />
<img width="1352" height="561" alt="dashboard" src="https://github.com/user-attachments/assets/4cc477ff-5c44-4aaf-8cc0-5bbf4700f976" />
<img width="1349" height="543" alt="session-page" src="https://github.com/user-attachments/assets/d8922d5c-7093-48d2-a465-38ea580bb4b8" />
<img width="1328" height="558" alt="live-session" src="https://github.com/user-attachments/assets/ae80af3f-86d5-4552-942d-f898f4a75e80" />
<img width="1352" height="540" alt="settings-page" src="https://github.com/user-attachments/assets/d89f114f-0878-4d8d-b8a3-4a09be9c6e1f" />
<img width="1341" height="562" alt="dark-theme" src="https://github.com/user-attachments/assets/1f063f1c-d8b2-4a32-b71d-6f20f50e7cfe" />

## Project Structure

```text
Live-Session-Toolkit/
│
├── my-app/                 # React frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
└── backend/                # FastAPI backend
    ├── app/
    │   ├── api/
    │   ├── core/
    │   ├── db/
    │   ├── models/
    │   ├── schemas/
    │   └── services/
    ├── alembic/
    ├── tests/
    ├── requirements.txt
    └── .env.example
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd Live-Session-Toolkit
```

### 2. Frontend Setup

Navigate to the frontend:

```bash
cd my-app
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will run on:

```text
http://localhost:5173
```

### 3. Backend Setup

Open a new terminal and navigate to the backend:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Create your `.env` file using `.env.example` as a reference.

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

The backend API will run on:

```text
http://127.0.0.1:8000
```

API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

## API

The backend provides RESTful endpoints for:

* Authentication
* Sessions
* Activities
* Participants
* Responses
* Resources
* Analytics
* AI services

Real-time session events are handled through WebSockets.

## AI Integration

The project includes an AI service architecture for:

* AI-assisted session planning
* Interactive activity generation
* AI assistant functionality

The current development setup supports a mock AI provider, allowing the application to be developed and tested before connecting an external AI provider.

## Real-Time Communication

WebSockets are used to support real-time session events such as:

* Participant joining
* Participant leaving
* Activity events
* Session updates
* Live interaction events

Media features such as camera, microphone, and screen sharing are handled separately from the backend's WebSocket event system.

## Future Enhancements

* PostgreSQL production database
* Production AI provider integration
* WebRTC-based real-time media communication
* Advanced analytics and reporting
* Notifications and email integration
* Production deployment and scalability improvements

## Project Status

**Development / Internship Project**

The project is being developed as a full-stack solution with a React frontend and FastAPI backend, with the architecture designed to support future real-time and AI-powered functionality.

This project is developed for educational and internship purposes.
