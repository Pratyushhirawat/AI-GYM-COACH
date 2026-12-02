# 🏋️ AI Gym Coach – Your Personal AI Fitness Trainer

<p align="center">
  <b>Train Smarter. Improve Your Form. Reach Your Fitness Goals.</b>
</p>

<p align="center">
  An AI-powered fitness coaching application that uses real-time computer vision, pose detection, exercise tracking, and intelligent voice feedback to guide your workouts.
</p>

---

## 📌 About The Project

**AI Gym Coach** is an intelligent fitness training application designed to act as a virtual personal trainer.

Traditional workout applications mainly focus on tracking exercise routines, sets, and repetitions. However, they cannot always determine whether a person is performing an exercise correctly.

AI Gym Coach addresses this limitation by combining Computer Vision, Artificial Intelligence, and Voice Technology to analyze exercise movements in real time.

The application uses a webcam to monitor body movements, detect exercise positions, count repetitions, track completed sets, and evaluate exercise form. It also provides AI-generated coaching feedback through voice interaction, helping users improve their workout technique.

The platform is built using Python and Streamlit, with real-time video processing powered by WebRTC.

### 🎯 Main Goal

To make personal fitness training more accessible by providing real-time exercise monitoring, automated repetition counting, posture analysis, and AI-powered coaching without requiring a human trainer.

---

## ✨ Key Features

### 1. 🔐 User Authentication

- User login and authentication system.
- Session-based user management.
- Personalized workout sessions.
- Individual workout history.

### 2. 📹 Real-Time Pose Detection

- Accesses the user's webcam.
- Captures live video using WebRTC.
- Processes video frames in real time.
- Analyzes body posture and movement.
- Tracks important body joint angles.
- Provides exercise-specific movement analysis.

### 3. 💪 Supported Exercises

The application supports multiple exercises with dedicated movement-tracking logic.

| Exercise | Monitored Metrics |
|---|---|
| Squats | Knee angle, back angle, squat depth |
| Push-ups | Elbow angle, body alignment, hip position |
| Biceps Curls | Elbow angle, shoulder stability, swinging |
| Shoulder Press | Elbow angle, arm extension, back arch |
| Lunges | Front knee angle, torso angle, balance |

Each exercise has its own monitoring logic to evaluate movement and track exercise performance.

### 4. 🔢 Automatic Rep Counting

- Automatically detects exercise repetitions.
- Tracks repetitions in the current set.
- Maintains total repetition count.
- Updates workout progress in real time.
- Tracks completed sets against the target.

### 5. 📊 Workout Progress Tracking

The application displays important workout metrics, including:

- Total repetitions.
- Current set repetitions.
- Completed sets.
- Target sets.
- Repetitions per set.
- Exercise-specific posture measurements.

### 6. 🤖 AI-Powered Fitness Coach

- Generates intelligent workout feedback.
- Provides exercise-related guidance.
- Responds to workout events.
- Uses an LLM-based coaching system.
- Provides proactive feedback during workouts.

The application integrates Groq for AI-powered coaching responses.

### 7. 🔊 Voice-Based Coaching

- Converts coaching feedback into speech.
- Provides audio feedback during workout sessions.
- Plays generated audio automatically.
- Gives users guidance without requiring them to continuously look at the screen.

### 8. 📅 Workout History

- Saves completed workout information.
- Tracks exercise names.
- Records total repetitions and sets.
- Stores workout duration.
- Maintains workout dates.
- Displays historical workout summaries.

### 9. 🎨 Interactive User Interface

- Built with Streamlit.
- Custom CSS styling.
- Sidebar-based workout planning.
- Real-time progress indicators.
- Interactive workout controls.
- Personalized workout dashboard.

---

## 🛠️ Technology Stack

The project uses the following technologies:

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application and user interface |
| OpenCV | Computer vision and video processing |
| WebRTC | Real-time webcam streaming |
| MediaPipe / Pose Detection Components | Body pose analysis, where configured |
| NumPy | Numerical operations |
| Pandas | Workout data processing |
| Groq API | AI-powered coaching responses |
| LLM | Intelligent workout feedback |
| Text-to-Speech | Voice-based coaching |
| SQLite / Database Layer | Workout data persistence |
| Python-dotenv | Environment variable management |
| HTML & CSS | Custom interface styling |

*Note: The exact pose estimation backend and database implementation should be confirmed from their respective modules before documenting additional dependencies.*

---

## 🏗️ System Architecture

AI Gym Coach follows a modular architecture that separates the user interface, computer vision, exercise tracking, coaching intelligence, and data persistence.

```text
                  ┌────────────────────────┐
                  │      AI GYM COACH      │
                  │    Streamlit App       │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │    User Authentication │
                  │    Session Management  │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │     Workout Planner    │
                  │ Exercise / Sets / Reps │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │     Webcam Streaming   │
                  │         WebRTC         │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │   Computer Vision      │
                  │   Pose Detection       │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │   Exercise Analysis    │
                  │   Rep / Set Tracking   │
                  │   Form Evaluation      │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │     AI Coach           │
                  │      Groq LLM          │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │   Text-to-Speech       │
                  │   Voice Feedback       │
                  └───────────┬────────────┘
                              │
                  ┌───────────▼────────────┐
                  │    Workout Database    │
                  │    History & Metrics   │
                  └────────────────────────┘
```

---

## 📂 Project Structure

The repository is organized into modular directories to keep the application maintainable and scalable.

```text
AI-GYM-COACH/
│
├── core/
│
├── detectors/
│
├── images/
│
├── ml_models/
│
├── services/
│   │
│   ├── auth/
│   │   └── login_wall.py
│   │
│   ├── coaching/
│   │   ├── llm.py
│   │   ├── tts.py
│   │   └── voice_pipeline.py
│   │
│   ├── config/
│   │   └── workout_config.py
│   │
│   ├── persistance/
│   │   └── exercise_repository.py
│   │
│   ├── state/
│   │   └── session_defaults.py
│   │
│   ├── tracking/
│   │   └── metrics.py
│   │
│   ├── ui/
│   │   └── style_loader.py
│   │
│   └── vision/
│       └── exercise_video_processor.py
│
├── static/
│   ├── style.css
│   └── source-sans.otf
│
├── main.py
│
├── packages.txt
│
├── requirements.txt
│
└── .gitignore
```

### 📁 Important Directories

**`core/`**
- Contains core application-related modules.

**`detectors/`**
- Contains detection-related components.

**`images/`**
- Stores image assets used by the project.

**`ml_models/`**
- Contains machine learning model-related resources.

**`services/`**
- Contains the main application services and business logic.

**`services/auth/`**
- Handles user authentication.

**`services/coaching/`**
- Implements AI coaching, text-to-speech, and voice processing.

**`services/config/`**
- Stores exercise configuration and supported exercise options.

**`services/persistance/`**
- Handles database initialization and workout data retrieval.

**`services/state/`**
- Manages application session defaults.

**`services/tracking/`**
- Synchronizes exercise metrics from the video processor.

**`services/ui/`**
- Loads custom CSS and interface styling.

**`services/vision/`**
- Contains the real-time exercise video processing pipeline.

**`static/`**
- Contains application styling and font assets.

---

## ⚙️ How The Project Works

### Step 1: User Login

1. The user opens the AI Gym Coach application.
2. The login interface is displayed.
3. The user authenticates through the login system.
4. The application initializes the user's session.

### Step 2: Create a Workout Plan

The user selects a workout from the sidebar.

The user can configure:

- Exercise type.
- Number of sets.
- Repetitions per set.

After configuring the workout, the user clicks the **Start Workout** button.

### Step 3: Activate the Webcam

1. The application activates the webcam.
2. WebRTC captures the live video stream.
3. Video frames are passed to the exercise video processor.
4. The vision pipeline analyzes the user's movements.

### Step 4: Analyze Body Movements

The computer vision pipeline evaluates exercise-specific body movements.

For example:

**Squats**
- Monitors knee angles.
- Evaluates back angles.
- Checks squat depth.

**Push-ups**
- Monitors elbow angles.
- Evaluates body alignment.
- Checks hip positioning.

**Biceps Curls**
- Tracks elbow angles.
- Monitors shoulder stability.
- Detects excessive swinging.

**Shoulder Press**
- Monitors elbow angles.
- Checks arm extension.
- Evaluates back arch.

**Lunges**
- Tracks front knee angles.
- Evaluates torso positioning.
- Checks balance.

### Step 5: Automatic Repetition Counting

The system analyzes movement changes and identifies completed repetitions.

The workout tracking system updates:

- Current repetitions.
- Total repetitions.
- Current set progress.
- Completed sets.

All metrics are synchronized with the Streamlit interface.

### Step 6: AI Coaching Feedback

The application sends relevant workout events and exercise metrics to the AI coaching pipeline.

The LLM generates contextual feedback based on the workout state.

For example, the coach can provide guidance about maintaining correct exercise form and completing workout targets.

### Step 7: Voice Feedback

The generated coaching message is passed to the Text-to-Speech component.

The audio is played automatically, allowing users to receive feedback while exercising.

### Step 8: Save Workout History

After workout activity is completed, the application maintains workout information.

The history includes:

- Exercise name.
- Total repetitions.
- Completed sets.
- Workout duration.
- Workout date.

Users can view their previous workout summaries in the Workout History section.

---

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or compatible version.
- Git.
- pip (
