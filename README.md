# 🧠 CortexAI — Intelligent Study Companion

> **A focused, AI-powered study workspace for students in Classes 5–12.**  
> Learn • Practice • Organize • Remember • Improve — all in one lightweight web app.

<p align="center">
  <a href="https://cortexxxai.netlify.app">
    <img src="https://img.shields.io/badge/🚀_Live_App-CortexAI-111827?style=for-the-badge" alt="CortexAI Live App">
  </a>
  <img src="https://img.shields.io/badge/AI-OpenRouter-6d28d9?style=for-the-badge" alt="OpenRouter">
  <img src="https://img.shields.io/badge/Architecture-Client--Side-0f766e?style=for-the-badge" alt="Client Side">
  <img src="https://img.shields.io/badge/Storage-localStorage-f59e0b?style=for-the-badge" alt="localStorage">
  <img src="https://img.shields.io/badge/Hosting-Netlify-14b8a6?style=for-the-badge" alt="Netlify">
</p>

---

## 🌐 Live Application

### 👉 [Open CortexAI](https://cortexxxai.netlify.app)

CortexAI is designed as a **single-page, browser-first study companion** that brings tutoring, practice, notes, planning, flashcards, focus sessions, and gamification together in one place.

---

## ✨ What is CortexAI?

**CortexAI** is a lightweight study platform built for students from **Class 5 to Class 12**.

Instead of switching between separate apps for asking questions, making notes, creating quizzes, studying flashcards, planning tasks, and tracking progress, CortexAI puts these workflows into one study environment.

### 🎯 Core idea

> **Turn studying into a structured, interactive, and motivating experience.**

CortexAI combines:

- 🤖 AI tutoring
- 📝 Smart notes
- ✍️ Handwritten / stylus notes
- 🧠 Flashcards
- 🧪 AI-generated practice quizzes
- ⏱️ Pomodoro focus sessions
- 📅 Tasks and goals
- 🏆 XP, levels, achievements, and daily quests
- 🛠️ AI-powered study tools
- 💬 Persistent conversation history
- 🎨 Light/dark themes and adjustable text size

The project is intentionally **local-first and backend-free**. Persistent student data is kept in the browser, while AI requests go directly from the user's browser to the selected OpenRouter model.

---

# 🚀 Features

## 🤖 AI Tutor

CortexAI includes a subject-focused AI tutor for:

- ➗ Mathematics
- ⚛️ Physics
- 🧪 Chemistry
- 🧬 Biology
- 🏛️ History
- 🌍 Geography
- 📖 English
- 💻 Computer Science
- 💰 Economics
- 🇮🇳 Hindi
- 🕉️ Sanskrit

### 💬 Real conversation context

The tutor can use recent messages from the current conversation, allowing natural follow-up questions instead of treating every message as completely independent.

A **Conversation Memory** setting can also be disabled when independent responses are preferred.

---

## 🧠 Bring Your Own AI Key

CortexAI does **not** rely on a shared application-wide API key.

Users connect their own OpenRouter API key from:

**Profile → AI Settings**

This enables users to select their preferred model.

### 🔀 Model flexibility

The application supports:

- ⚡ Quick-select model options
- 🆓 Free model options where available
- 💎 Paid model options where available
- 🔧 Custom OpenRouter model IDs

Examples represented in the current project include models/options such as:

- Nemotron
- Gemini Flash
- Llama 3.3
- DeepSeek
- GPT-4o mini
- Claude Haiku

> Model availability and pricing are controlled by OpenRouter and can change independently of CortexAI.

---

# 💬 Conversation History

CortexAI supports multiple saved AI conversations instead of one permanent chat.

Users can:

- ➕ Start a new conversation
- 📂 Reopen previous conversations
- 🗑️ Delete conversations
- 🔎 Identify conversations through their first question, subject, and date

Each conversation maintains its own message history.

The application also includes migration support for older single-conversation data so existing chats are not unnecessarily lost during the transition to multi-conversation history.

---

# 📝 Notes

CortexAI supports both **text notes and handwritten notes**.

### 📄 Text notes

- 🎨 Color coding
- 🏷️ Tags
- 🔎 Search
- 💾 Local persistence

### ✍️ Handwritten notes

The handwriting canvas supports:

- 🖊️ Pen input
- 🎨 Pen color
- 📏 Adjustable stroke width
- 🧽 Eraser
- ↩️ Undo
- 🗑️ Clear
- 🖱️ Mouse input
- 👆 Finger input
- ✍️ Stylus / S-Pen input
- 💨 Pressure sensitivity where supported

Handwritten notes display thumbnails in the notes grid and can be opened in a larger view.

Because drawings do not contain normal text, the AI summarize action is automatically hidden for handwritten drawings.

---

# 🧪 AI Practice & Exam Mode

Generate AI-powered multiple-choice practice questions based on the selected subject/topic.

### Practice features

- 🧠 AI-generated MCQs
- ⏱️ Optional timed **Exam Mode**
- 📊 Practice-oriented workflow
- 🔄 Reliable question extraction even when an AI model surrounds JSON output with additional text

---

# 🗂️ Flashcards

CortexAI includes a flip-to-reveal flashcard system.

### Flashcard features

- 🔄 Flip-to-reveal interaction
- 🧠 Mastery tracking
- 📚 Study-friendly review workflow
- 💾 Local persistence

---

# 🛠️ AI Study Tools

The AI Tools panel provides focused actions for pasted text or a topic.

Available tools include:

| Tool | Purpose |
|---|---|
| 📌 Summary | Condense longer content |
| 🔑 Key Points | Extract important ideas |
| 💡 Explain | Explain a concept |
| 🧪 Quiz | Generate questions |
| 🧠 Mind Map | Organize concepts |
| 🪄 Mnemonics | Create memory aids |
| 📚 Vocabulary | Work with important terms |

---

# 📅 Plan & Productivity

The **Plan** area combines organization and focus.

### 📋 Tasks

- Create and manage study tasks
- Track upcoming work
- Connect activity with the achievement system

### 🎯 Goals

Keep study objectives visible alongside daily tasks.

### ⏱️ Pomodoro Timer

CortexAI includes a Pomodoro focus timer designed to encourage concentrated study sessions.

Completed focus sessions can also contribute to XP and progression.

---

# 🏆 Gamification

CortexAI turns real study activity into measurable progression.

## ⭐ XP & Levels

XP can be earned through activities such as:

- 🤖 Chatting with the AI tutor
- 🧪 Taking quizzes
- 🧠 Reviewing flashcards
- 📝 Saving notes
- 🛠️ Using AI tools
- 📋 Completing tasks
- ⏱️ Finishing Pomodoro sessions

## 🏅 Achievements

The current system includes:

- **18 unlockable achievements**
- **4 daily quests**
- 🔥 Study streak tracking
- 🎉 Achievement unlock notifications/toasts

The goal is to make progress visible without turning studying into a complicated game.

---

# 🎨 UI / UX

CortexAI has received multiple rounds of interface and usability improvements.

### 🌫️ Liquid-glass navigation

The bottom navigation uses a frosted-glass inspired visual treatment with:

- Smooth animated tab highlighting
- Subtle ambient sheen
- Modern rounded UI language

### 🔤 Adjustable text size

Text sizing was moved from fixed pixel sizing toward relative units so the in-app text-size control scales the interface more consistently.

### 🌗 Themes

- ☀️ Light mode
- 🌙 Dark mode

### 🙂 Friendly iconography

Emoji and iconography are used throughout the interface to make navigation and actions easier to scan.

---

# 🧾 Markdown-Aware AI Responses

AI output and quiz content support formatted content including:

- **Bold**
- *Italics*
- `Inline code`
- Code blocks
- Links
- Lists

The renderer is designed to escape model-generated HTML and expose only a restricted set of safe formatting elements rather than allowing arbitrary markup or scripts to execute.

---

# 🔐 Privacy & Data Architecture

CortexAI is designed around a **local-first architecture**.

### 📦 What is stored locally?

The current application stores persistent data in browser `localStorage`, including:

- 👤 Local account information
- 📝 Notes
- 📋 Tasks
- 🎯 Goals
- 🧠 Flashcards
- 💬 Chat history
- 🏆 Achievements
- 🔥 Study progress/streak information
- 🔑 OpenRouter API key
- ⚙️ AI model selection
- 🎨 Relevant application preferences

### 🌐 Where does AI data go?

There is **no CortexAI backend server** in the current architecture.

AI requests are sent directly from the browser to **OpenRouter**, using the user's own API key and selected model.

Therefore:

> **CortexAI itself does not operate a server-side database for the student's study data.**

### ⚠️ Important local-storage limitation

Because the current application is browser-local:

- Clearing browser/site data can delete saved CortexAI data.
- Data does not currently synchronize automatically between devices or browsers.
- Losing browser storage can mean losing locally stored study data.

Users should therefore treat the current release as a **local-first application rather than a cloud backup service**.

---

# 🔑 Setting Up AI

AI-powered features require the user to provide an OpenRouter API key.

### 1️⃣ Open CortexAI

Go to:

**[cortexxxai.netlify.app](https://cortexxxai.netlify.app)**

### 2️⃣ Open AI Settings

Go to:

**Profile → AI Settings**

### 3️⃣ Get an OpenRouter key

Create/manage a key through:

**[OpenRouter API Keys](https://openrouter.ai/keys)**

### 4️⃣ Add the key

Paste the key into CortexAI and select a model if desired.

### 5️⃣ Start learning

AI-powered areas such as:

- 🤖 Tutor
- 🧪 Practice
- 🛠️ AI Tools

can then use the selected model.

> **Security note:** Because the current app is client-side, the API key is stored in the browser and used directly for requests. Users should understand the security implications of storing an API key in client-side storage and should use their OpenRouter account controls accordingly.

---

# 🧭 App Structure

| Section | What it does |
|---|---|
| 🏠 **Home** | Overview, quick actions, XP/level, upcoming tasks |
| 🤖 **Tutor** | Subject-based AI tutoring and conversations |
| 📅 **Plan** | Tasks, goals, and Pomodoro focus timer |
| 🧪 **Practice** | AI-generated quizzes and optional Exam Mode |
| 📝 **Notes** | Text and handwritten notes |
| 🗂️ **Cards** | Flashcards and mastery tracking |
| 🛠️ **Tools** | One-off AI study actions |
| 👤 **Profile** | Account, AI settings, achievements, preferences |

---

# 👤 Local Accounts

CortexAI includes a local multi-account experience.

Users can:

- 🆕 Sign up
- 🔐 Log in
- 👤 Set a name
- 🎓 Select a class level from **Class 5–12**

The account information is stored locally on the device rather than being backed by a remote CortexAI authentication server.

---

# 🛡️ Reliability & Engineering Improvements

The project has received several reliability fixes.

### 💾 Safer persistence

A previous data-saving race condition could cause data to be lost when a user reloaded or closed the page immediately after an important action.

High-priority operations now write immediately, including:

- Chat messages
- Notes
- Deletions

### 🧪 More reliable quiz parsing

Quiz generation is designed to continue working even if the AI model adds extra text around the expected JSON response.

### 🚀 Startup stability

Startup-ordering issues affecting returning/local users have been addressed.

### ⚠️ Storage warning

The app can display a friendly warning when browser storage becomes full rather than failing silently.

---

# 🏗️ Architecture

CortexAI is intentionally simple.

```text
┌─────────────────────────────────────────────┐
│                 CortexAI                    │
│          Single-Page Web Application         │
├─────────────────────────────────────────────┤
│                                             │
│  UI / UX                                    │
│  ├── Home                                   │
│  ├── Tutor                                  │
│  ├── Plan                                   │
│  ├── Practice                               │
│  ├── Notes                                  │
│  ├── Cards                                  │
│  ├── Tools                                  │
│  └── Profile                                │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  Browser Storage                            │
│  └── localStorage                           │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  AI Layer                                   │
│  └── OpenRouter API                         │
│       └── User-selected model               │
│                                             │
└─────────────────────────────────────────────┘
```

### Current technical model

- 📄 Single-file HTML/CSS/JavaScript application
- 🚫 No build step
- 🚫 No CortexAI backend
- 🌐 Static hosting
- 💾 Browser `localStorage`
- 🤖 OpenRouter API for AI functionality
- ☁️ Hosted on Netlify

---

# 🧰 Technology

| Layer | Current implementation |
|---|---|
| Frontend | HTML + CSS + JavaScript |
| Application model | Single-page client-side application |
| AI gateway | OpenRouter API |
| Data persistence | Browser `localStorage` |
| Handwriting input | Pointer Events API |
| Hosting | Netlify |
| Backend | None |

---

# 📱 Device Experience

The application is designed to work across common browser input methods.

### 🖥️ Desktop

- Mouse
- Keyboard
- Full web interface

### 📱 Mobile

- Touch interaction
- Responsive study workflow
- Mobile-friendly navigation

### 📲 Tablet / Stylus

- Finger drawing
- Mouse input
- Stylus / S-Pen
- Pressure sensitivity where supported

---

# 🔮 Roadmap

The current project identifies several future directions.

## ☁️ Cloud Sync & Backup

Optional synchronization so study data can follow a student between devices while preserving the local-first philosophy.

## 📤 Import / Export

Potential support for exporting and importing:

- Notes
- Flashcards
- Chat history
- Portable backups

Possible formats include:

- Markdown
- PDF
- Portable backup files

## ✍️ Advanced Handwriting

Potential additions:

- Multiple pages per note
- Shape recognition
- AI handwriting-to-text conversion

## 👥 Collaborative Study

Potential shared-study features:

- Shared flashcard decks
- Shared notes

## 📡 Offline-First / PWA

Potential:

- Service worker
- Installable Progressive Web App
- Better offline support

## 📊 Advanced Analytics

Potential subject-level performance analytics and longer-term study trends.

## ♿ Accessibility

Planned improvement areas include:

- Screen-reader support
- Better keyboard navigation
- Broader accessibility review

## 🧪 Automated Testing

Automated test coverage to make future changes safer and reduce regressions.

---

# 🔒 Current Limitations

CortexAI is intentionally lightweight, but the current architecture has trade-offs.

- ☁️ No cloud synchronization
- 💾 Browser storage can be lost if site data is cleared
- 📱 Data does not automatically move between browsers/devices
- 🔑 Users must provide their own OpenRouter API key for AI features
- 🌐 AI functionality depends on the selected OpenRouter model/service
- 📴 Full offline/PWA support is not yet implemented
- 👥 Collaborative study features are not yet implemented

---

# 🚀 Getting Started

Because the current application is a single-file HTML/CSS/JavaScript project with no build step, local development can be simple.

### Clone the repository

```bash
git clone https://github.com/noturtrishanjit/CortexAi.git
cd CortexAi
```

### Run locally

Open the main HTML file in a modern browser, or serve the directory using any simple static web server.

For example:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

> Replace the repository/project placeholders above with the actual GitHub repository details.

---

# 🌍 Deployment

CortexAI is currently hosted as a static site on **Netlify**.

A static deployment works well with the current architecture because the application does not require a CortexAI backend server.

### Deployment flow

```text
GitHub Repository
       │
       ▼
   Static Files
       │
       ▼
     Netlify
       │
       ▼
  CortexAI Web App
```

---

# 🎓 Designed For

CortexAI is currently designed primarily for:

- 👦 Class 5–8 students
- 🧑‍🎓 Class 9–10 students
- 🎓 Class 11–12 students
- 📚 Independent learners
- ✍️ Students who prefer handwritten notes
- 🧠 Students who benefit from active recall and flashcards
- ⏱️ Students who use focused study sessions

---

# 💡 Product Philosophy

CortexAI is built around a few simple principles:

### 🧠 Learn actively

Don't just read — ask, practice, recall, explain, and test yourself.

### 🎯 Keep everything together

Tutor + practice + notes + planning + flashcards + focus in one workspace.

### 🔐 Local-first by default

Keep student data in the browser rather than requiring a CortexAI cloud account.

### 🪶 Stay lightweight

A simple client-side architecture means less infrastructure and fewer moving parts.

### 🏆 Make progress visible

XP, achievements, quests, and streaks provide feedback around real study activity.

---

# 📌 Project Status

**CortexAI is an actively evolving student-study web application.**

The current release already includes the core study loop:

```text
Learn
  ↓
Ask the AI Tutor
  ↓
Take Notes
  ↓
Create / Review Flashcards
  ↓
Practice with Quizzes
  ↓
Focus with Pomodoro
  ↓
Complete Tasks
  ↓
Earn XP & Achievements
  ↓
Repeat 🔁
```

---

# 🤝 Contributing

Contributions, ideas, bug reports, UI improvements, accessibility suggestions, and feature proposals are welcome.

If you are working on the project:

1. 🍴 Fork the repository
2. 🌿 Create a feature branch
3. 🛠️ Make your changes
4. 🧪 Test the affected functionality
5. 💾 Commit your changes
6. 📤 Open a Pull Request

For major feature changes, consider opening an issue first so the direction can be discussed.

---

# 🐛 Bug Reports & Feature Requests

When reporting an issue, include:

- 🌐 Browser and version
- 📱 Device/platform
- 🔁 Steps to reproduce
- ❌ Expected behavior
- ⚠️ Actual behavior
- 📸 Screenshots where useful
- 🤖 AI model used, if the issue involves AI output

Never include or publish your OpenRouter API key in an issue, screenshot, commit, or pull request.

---

# ⚠️ AI Usage Notice

CortexAI connects users to third-party AI models through OpenRouter.

AI-generated answers can contain mistakes, omissions, or misleading information.

Students should:

- 🔎 Verify important information
- 📚 Use textbooks and trusted educational resources where appropriate
- 🧠 Treat AI as a study assistant rather than an unquestionable authority

Model behavior, availability, pricing, and limits may change independently of CortexAI.

---

# 🔐 Security Note

Because the current architecture is fully client-side:

> **Do not hard-code a private/shared OpenRouter API key into the public source code.**

CortexAI's current BYOK design avoids shipping a shared API key with the application.

If you fork or deploy the project, keep the same principle in mind.

---

# ❤️ CortexAI

**Built to make studying more focused, interactive, organized, and personal.**

> **Your study space. Your pace. Your progress. 🧠⚡**

### 🔗 Links

- 🚀 **Live App:** https://cortexxxai.netlify.app
- 🔑 **OpenRouter:** https://openrouter.ai
- 🔐 **OpenRouter API Keys:** https://openrouter.ai/keys

---

<p align="center">
  <strong>🧠 CortexAI</strong><br>
  <sub>Intelligent Study Companion • Class 5–12</sub>
</p>ad@
