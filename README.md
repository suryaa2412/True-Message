# 🚀 TruMsg – AI-Powered Anonymous Messaging Platform

TruMsg is a modern full-stack web application that allows users to receive anonymous messages with the power of AI-driven interactions and smart moderation.

Built using Next.js 16, MongoDB, and AI APIs, TruMsg focuses on privacy, simplicity, and intelligent communication.

---

## ✨ Features

- 🔐 Secure authentication using NextAuth
- 💬 Anonymous messaging system
- 🤖 AI-powered message generation & filtering
- 📧 Email integration using Resend
- 🧠 Smart validation with Zod
- ⚡ Real-time user experience with modern UI
- 🎨 Beautiful UI using Tailwind + ShadCN

---

## 🛠️ Tech Stack

- **Frontend:** Next.js 16, React 19, Tailwind CSS
- **Backend:** Node.js, Next API Routes
- **Database:** MongoDB (Mongoose)
- **Authentication:** NextAuth.js
- **AI Integration:** Google Generative AI / OpenAI
- **Email Service:** Resend
- **Validation:** Zod

---

## 📂 Project Structure
/src
├── app # App router pages
├── components # UI components
├── lib # Utilities & DB connection
├── hooks # Custom hooks


---

## ⚙️ Environment Variables

Create a `.env.local` file and add:
MONGODB_URI=your_mongodb_connection
NEXTAUTH_SECRET=your_secret
RESEND_API_KEY=your_resend_key
GEMINI_API_KEY=your_ai_key


⚠️ Never commit your `.env` file to GitHub.

---

## 🚀 Getting Started

```bash
npm install
npm run dev
Open http://localhost:3000
🧩 Future Improvements
🔔 Real-time notifications

📱 Mobile optimization

🛡️ Advanced moderation using AI

🌐 Public user profiles

🤝 Contributing
Pull requests are welcome! Feel free to open issues for suggestions or improvements.

📜 License
This project is licensed under the MIT License.
