# Intelligent Task Scheduler & Personal Journal Assistant

A comprehensive AI-powered productivity and journaling application that combines intelligent task scheduling, natural language processing, and personal reflection to help users manage their time effectively and maintain a meaningful journal.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [AI Integration](#ai-integration)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Core Functionalities](#core-functionalities)
- [Future Enhancements](#future-enhancements)

## Overview

This project is an intelligent personal productivity assistant that leverages generative AI (Google Gemini) to provide natural language task management, automated scheduling, progress tracking, and personal journaling capabilities. Users can interact with the system using conversational language to create tasks, track progress, complete tasks, and gain productivity insights.

The application is built as a full-stack solution with a React-based frontend and a Python FastAPI backend, using MongoDB for data persistence.

## Key Features

### 🎯 Intelligent Task Management

1. **Natural Language Task Extraction**
   - Extract multiple tasks from a single natural language input
   - Automatically detect task names, dates, times, priorities, and recurrence patterns
   - Support for relative date expressions ("tomorrow", "next week", "Friday at 5 PM")
   - Confidence scoring for extraction accuracy

2. **Smart Task Completion**
   - Complete tasks using natural language ("I finished the project")
   - Automatic matching of completion intent to existing tasks
   - Handles partial matches and context-aware task identification

3. **Quantitative Progress Tracking**
   - Track measurable goals (e.g., "solve 100 LeetCode problems")
   - Natural language progress updates ("I solved 30 problems today")
   - Automatic progress calculation and status updates
   - Support for incremental and absolute progress reporting

4. **Task Scheduling & Prioritization**
   - Automatic priority detection (low, medium, high, urgent)
   - Scheduled dates and times with flexible formatting
   - Due date tracking
   - Recurring task support (daily, weekly, monthly)

5. **AI-Powered Features**
   - Daily task summaries with motivational messaging
   - Productivity pattern analysis
   - Complex task breakdown suggestions
   - Overdue task alerts

### 📔 Personal Journaling

1. **Multilingual Support**
   - Write journal entries in any language (English, Hindi, Tamil, etc.)
   - Automatic language detection and translation

2. **AI-Powered Insights**
   - Extract structured events from journal entries
   - Identify people, places, emotions, and activities
   - Timeline visualization of past events

3. **Natural Language Querying**
   - Ask questions about past journal entries
   - Get AI-generated summaries and answers
   - Context-aware responses based on historical data

4. **Story Generation**
   - Generate narrative stories from journal entries
   - Create meaningful retrospectives

### 🎯 Goal Tracking

- Set personal goals with milestones
- Track progress over time
- Add progress notes and updates
- Visual goal management dashboard

### 📊 Analytics & Insights

- **Daily Summaries**: AI-generated end-of-day reports with celebration or encouragement
- **Productivity Insights**: Analysis of completion rates, task patterns, and productivity trends
- **Timeline View**: Visual representation of journal entries over time
- **Statistics Dashboard**: Comprehensive metrics on task completion and productivity

## Technology Stack

### Frontend
- **Framework**: Next.js 16.0.7 (React 19.2.0)
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **Icons**: Lucide React
- **HTTP Client**: Axios
- **Build Tool**: Next.js with PostCSS

### Backend
- **Framework**: FastAPI (Python)
- **ASGI Server**: Uvicorn
- **Database Driver**: Motor (async MongoDB driver)
- **AI/ML**: Google Generative AI (Gemini 2.5 Flash)
- **Data Validation**: Pydantic
- **Environment Management**: python-dotenv

### Database
- **Database**: MongoDB
- **Collections**: 
  - `journal_entries` - Personal journal entries
  - `tasks` - Task records with scheduling and progress data
  - `task_history` - Historical task data for analytics
  - `goals` - Personal goals and milestones

### AI Services
- **Primary AI Model**: Google Gemini 2.5 Flash
- **Use Cases**:
  - Natural language task extraction
  - Task completion intent matching
  - Progress update parsing
  - Daily summary generation
  - Productivity pattern analysis
  - Task breakdown suggestions
  - Journal entry analysis
  - Question answering over journal data

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (Next.js)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  TaskInput   │  │ TaskList     │  │ TaskCompletion│     │
│  │  Component   │  │ Component    │  │ Component     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ JournalEntry │  │ QuestionForm │  │ ProductivityUI│     │
│  │  Form        │  │ Component    │  │ Components    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ↕ HTTP (Axios)
┌─────────────────────────────────────────────────────────────┐
│                   Backend (FastAPI)                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                 API Routes                           │  │
│  │  /api/tasks  │  /api/journal  │  /api/goals         │  │
│  │  /api/query  │  /api/tools    │  /api/timeline      │  │
│  └──────────────────────────────────────────────────────┘  │
│                            ↕                                │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Service Layer                           │  │
│  │  • TaskService         • TaskAIService               │  │
│  │  • GeminiService       • AnalysisService             │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
           ↕                                      ↕
    ┌─────────────┐                     ┌──────────────────┐
    │   MongoDB   │                     │  Google Gemini   │
    │  Database   │                     │    AI API        │
    └─────────────┘                     └──────────────────┘
```

## AI Integration

### Google Gemini 2.5 Flash Integration

The application heavily leverages Google's Gemini AI for various intelligent features:

1. **Task Extraction** (`extract_tasks_from_text`)
   - Parses natural language to identify individual tasks
   - Extracts temporal information (dates, times, recurrence)
   - Detects priority levels and quantitative metrics
   - Returns confidence scores for each extraction

2. **Completion Intent Matching** (`match_completion_intent`)
   - Matches user statements to existing tasks
   - Handles fuzzy matching and context understanding
   - Provides clarification when ambiguous

3. **Progress Update Parsing** (`parse_progress_update`)
   - Interprets quantitative progress statements
   - Distinguishes between incremental and absolute updates
   - Handles various natural language formats

4. **Task Breakdown** (`suggest_task_breakdown`)
   - Analyzes task complexity
   - Suggests subtasks for complex tasks
   - Provides time estimates

5. **Daily Summaries** (`generate_daily_summary`)
   - Creates motivational end-of-day summaries
   - Celebrates achievements
   - Encourages continued productivity

6. **Productivity Analysis** (`analyze_productivity_patterns`)
   - Identifies productivity patterns
   - Detects most productive days/times
   - Provides actionable recommendations

### Fallback Mechanisms

Each AI-powered function includes regex-based fallback logic to ensure system resilience when:
- AI model is unavailable
- API rate limits are reached
- Parsing errors occur

## Prerequisites

Before running this project, ensure you have:

- **Node.js** (v18 or higher) & npm
- **Python** 3.8 or higher
- **MongoDB** (running locally on port 27017 or MongoDB Atlas URI)
- **Google Gemini API Key** (obtain from [Google AI Studio](https://makersuite.google.com/app/apikey))

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Journal-Genai-project
```

### 2. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables:
   Create a `.env` file in the `backend/` directory with:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   MONGODB_URI=mongodb://localhost:27017/journal_db
   ```

5. Run the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```
   
   The API will be available at `http://localhost:8000`
   API documentation at `http://localhost:8000/docs`

### 3. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```

2. Install Node.js dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```
   
   Open `http://localhost:3000` in your browser

## API Documentation

### Task Management Endpoints

#### POST `/api/tasks/extract`
Extract tasks from natural language input.

**Request Body:**
```json
{
  "text": "I need to buy groceries tomorrow at 5 PM and submit the project by Friday"
}
```

**Response:**
```json
{
  "success": true,
  "tasks": [...],
  "needs_clarification": false,
  "overall_confidence": 0.95
}
```

#### POST `/api/tasks/complete`
Complete tasks using natural language.

**Request Body:**
```json
{
  "text": "I finished the project",
  "date": "2025-12-20"
}
```

#### POST `/api/tasks/{task_id}/progress`
Update quantitative progress for a task.

**Request Body:**
```json
{
  "progress_text": "I solved 40 problems today"
}
```

#### GET `/api/tasks`
Get tasks with optional filtering.

**Query Parameters:**
- `date` (YYYY-MM-DD)
- `status` (pending/in_progress/completed)
- `priority` (low/medium/high/urgent)
- `limit` (default: 100)

#### GET `/api/tasks/today`
Get all tasks scheduled for today.

#### GET `/api/tasks/summary?date=YYYY-MM-DD`
Generate AI-powered daily summary.

#### GET `/api/tasks/insights?days=30`
Get productivity insights for the specified period.

#### POST `/api/tasks/{task_id}/breakdown`
Get AI suggestions for breaking down a complex task.

#### PUT `/api/tasks/{task_id}`
Update a specific task.

#### DELETE `/api/tasks/{task_id}`
Delete a task.

#### GET `/api/tasks/overdue`
Get all overdue tasks.

### Journal Endpoints

#### POST `/api/journal`
Create a new journal entry.

#### GET `/api/journal`
Get all journal entries.

#### POST `/api/query`
Ask questions about journal entries.

#### GET `/api/timeline`
Get timeline view of journal entries.

#### POST `/api/story`
Generate a narrative story from journal entries.

### Goal Endpoints

#### POST `/api/goals`
Create a new goal.

#### GET `/api/goals`
List all goals.

#### GET `/api/goals/{goal_id}`
Get a specific goal.

#### PATCH `/api/goals/{goal_id}`
Update a goal.

#### DELETE `/api/goals/{goal_id}`
Delete a goal.

#### POST `/api/goals/{goal_id}/progress`
Add progress update to a goal.

## Project Structure

```
Journal-Genai-project/
│
├── backend/                      # FastAPI Backend
│   ├── main.py                   # Application entry point
│   ├── database.py               # MongoDB connection setup
│   ├── requirements.txt          # Python dependencies
│   ├── .env                      # Environment variables (not in git)
│   │
│   ├── models/                   # Pydantic data models
│   │   ├── entry.py              # Journal entry model
│   │   ├── task.py               # Task model with status, priority, etc.
│   │   └── goal.py               # Goal model
│   │
│   ├── routes/                   # API route handlers
│   │   ├── journal.py            # Journal CRUD operations
│   │   ├── query.py              # Natural language querying
│   │   ├── tasks.py              # Task management endpoints
│   │   ├── goals.py              # Goal tracking endpoints
│   │   └── tools.py              # Timeline and story generation
│   │
│   └── services/                 # Business logic and AI services
│       ├── gemini_service.py     # Core Gemini AI integration
│       ├── analysis_service.py   # Journal analysis service
│       ├── task_ai_service.py    # AI-powered task operations
│       └── task_service.py       # Task CRUD and business logic
│
├── frontend/                     # Next.js Frontend
│   ├── app/                      # Next.js 13+ app directory
│   │   └── page.tsx              # Main application page
│   │
│   ├── components/               # React components
│   │   ├── TaskInput.tsx         # Task creation component
│   │   ├── TaskList.tsx          # Task list display
│   │   ├── TaskCompletion.tsx    # Task completion interface
│   │   ├── DailySummary.tsx      # Daily summary display
│   │   ├── ProductivityInsights.tsx  # Analytics dashboard
│   │   ├── JournalEntryForm.tsx  # Journal entry creation
│   │   ├── JournalCard.tsx       # Journal entry display
│   │   ├── QuestionForm.tsx      # Query interface
│   │   ├── GoalsPanel.tsx        # Goals dashboard
│   │   ├── GoalCard.tsx          # Individual goal display
│   │   ├── GoalForm.tsx          # Goal creation form
│   │   └── FutureYouCard.tsx     # Motivational component
│   │
│   ├── package.json              # Node.js dependencies
│   ├── tsconfig.json             # TypeScript configuration
│   ├── next.config.ts            # Next.js configuration
│   └── tailwind.config.js        # Tailwind CSS configuration
│
└── README.md                     # This file
```

## Core Functionalities

### 1. Natural Language Task Creation

Users can create tasks by typing natural language:

**Example Input:**
> "I need to eat chicken biryani at 5 PM, go to Max to buy two t-shirts and one pant, buy iPhone, prepare for quiz in the test, submit Genai project by 10 AM, and go to dinner"

The system extracts 6 separate tasks with appropriate scheduling and priorities.

### 2. Intelligent Progress Tracking

For quantitative tasks like "solve 100 LeetCode problems":
- Users can update progress: "I solved 30 today"
- System automatically increments: 30/100 → 60/100
- Handles both incremental and absolute updates
- Shows progress percentage

### 3. Smart Task Completion

Users can complete tasks conversationally:
- "I finished the project" → Matches and completes the project task
- "Done with dinner" → Completes the dinner task
- Handles ambiguity with clarification questions

### 4. Daily Summaries

At the end of each day, get AI-generated summaries:
- Celebrates completed tasks with emoji 🎉
- Acknowledges remaining work positively
- Provides motivational messaging
- Shows completion statistics

### 5. Productivity Insights

View analytics on:
- Completion rates over time
- Most productive days of the week
- Priority distribution
- Task patterns and trends
- AI-generated recommendations

### 6. Journal Integration

- Write reflective journal entries
- AI extracts meaningful events
- Ask questions about your past
- Generate timeline visualizations
- Create narrative stories

## Future Enhancements

### Planned Features

1. **Voice Input Integration**
   - Whisper AI for speech-to-text transcription
   - Voice commands for task creation and completion

2. **Calendar Integration**
   - Google Calendar sync
   - iCal export
   - Visual calendar view

3. **Notifications & Reminders**
   - Push notifications for upcoming tasks
   - Email reminders for overdue tasks
   - Daily summary emails

4. **Collaboration Features**
   - Shared tasks and goals
   - Team productivity dashboards
   - Task assignment

5. **Mobile Application**
   - React Native mobile app
   - Offline support
   - Mobile notifications

6. **Enhanced Analytics**
   - Time tracking
   - Productivity heatmaps
   - Goal achievement visualizations
   - Export reports (PDF, CSV)

7. **Local AI Model Support**
   - TinyLlama for intent analysis
   - Whisper for transcription
   - Offline functionality
   - Privacy-first architecture

### Technical Improvements

- WebSocket support for real-time updates
- Docker containerization
- Testing suite (Jest, Pytest)
- CI/CD pipeline
- Performance optimization
- Caching layer (Redis)

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is available for educational and personal use.

## Acknowledgments

- Google Gemini AI for powerful natural language processing
- FastAPI for the excellent Python web framework
- Next.js for the modern React framework
- MongoDB for flexible data storage

## Contact & Support

For questions, issues, or feature requests, please open an issue in the repository.

---

**Built with ❤️ using AI and modern web technologies**
