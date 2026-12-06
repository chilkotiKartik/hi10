<div align="center">

# 🧠 Em-Sphere (`hi10`) — Where Emotions Meet Learning

**Career-specific, mood-responsive AI-powered learning, mentorship, and career-simulation platform.**

[![Live Demo](https://img.shields.io/badge/Live_Site-hi10.vercel.app-6366F1?style=flat-square&logo=vercel&logoColor=white)](https://hi10.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**Em-Sphere** adapts learning pathways to both a student's **career goals** and **emotional state**. Built with Next.js App Router, it brings together mood detection, voice interaction, AI mentorship, skill tracking, resume building, and startup incubation tools in a single workspace.

## ✨ Platform Modules

| Route | Module | Highlights |
|---|---|---|
| `/dashboard` | **Learner Hub** | Personalized learning path, achievement system, and analytics |
| `/career-simulator` | **Career Simulator** | Interactive role & career-path exploration |
| `/mentors` | **AI Mentorship** | Mentor matching algorithm, personality customizer, skill visualization & voice |
| `/missions` & `/skills` | **Missions & Skills** | Gamified skill trees and interactive learning games |
| `/resume-builder` | **Resume Builder** | Guided student resume creation |
| `/incubation` & `/teams` | **Incubation & Teams** | Teammate finder and project incubation |
| `/journal` & `/time-capsule` | **Reflection** | Guided student journal and future time-capsule notes |

## 🛠️ Core Capabilities

- **Emotion & Mood Adaptation:** `EmotionProvider`, `EmotionModeSwitcher`, and `MoodDetector`.
- **Voice & AI Guidance:** `AIChatbot`, `ChatbotAssistant`, `ThemeChatbot`, `VoiceGuide`, and `VoiceInteraction`.
- **Multi-Language & Theme Support:** `LanguageProvider`, `LanguageSwitcher`, and dark/light `ThemeProvider`.

## 🚀 Getting Started

```bash
pnpm install        # or npm install
pnpm dev            # http://localhost:3000
```

Production build:

```bash
pnpm build && pnpm start
```
