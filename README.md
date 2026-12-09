<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1016,100:E3B45C&height=210&section=header&text=Amr%20Al-Qadi&fontSize=52&fontColor=F2EFE8&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Production%20AI&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Amr Al-Qadi, AI Engineer" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=E3B45C&center=true&vCenter=true&width=620&lines=AI+Engineer+%40+Jiwar+Global+Systems;Arabic+LLM+Agents+%C2%B7+Evaluation;RAG+%C2%B7+Speech+%C2%B7+Computer+Vision;I+build+AI+that+runs+in+production" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/amr-al-qadi-a57a19284"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:amrragab0434@gmail.com"><img src="https://img.shields.io/badge/Email-E3B45C?style=for-the-badge&logo=gmail&logoColor=0B1016" alt="Email" /></a>
  <a href="https://huggingface.co/11Amr"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://www.kaggle.com/amralqadi"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://amr698.github.io/"><img src="https://img.shields.io/badge/Portfolio-0B1016?style=for-the-badge&logo=githubpages&logoColor=E3B45C" alt="Portfolio" /></a>
</p>

---

### 👋 About me

I build AI that runs in production: tested, secured, and shipped, not left in notebooks.

My rule: **deterministic logic first, LLMs only where they add real value, and safety enforced in code, never left to a prompt.** The model never decides who you are.

And I don't trust that something works until I've measured it, in both directions: what the system catches, and what it gets wrong.

---

### 🏭 In production · Jiwar Global Systems

> Company code is private. This is what I build there, not the code.

| Product | What I built |
|---|---|
| **JIWAR Marketing** · 🟢 live · 3 clients | **Multi-agent** customer service on WhatsApp, Messenger and Instagram in Egyptian Arabic: answers from the business's own files, books appointments, takes orders, and hands off to a human instead of guessing. Code checks every number, date and price before a reply is sent. A 61-case eval took unanswered customers from 3 to 0 and defensive replies to child-safety complaints from about half to **0 of 32**. Urgent safety escalation with 5-minute escalation and acknowledgment. |
| **JIWAR HUB · Parents** · 🟢 live | Egyptian-Arabic assistant: 44 features through 38 whitelisted tools, identity from the auth token, every write confirmed by the parent. An eval caught silently dropped tool calls; complete answers went from **0/30 to 26/30**. |
| **JIWAR HUB · Students** · 🟢 live | Quran recitation feedback, English and German pronunciation scoring, and detection of repeated and common mistakes, on local models at zero API cost. 757 tests, 99% coverage. |
| **JIWAR Community** | Assistant for 17 user roles, **RAG** with database-level isolation (94% top-5 retrieval, 0 leaks in testing), and an on-premise ID-card reader (98% accuracy). |
| **JIWAR SPORT** | Real-time CCTV safety with a custom-trained **YOLOv8** fire/smoke/weapon detector (mAP50 0.83), plus crowd, fall and intrusion detection. |

---

### 🤝 Freelance

| Project | What I built |
|---|---|
| **AI letter-review system** · 🟢 live · Saudi Arabia | For a fundraising company with 70+ employees: a nightly agent that classifies Word/PDF letters, extracts key fields (charity, donor, amount, IBAN), flags data and language errors, and scores employees, plus a role-aware Arabic/English chatbot for managers. Hand-labeled eval from ~540 client files; caught that the eval wasn't testing the production code path. Client is confidential. |
| **ErgoFlow** · technical consulting · Saudi Arabia | Audited a capstone prototype scoring ergonomic risk from phone video: found simulated data and circular labels behind a ~100% accuracy. Designed the reference pipeline (MediaPipe 3D pose, REBA, leave-one-worker-out Random Forest, MILP rotation in PuLP) with a 119-page guide. |

---

### 🚀 My own projects

<table>
<tr>
<td width="50%" valign="top">

#### 🦅 [EagleVision](https://github.com/AMR698/Eaglevision)
Real-time equipment monitoring from video: **YOLOv8 + ByteTrack** tracking, **optical flow** to tell working from idle (even when only the arm moves), and a rule-based state machine for digging / swinging / dumping / waiting. Streamed over **Kafka** to TimescaleDB and a live dashboard.

`Python` `YOLOv8` `ByteTrack` `OpenCV` `Kafka` `Streamlit`

</td>
<td width="50%" valign="top">

#### 🏥 [Medical AI Diagnostics](https://huggingface.co/11Amr)
**7 deep-learning models** behind one API (brain tumor 98.1%, eye disease 97.8%, kidney 97.5%, heart segmentation 97.3%, chest X-ray 96.9%, breast cancer 96.7%, skin cancer 96.2%), plus a **RAG chatbot** that explains each result to the patient in Arabic and English. Graduation project, team of 3.

`TensorFlow` `EfficientNet` `U-Net` `LangChain` `ChromaDB` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛡️ [SQL Injection Scanner](https://huggingface.co/11Amr)
RAG-based static analyzer for **8 languages**: retrieves OWASP patterns from ChromaDB and returns JSON reports with severity, risk score, exploit explanation, and the fixed code.

`LangChain` `Gemini` `ChromaDB` `Flask` `Docker`

</td>
<td width="50%" valign="top">

#### 🧪 How I evaluate
- Eval sets from real cases, each run twice and reviewed by hand
- Measure both directions: what's caught, and what's wrongly flagged
- Mutation testing: break the code on purpose, make sure tests fail
- Test the exact code that runs in production, not a copy

</td>
</tr>
</table>

---

### 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,redis,kafka,docker,tensorflow,pytorch,opencv,git,linux&perline=10" alt="Tech stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LLMs-Claude%20·%20Gemini%20·%20OpenAI-0B1016?style=flat-square&labelColor=E3B45C" alt="LLMs" />
  <img src="https://img.shields.io/badge/RAG-LangChain%20·%20pgvector%20·%20ChromaDB-0B1016?style=flat-square&labelColor=E3B45C" alt="RAG" />
  <img src="https://img.shields.io/badge/Voice-Whisper%20·%20Azure%20Speech-0B1016?style=flat-square&labelColor=E3B45C" alt="Voice" />
  <img src="https://img.shields.io/badge/Vision-YOLOv8%20·%20ByteTrack%20·%20MediaPipe-0B1016?style=flat-square&labelColor=E3B45C" alt="Vision" />
  <img src="https://img.shields.io/badge/Automation-n8n-0B1016?style=flat-square&labelColor=E3B45C" alt="Automation" />
</p>

---

### 🏆 Highlights

- 🥇 **1st place, 3 weeks in a row** · 30-Day AI & Analytics Sprint, Instant Software Solutions
- 📜 AI & MLOps Diploma (170 hours) and AI Advanced Course · Instant Software Solutions
- 👨‍🏫 Teaching AI automation to school students · Future Gate National Schools
- 🎓 B.Sc. Computer Science · October Higher Institute for Computer Science (2026)

---

### 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AMR698/AMR698/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AMR698/AMR698/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/AMR698/AMR698/output/github-contribution-grid-snake.svg" alt="Contribution snake animation" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:E3B45C,100:0B1016&height=110&section=footer" width="100%" alt="" />
</p>
