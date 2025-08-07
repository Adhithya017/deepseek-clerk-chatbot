# DeepSeek Clerk Chatbot 🤖

A powerful AI chatbot clone of [DeepSeek](https://deepseek.com), integrated with **Clerk authentication**, **MongoDB**, and OpenAI-like APIs to deliver a seamless conversational experience.

---

## 🔥 Features

- 🧠 Real-time AI chat powered by DeepSeek / OpenAI APIs
- 🔐 User authentication via [Clerk](https://clerk.dev)
- 💾 MongoDB integration for storing chat history
- 🌐 Next.js 14 App Router
- 🎨 Tailwind CSS for sleek UI
- ⚡ Fully responsive and fast
- ✨ Beautiful sidebar with chat controls and icons

---

## 🛠️ Tech Stack

- **Next.js 14** (App Router)
- **React.js**
- **Tailwind CSS**
- **Clerk Auth**
- **MongoDB + Mongoose**
- **DeepSeek / OpenAI API**

---

## 🧪 Local Development

### 1. Clone the repository

```bash
git clone https://github.com/Adhithya017/deepseek-clerk-chatbot.git
cd deepseek-clerk-chatbot

npm install
# or
yarn install

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
MONGODB_URI=your_mongo_uri
SIGNING_SECRET=your_webhook_secret
DEEPSEEK_API_KEY=your_deepseek_or_openai_api_key


npm run dev

