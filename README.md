# Capstone: Building and Presenting a Full AI Application

## Lab Objective

By the end of this lab, students will:

* Build a deployable AI-powered web application
* Integrate the OpenAI API
* Connect to PostgreSQL via Node.js
* Deploy the app using Render
* Present their working AI application

This lab synthesizes everything from previous sessions into one complete AI product.

---

# Project Concept

Students will build one of the following AI applications:

### Option A – AI Blog Generator

Users enter a topic → AI generates a blog post → Saved to PostgreSQL → View past generations.

### Option B – AI Product Recommender

Users describe what they’re looking for → AI suggests products → Store recommendation history.

### Option C – AI Resume Bullet Generator

Users enter job role + experience → AI generates resume bullets → Save history.

Instructor can allow students to choose one.

---

# 🏗Architecture Overview

```
Frontend (Next.js)
        ↓
API Route (Node.js inside Next.js)
        ↓
OpenAI API
        ↓
PostgreSQL Database
        ↓
Deployment via Render
```

---

# Lab Tasks (Step-by-Step)

---

## 🔹 Part 1 - Project Setup

### 1. Create Project

```bash
npx create-next-app ai-final-lab
cd ai-final-lab
npm install pg dotenv
```

### 2. Initialize GitHub Repo

```bash
git init
git add .
git commit -m "Initial commit"
```

Push to GitHub.

---

## Part 2 - Setup PostgreSQL

Use:

* Render PostgreSQL
* Or local PostgreSQL

### Create Table

```sql
CREATE TABLE generations (
    id SERIAL PRIMARY KEY,
    user_input TEXT NOT NULL,
    ai_output TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Part 3 - Connect Database

Create:

```
/lib/db.js
```

```js
import { Pool } from 'pg';

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

export default pool;
```

Add `.env.local`:

```
DATABASE_URL=your_postgres_url
OPENAI_API_KEY=your_openai_key
```

---

## Part 4 - Create AI API Route

Create:

```
/app/api/generate/route.js
```

```js
import pool from "@/lib/db";

export async function POST(req) {
  const { prompt } = await req.json();

  const openaiResponse = await fetch("https://api.openai.com/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
    },
    body: JSON.stringify({
      model: "gpt-4o-mini",
      messages: [{ role: "user", content: prompt }],
    }),
  });

  const data = await openaiResponse.json();
  const aiText = data.choices[0].message.content;

  await pool.query(
    "INSERT INTO generations (user_input, ai_output) VALUES ($1, $2)",
    [prompt, aiText]
  );

  return Response.json({ result: aiText });
}
```

---

## Part 5 - Build Frontend UI

Update `app/page.js`:

```jsx
"use client";
import { useState } from "react";

export default function Home() {
  const [prompt, setPrompt] = useState("");
  const [result, setResult] = useState("");

  const handleSubmit = async () => {
    const res = await fetch("/api/generate", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ prompt }),
    });

    const data = await res.json();
    setResult(data.result);
  };

  return (
    <main style={{ padding: "40px" }}>
      <h1>AI Generator App</h1>

      <textarea
        rows="4"
        value={prompt}
        onChange={(e) => setPrompt(e.target.value)}
        placeholder="Enter your topic..."
      />

      <br />
      <button onClick={handleSubmit}>Generate</button>

      <h2>Result:</h2>
      <p>{result}</p>
    </main>
  );
}
```

---

## Part 6 - Deployment to Render

1. Push final code to GitHub
2. Go to Render
3. Create:

   * New Web Service
   * Connect GitHub repo
4. Add environment variables:

   * `DATABASE_URL`
   * `OPENAI_API_KEY`
5. Deploy

Test deployed URL.

---

# Final 10 Minutes — Student Presentations

Each student presents:

1. What their app does
2. How AI is integrated
3. Database schema
4. Deployment process
5. Live demo
