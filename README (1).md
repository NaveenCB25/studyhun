# 🎓 Student-AI-Hub

> **An AI-powered platform to supercharge student learning, revision, and placement preparation.**

[![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

## 📖 Description

**Student-AI-Hub** is a full-stack, AI-powered web application built with **Next.js 14** that serves as an all-in-one academic companion for students. Whether you're preparing for exams, summarizing lengthy notes, generating flashcards, or gearing up for campus placements — Student-AI-Hub has you covered. Powered by cutting-edge AI APIs and a robust backend, it transforms the way students study and prepare.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **Authentication** | Secure sign-up/login via Supabase Auth |
| 📄 **PDF Upload & Storage** | Upload study material; stored securely in Supabase Storage |
| 🃏 **Flashcard Generator** | AI-generated flashcards from your uploaded PDFs or notes |
| 📝 **Notes Summarizer** | Summarize lengthy notes into concise key points using AI |
| 🎯 **Placement Predictor** | Predict placement chances using a trained ML model on Kaggle datasets |
| 🤖 **AI Chatbot** | Real-time AI chatbot powered by Groq API for instant academic help |

---

## 🛠️ Tech Stack

### Frontend
- ⚡ **Next.js 14** — App Router, Server Components, API Routes
- 🎨 **Tailwind CSS** — Utility-first styling

### Backend & Database
- 🗄️ **Supabase** — PostgreSQL database, Auth, and File Storage

### AI & ML
- 🤗 **Hugging Face API** — Flashcard generation & Notes summarization
- ⚡ **Groq API** — Ultra-fast AI chatbot (LLaMA 3)
- 📊 **Kaggle Dataset** — Placement prediction ML model

---

## 📁 Project Structure

```
Student-AI-Hub/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.jsx
│   │   └── signup/
│   │       └── page.jsx
│   ├── dashboard/
│   │   └── page.jsx
│   ├── flashcards/
│   │   └── page.jsx
│   ├── summarizer/
│   │   └── page.jsx
│   ├── placement/
│   │   └── page.jsx
│   ├── chatbot/
│   │   └── page.jsx
│   ├── layout.jsx
│   └── page.jsx
├── components/
│   ├── ui/
│   │   ├── Button.jsx
│   │   ├── Card.jsx
│   │   └── Navbar.jsx
│   ├── Flashcard.jsx
│   ├── ChatWindow.jsx
│   └── PDFUploader.jsx
├── lib/
│   ├── supabaseClient.js
│   ├── groqClient.js
│   └── huggingface.js
├── public/
│   └── assets/
├── .env.local
├── next.config.js
├── tailwind.config.js
├── package.json
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) `v18+`
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- A [Supabase](https://supabase.com/) account
- A [Groq](https://console.groq.com/) API key
- A [Hugging Face](https://huggingface.co/) API token

---

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Student-AI-Hub.git
cd Student-AI-Hub
```

### 2️⃣ Install Dependencies

```bash
npm install
# or
yarn install
```

### 3️⃣ Configure Environment Variables

Create a `.env.local` file in the root directory:

```bash
cp .env.example .env.local
```

Fill in your credentials (see [Environment Variables](#-environment-variables) below).

### 4️⃣ Run the Development Server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. 🎉

### 5️⃣ Build for Production

```bash
npm run build
npm start
```

---

## 🔑 Environment Variables

Create a `.env.local` file in the root of your project and add the following:

```env
# ── Supabase ──────────────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# ── Groq API ──────────────────────────────────────────
GROQ_API_KEY=your_groq_api_key

# ── Hugging Face API ──────────────────────────────────
HUGGINGFACE_API_TOKEN=your_huggingface_api_token

# ── App ───────────────────────────────────────────────
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret
```

> ⚠️ **Never commit your `.env.local` file to version control.** It is already included in `.gitignore`.

---

## 📸 Screenshots

> _Screenshots will be added after the first stable release._

| Page | Preview |
|---|---|
| 🏠 Landing Page | ![Landing Page](public/assets/screenshots/landing.png) |
| 📊 Dashboard | ![Dashboard](public/assets/screenshots/dashboard.png) |
| 🃏 Flashcard Generator | ![Flashcards](public/assets/screenshots/flashcards.png) |
| 📝 Notes Summarizer | ![Summarizer](public/assets/screenshots/summarizer.png) |
| 🤖 AI Chatbot | ![Chatbot](public/assets/screenshots/chatbot.png) |
| 🎯 Placement Predictor | ![Placement](public/assets/screenshots/placement.png) |

---

## 🔮 Future Improvements

- [ ] 🌐 Multi-language support for notes and summaries
- [ ] 📅 Smart study planner with calendar integration
- [ ] 🧠 Spaced repetition algorithm for flashcard reviews
- [ ] 📊 Analytics dashboard to track study progress
- [ ] 🔔 Exam reminders and push notifications
- [ ] 📱 Progressive Web App (PWA) support
- [ ] 🤝 Collaborative study rooms with real-time sync
- [ ] 🎙️ Voice-to-text note input

---

## 🤝 Contributing

Contributions are what make open source amazing! Here's how you can help:

1. **Fork** the repository
2. **Create** your feature branch:
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit** your changes:
   ```bash
   git commit -m "Add: some AmazingFeature"
   ```
4. **Push** to the branch:
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request** 🚀

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for our code of conduct and contribution guidelines.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License © 2025 Your Name
```

---

## 👨‍💻 Author

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/your-username">
        <img src="https://github.com/your-username.png" width="100px" alt="Author Avatar"/><br/>
        <sub><b>Your Name</b></sub>
      </a><br/>
      <a href="https://linkedin.com/in/your-linkedin">LinkedIn</a> •
      <a href="mailto:your@email.com">Email</a> •
      <a href="https://github.com/your-username">GitHub</a>
    </td>
  </tr>
</table>

---

<div align="center">

⭐ **If you found this project helpful, please give it a star!** ⭐

Made with ❤️ and ☕ for students, by a student.

</div>
