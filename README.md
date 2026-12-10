# DevCoach AI 🎯

**A personal development dashboard that brings daily check-ins, career planning, productivity tools and personal growth together in one app.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?logo=pwa&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## About

DevCoach AI is a web-based personal development platform designed to help professionals accelerate their career growth and personal improvement journey. Most productivity apps cover only one piece of the puzzle. DevCoach AI combines career development, personal growth and productivity tools in one cohesive app, so users can track how they feel, what they achieved and where they are heading, all in one place.

## Features

### Daily check-ins
- Track mood, energy, focus and stress levels (1–10 scale)
- Log daily accomplishments and challenges
- Set tomorrow's goals for continuous momentum

### Career development
- Skills assessment and development tracking
- Networking goals and progress monitoring
- Career recommendations with concrete action items
- Recommended resources and upcoming events

### Productivity tools
- Built-in Pomodoro timer (25-minute sessions) for focused work
- Productivity technique recommendations
- Daily routine and time-management tips

### Personal growth
- Learning resource recommendations and weekly learning objectives
- Goal setting and milestone tracking
- Daily motivational quotes with configurable reminder time
- Achievement stats and progress monitoring

### Smart features
- **Fresh Start Plan**: a step-by-step guide for beginners (assess, set 3–6 month goals, action steps, resources)
- **Onboarding** flow for new users
- **Dark / light mode**
- **PWA support**: web app manifest, service worker and an install prompt
- **Responsive design** for desktop and mobile
- **Google sign-in** with a built-in **demo mode** when no Google Client ID is configured

> **Note:** DevCoach AI is currently a front-end-only app. User data (check-ins, goals, preferences) is stored in the browser's `localStorage`, and recommendations come from curated content built into the app.

## Tech Stack

- **Framework:** React 18 + TypeScript
- **Build tool:** Vite
- **Styling:** Tailwind CSS (class-based dark mode)
- **Icons:** Lucide React
- **Auth:** Google Identity Services (optional), demo mode fallback
- **Linting:** ESLint + typescript-eslint

## Getting Started

The app lives in a nested folder, `Dev coach AI/project`. Note the spaces in the folder name, so keep the quotes.

### Prerequisites

- Node.js 18+ and npm

### Install and run

```bash
git clone https://github.com/Bulbulsingh11/Dev-coach-AI-project.git
cd "Dev-coach-AI-project/Dev coach AI/project"
npm install
npm run dev
```

Then open the URL Vite prints (by default `http://localhost:5173`).

### Other scripts

```bash
npm run build     # production build into dist/
npm run preview   # preview the production build
npm run lint      # run ESLint
```

### Environment variables (optional)

| Variable | Purpose |
| --- | --- |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth Client ID for real Google sign-in |

To use it, create a `.env` file inside `Dev coach AI/project`. If the variable is not set, the app runs in **demo mode** and you can sign in with a demo account.

## Project Structure

```
Dev-coach-AI-project/
└── Dev coach AI/
    └── project/
        ├── index.html            # Registers the service worker
        ├── public/               # PWA manifest, service worker, icon
        ├── src/
        │   ├── App.tsx           # Auth gate, tab navigation, layout
        │   ├── components/
        │   │   ├── Auth/         # Sign-in screen (Google + demo mode)
        │   │   ├── Dashboard/    # Stats, progress chart, quick actions, recent activity
        │   │   ├── DailyCheckin/ # Mood / energy / focus / stress check-ins
        │   │   ├── Career/       # Skills, networking, recommendations, events
        │   │   ├── Productivity/ # Pomodoro timer and techniques
        │   │   ├── PersonalGrowth/
        │   │   ├── FreshStart/   # Beginner's Fresh Start Plan
        │   │   ├── Onboarding/
        │   │   └── Settings/
        │   ├── contexts/         # Theme (dark/light) context
        │   ├── hooks/            # Google auth, localStorage, quotes, onboarding
        │   ├── data/mockData.ts  # Built-in recommendations and sample content
        │   └── types/
        ├── package.json
        └── vite.config.ts
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Author

**Bulbul Singh**: [github.com/Bulbulsingh11](https://github.com/Bulbulsingh11)
