# 🧠 LifeOS AI — Your Visual Second Brain

**Think Better. Organize Smarter. Get Things Done.**

LifeOS AI is an AI-powered productivity and life-mapping platform designed to help users organize their thoughts, manage ideas, and connect information through an interactive visual workspace.

Instead of relying on traditional lists and scattered notes, LifeOS AI provides a visual approach to personal knowledge management, allowing users to structure their information, explore connections, and turn ideas into actionable workflows.

Built using the MERN stack, React Flow, Tailwind CSS, and Groq AI, LifeOS AI explores how artificial intelligence and visual knowledge management can work together to create a more intuitive productivity experience.

---

## 🚀 Live Demo

🌐 **Live Application:** [https://lifeosai.onrender.com](https://lifeosai.onrender.com)

---

## ✨ Key Features

- **Visual Second Brain:** Organize information through an interactive, node-based workspace.
- **Interactive Knowledge Mapping:** Create, connect, and structure ideas using a visual canvas powered by React Flow.
- **AI-Powered Assistance:** Integrate OpenAI to assist users in working with their ideas and information.
- **Life Mapping:** Structure personal goals, ideas, and workflows in a connected visual environment.
- **Dynamic Workspace:** Explore and manage information through an interactive interface.
- **Modern User Interface:** A responsive frontend built with React and Tailwind CSS.

---

## 🛠️ Tech Stack

| Technology   | Purpose                                        |
| ------------ | ---------------------------------------------- |
| React.js     | Frontend development                           |
| Node.js      | Backend runtime                                |
| Express.js   | REST API development                           |
| MongoDB      | Database                                       |
| Tailwind CSS | UI styling                                     |
| React Flow   | Interactive visual canvas and node connections |
| Groq AI      | AI-powered capabilities                        |
| JavaScript   | Application development                        |

---

## 🏗️ Architecture Overview

LifeOS AI follows a MERN-based client-server architecture.

```text
             USER
               |
               ▼
        React Frontend
               |
       ┌───────┴────────┐
       │                │
       ▼                ▼
  Visual Canvas      AI Interface
  (React Flow)           |
       │                 ▼
       │              OpenAI
       │
       ▼
    Express.js
       |
       ▼
     Node.js
       |
       ▼
     MongoDB
```

---

## 💻 Getting Started

Follow these steps to run LifeOS AI locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Karthik-3110/LifeOS-Ai.git

cd LifeOS-Ai
```

### 2. Install Dependencies

Install frontend and backend dependencies separately according to the project structure.

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

### 3. Configure Environment Variables

Create `.env` files in the appropriate frontend and backend directories.

Example configuration:

**Backend `.env`**

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_groq_api_key
```

**Frontend `.env`**

```env
VITE_API_URL=http://localhost:5000
```

Adjust variable names to match the existing application configuration.

### 4. Run the Backend

```bash
cd backend
npm run dev
```

### 5. Run the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

Open the local development URL displayed by Vite.

---

## 📁 Project Highlights

LifeOS AI combines three important concepts:

1. **Knowledge Management:** Bringing ideas and information into one organized environment.
2. **Visual Thinking:** Using connected nodes and visual relationships instead of relying entirely on conventional lists.
3. **Artificial Intelligence:** Integrating AI capabilities to make information management more intelligent.

---

## 🏆 Achievements

**Grand Winner — Devlynix Buildathon 2.0**

- Track: Productivity & Life-Mapping / Visual Second Brain
- Developed as a 72-hour MVP.
- Recognized for building an AI-powered visual second-brain productivity platform.

---

## 🔮 Future Scope

Potential areas of further development include:

- Advanced AI-powered knowledge retrieval.
- Semantic search across personal knowledge.
- Automated idea categorization.
- Intelligent relationship discovery between connected ideas.
- Enhanced personal knowledge analytics.
- More advanced AI-assisted workflows.

---

## 👨‍💻 Developer

**Karthik Venkatesh Mudaliar**

Computer Engineering Student | Full-Stack Developer | AI/ML Enthusiast

- GitHub: [@Karthik-3110](https://github.com/Karthik-3110)
- Project: [LifeOS AI](https://github.com/Karthik-3110/LifeOS-Ai)
- Live Demo: [lifeosai.onrender.com](https://lifeosai.onrender.com)

---

*LifeOS AI — Turning scattered thoughts into connected intelligence.*
