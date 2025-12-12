# ⏰ ChronoTask — Distributed Scheduled Task Orchestrator
ChronoTask is a backend service that allows developers or microservices to **schedule tasks through an API**, which will automatically execute at the configured time or interval.

It works like a cloud-based cron system, supporting:
- One-time tasks  
- Recurring tasks  
- Distributed processing  
- Failure retries  
- Webhook execution or internal job handlers  

This removes the need for managing OS-level cron jobs in individual servers.

---

## 🚀 Features

### ✔ API-driven scheduling  
Create, update, delete, and list tasks all through REST APIs.

### ✔ Distributed worker execution  
Multiple worker instances can run simultaneously without executing tasks more than once (uses optimistic locking / leader election).

### ✔ Supports two task modes
- **Webhook task** → ChronoTask calls an external URL when it's time.  
- **Internal task** → Executes internal logic such as sending emails, database cleanup, etc.

### ✔ Retry system  
Failed tasks can be retried with backoff.

### ✔ Logging & history  
Stores task runs, status, errors, and execution timestamps.

### ✔ Timezone support  
Every task may specify its own timezone.

---

## 🛠 Tech Stack (example)
- **Node.js / Express** (API)
- **PostgreSQL** (task storage)
- **BullMQ + Redis** (queue and scheduling)
- **TypeScript**
- **Docker** for container orchestration

(Feel free to adapt to Go, Python, or Java.)

---

## 📦 Install & Run

### 1. Clone the repo
```bash
git clone this repo
cd chronotask
