<p align="center"><img src="banner.png" alt="AI Jokes Generator" width="100%"></p>

# AI Jokes Generator

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

Type a topic, get an original joke in Bangla. A small n8n project about prompt design: how to give an AI a clear voice, a culture and limits.

[বাংলায় পড়ুন](#bangla)

## Why I built it

It is easy to make an AI write. It is harder to make it sound like someone from here. This small project practises that skill, the same one a brand needs when its chatbot must speak in its own voice.

## How it works

```mermaid
flowchart LR
  A[Form: name + topic] --> B[AI agent, gpt-4o-mini]
  B --> C[Styled result page]
```

The system prompt makes the model a Bangla comedy writer:

- **Setting:** tea stalls, college life, families, teachers and students
- **Characters:** familiar ones such as Boltu and Gopal Bhar
- **Form:** short dialogue with a punchline, 6 to 8 lines at most
- **Limits:** nothing offensive, political or religious

## Setup

1. In n8n, open **Workflows → Import from File** and choose [`workflow.json`](workflow.json).
2. Add your OpenAI credential to the **OpenAI Chat Model** node.
3. Activate the workflow and open the form URL.

---

<h2 id="bangla">বাংলায়</h2>

**কী কাজের জন্য:** AI দিয়ে লেখানো সহজ, কিন্তু আমাদের দেশের মানুষের মতো করে লেখানো কঠিন। এই ছোট প্রজেক্টে সেটাই করা হয়েছে। কোনো ব্র্যান্ডের chatbot-কে নিজের ভঙ্গিতে কথা বলাতেও একই দক্ষতা লাগে।

**কীভাবে কাজ করে:**

1. ফর্মে নাম আর কৌতুকের বিষয় লেখো।
2. AI বাংলা কৌতুক লেখকের ভূমিকায় ৬ থেকে ৮ লাইনের মধ্যে নতুন কৌতুক লেখে। চায়ের দোকান, কলেজ, পরিবার, বল্টু বা গোপাল ভাঁড় থাকে গল্পে।
3. সাজানো একটা পাতায় কৌতুকটা দেখা যায়।

**সীমা:** কাউকে ছোট করে, রাজনীতি বা ধর্ম নিয়ে কৌতুক না লেখার নির্দেশ দেওয়া আছে।

**চালাতে লাগবে:** n8n আর OpenAI অ্যাকাউন্ট। ধাপগুলো উপরের [Setup](#setup) অংশে আছে।

---

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh · [mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)

If this project helps you, a ⭐ helps others find it. কাজে লাগলে একটা ⭐ দিতে পারো।
