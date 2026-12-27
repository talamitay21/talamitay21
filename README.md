<p align="center">
  <img src="banner.svg" alt="Tal Amitay – Backend, Full-Stack, AI/ML, Systems, DevOps, QA" width="100%">
</p>

# Tal Amitay

**Junior Software Engineer | Backend, Full-Stack, AI/ML, Systems, DevOps and QA | C++, Python, Java**

Computer Science graduate of Bar-Ilan University (December 2026), available full-time immediately. Builds complete, tested systems end to end: a multi-threaded C++ TCP server, REST backends in Node, ASP.NET Core and FastAPI, React, Angular and Android clients, a RAG pipeline with its own evaluation harness, a security-layered AI agent, and an ML/CV pipeline that won an Outstanding Project award.

## Projects

### 🚗 RoadGuard: Dashcam Traffic-Violation Detection
*Final project, team of 3, 🏆 Outstanding Project award | Python, PyTorch, YOLO, OpenCV, Kotlin, Node, MongoDB, React*

- Turns an uncalibrated phone camera into a dashcam that flags solid/yellow-line crossings, right-shoulder driving and speeding, tuned for recall with a human reviewer making the final call.
- YOLO11x tracking with BoT-SORT plus fine-tuned YOLOv8-seg lane and YOLO11n tire models; ghost-mask lane memory, a tire cascade and K-of-M temporal gating (~80% of violations detected; highway false positives cut from 6.7 to 0.9 per minute with no recall loss).
- Led the speed estimation, developed with a teammate: pinhole geometry and a constant-acceleration Kalman filter with RTS smoother, fused with GPS/gyro. In our tests against GPS in the filmed car, it was about 97% accurate.
- Kotlin/CameraX app uploads to Cloudflare R2 via presigned URLs; Node/Express + MongoDB job queue with atomic claiming and a stale-job watchdog; Docker Compose CPU/GPU profiles; React review dashboard; 55 Jest tests and 16 pytest modules.

▶️ [Demo video](https://www.youtube.com/watch?v=W7jFbPoyRSk) · 💻 [Source code](https://github.com/nir-b-a/Road-Guard)

### 🛡️ Watchtower: Security-Layered AI Agent for Incident Triage
*Agentic AI security hackathon with Red Hat and Nebius, December 2026 | Python, Docker*

- An AI agent that reads alerts and logs can be hijacked by instructions planted inside them. Watchtower investigates simulated service incidents and reports to the on-call engineer, behind six independent security layers, so fooling the model is not enough to act outside its permissions.
- Largest contributor (88 of the team's 132 commits). Led the identity, tool-permission and secret-redaction layers: every caller is authenticated, any tool call not explicitly allowed is refused, and known secret formats are removed from the output.
- Built the incident simulation, the monitoring rules and a standalone approval service where a person approves or rejects an action.
- In tests with the layers off, all 10 planted secrets leaked and all 7 out-of-scope tool calls were approved. With them on, none were, and valid calls still worked.
- 782 passing tests, including probes that switch layers off and check that another one still blocks.

💻 [Source code](https://github.com/agentic-ai-security-biu-2026/ch5-dor-amit)

### 📧 Gmailish: Gmail-Style Email Platform
*Team of 3, Agile Scrum | C++17, Node, MongoDB, React, Android*

- Led the development of the platform: web client, Android app, REST API and C++ server.
- Multi-threaded C++17 TCP server on POSIX sockets with a Bloom-filter URL blacklist (15 GoogleTest tests), behind an Express + MongoDB REST API with JWT and a mutex-guarded shared socket.
- React web client and offline-first Android client; Docker Compose.

💻 [Android and server](https://github.com/yuvaltar/Gmailish) · 🌐 [Web client](https://github.com/yuvaltar/Gmailish-web)

### 🎓 StudentHub: Role-Based Student Management System
*Solo | C#, .NET 10, SQL Server, Angular*

- Admin/Teacher/Student system on ASP.NET Core Minimal APIs with CQRS/MediatR, EF Core migrations, T-SQL stored procedures, JWT auth with PBKDF2 password hashing, and an Angular 21 client.
- Cut user-search time about 53% (28.25 ms to 13.40 ms median) on 100k users by adding targeted indexes, with a scripted, reproducible benchmark.
- 117 passing tests (80 xUnit, 32 Playwright E2E, 5 Angular) run in GitHub Actions CI against a SQL Server container; CD then publishes the API and web Docker images to GHCR.

💻 [Source code](https://github.com/talamitay21/StudentHub)

### 🤖 JobMatch-AI: Resume-to-Job RAG Pipeline
*Solo | Python, FastAPI, PostgreSQL + pgvector, LangGraph, Ollama*

- Matches a resume against a job-application ledger using pgvector HNSW retrieval with filters and citations; a LangGraph workflow routes questions to matching, document Q&A, read-only SQL stats or report export; local LLM via Ollama; Streamlit UI.
- Prompt-injection guardrail on all job text, checked on a 37-case synthetic suite (in-sample); 72 passing tests run in GitHub Actions CI (ruff lint + pytest against a pgvector container); CD then publishes a Docker image to GHCR.
- Evaluation harness comparing embedding, keyword-overlap and LLM ranking on 91 human-reviewed postings; a simple keyword baseline scored highest on Precision@10, with the limits documented.

💻 [Source code](https://github.com/talamitay21/JobMatch-AI)

## Skills

- **Languages:** C++ (multi-threading), C, Python, Java, Kotlin, JavaScript, TypeScript, C#, SQL (T-SQL), Bash
- **Backend and Web:** Node, Express, ASP.NET Core, EF Core, MediatR/CQRS, FastAPI, REST, JWT, React, Angular, Android
- **Systems:** Linux, POSIX threads and sockets
- **ML / CV / AI:** PyTorch, CUDA, YOLO, OpenCV, BoT-SORT, Kalman filtering, NumPy, SciPy, RAG, LangGraph, pgvector, Ollama
- **Data and DevOps:** PostgreSQL, SQL Server, MongoDB, MySQL, SQLite, Docker, CI/CD with GitHub Actions, Cloudflare R2, Git
- **Testing:** Jest, pytest, GoogleTest, xUnit, Playwright

## Education

**B.Sc. Computer Science, Bar-Ilan University** | Graduated December 2026 | Outstanding Project award (final project)

## Contact

[LinkedIn](https://www.linkedin.com/in/tal-amitay21/) · [GitHub](https://github.com/talamitay21)
