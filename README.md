<div align="center">

# 🤖 AI Coding Mentor
### *Intelligent Real-Time Code Review, Debugging & Algorithmic Guidance Platform*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

---

## 📌 Overview

**AI Coding Mentor** is a full-stack, client-server educational platform engineered to accelerate programming mastery through automated static diagnostics and AI-driven mentorship. Rather than handing out direct answers, the platform analyzes user-submitted code in real time—pinpointing syntax errors, logical bottlenecks, and edge-case flaws—while delivering **progressive, context-aware hints** that build genuine algorithmic intuition.

---

## ✨ Key Features

| Module | What It Delivers |
| :--- | :--- |
| **🔐 Authentication & Profiles** | Secure user registration, login, and personalized developer dashboards backed by MySQL. |
| **🔍 Real-Time AI Code Review** | Instant evaluation of submitted source code to detect bugs, anti-patterns, and suboptimal logic. |
| **💡 Progressive Hint Engine** | Step-by-step, non-spoiler hints and optimization suggestions tailored to the learner's current code state. |
| **🎯 Tiered Coding Challenges** | Curated practice problems organized across beginner, intermediate, and advanced difficulty levels. |
| **📊 Performance Analytics** | Persistent progress tracking that logs solved challenges, submission history, and skill growth over time. |
| **📱 Responsive Cross-Device UI** | Clean, adaptive Bootstrap interface engineered for seamless use across desktop, tablet, and mobile screens. |

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────┐
│         Responsive Client Layer         │
│   (HTML5 • CSS3 • JavaScript • BS5)     │
└────────────────────┬────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────┐
│     Application & Session Controller    │
│                 (PHP)                   │
└──────────┬────────────────────┬─────────┘
           │                    │
           ▼                    ▼
┌─────────────────────┐ ┌─────────────────────────┐
│   MySQL Database    │ │   AI Inference Engine   │
│ (Users, Challenges, │ │  (Python + Third-Party  │
│  Progress Metrics)  │ │   Generative AI API)    │
└─────────────────────┘ └─────────────────────────┘


🛠️ Tech Stack
Frontend: HTML5, CSS3, JavaScript (ES6+), Bootstrap

Backend: PHP (Client–Server Architecture)

AI & Inference Layer: Python (main.py, api.py), Third-Party AI API

Database: MySQL


